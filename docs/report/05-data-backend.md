# 05. 데이터 백엔드 상세 설계

[← 메인 README](../../README.md) · [문서 지도](README.md) · 이전: [04. 음성·웹 파이프라인](04-voice-web-pipeline.md) · 다음: [06. 시험 보고서](06-testing.md)

대상: Supabase(Postgres + Realtime), [`cobot_db/`](../../cobot_db/), [`cobot_voice/cobot_voice/supabase_status_bridge.py`](../../cobot_voice/cobot_voice/supabase_status_bridge.py).
스키마 적용과 API 사용법은 팀 문서 [cobot_db/README.md](../../cobot_db/README.md), 이전 경위는 [09_supabase_migration.md](../09_supabase_migration.md) 에 있다. 이 문서는 **데이터가 누구에 의해 어떻게 바뀌는지**와 **권한 모델이 무엇을 허용하는지**를 다룬다.

## 1. 백엔드가 맡는 세 가지 일

| 일 | 테이블 | 성격 | 쓰는 쪽 | 읽는 쪽 |
|---|---|---|---|---|
| 주문과 화면 상태 | `robot_session` | 단일 행, 계속 덮어씀, 실시간 구독 | 웹, 상태 브리지 | 웹, 작업 관리자 |
| 재고 | `inventory`, `inventory_logs` | 현재 값 + 추가 전용 원장 | 작업 관리자(RPC 경유) | 운영자 |
| 예외 기록 | `exception_logs` | 추가 전용 | 작업 관리자 | 운영자, 개발자 |

## 2. 스키마

정의: [`cobot_db/sql/init.sql`](../../cobot_db/sql/init.sql). 다시 실행해도 안전하게(`if not exists`, `drop policy if exists`) 작성돼 있고, 재고 초기값은 이미 있는 행을 덮어쓰지 않는다.

### 2.1 `robot_session`

`id` 는 기본 키이면서 `CHECK (id = 'current')` 로 묶여 있어 **행이 하나뿐**이다. 열은 쓰는 주체에 따라 두 묶음으로 나뉜다.

| 열 | 타입 | 기본값 | 쓰는 쪽 | 의미 |
|---|---|---|---|---|
| `id` | text | `'current'` | — | 단일 행 식별자 |
| `display_state` | text | `'idle'` | 웹 | 대화 단계 13종 |
| `question` | text | `''` | 웹 | 지금 묻는 질문 |
| `transcript` | text | `''` | 웹 | 전사 결과 |
| `categories` | jsonb | `[]` | 웹 | 추천된 견과류 이름 배열 ¹ |
| `intensity` | text | `'normal'` | 웹 | 포만감 `low`/`normal`/`high` |
| `combo` | jsonb | `[]` | 웹 | `[{nut, count}]` — **로봇이 읽는 주문** |
| `combo_text` | text | `''` | 웹 | 한국어 조합 문구 |
| `confirm_message` | text | `''` | 웹 | 확인 안내 문구 |
| `success` | boolean | `false` | 웹 | 주문 유효 여부 — **로봇이 확인** |
| `theme` | jsonb | `{}` | 웹 | 색 테마 |
| `error` | text | `''` | 웹, 브리지 | 오류 문구 |
| `request_id` | text | null | 웹 | 주문 고유 ID — **로봇이 중복 확인** |
| `robot_state` | text | null | 브리지 | 로봇 진행 상태 |
| `robot_target_class` | text | null | 브리지 | 지금 집는 견과류 |
| `updated_at` | timestamptz | `now()` | 트리거 | UPDATE 마다 갱신 |

¹ 열 이름은 초기 설계(피로·혈당 등 "카테고리"로 추천)의 흔적이다. 지금은 견과류 이름이 들어간다.

### 2.2 `inventory`, `inventory_logs`

| 테이블 | 열 | 제약 |
|---|---|---|
| `inventory` | `nut_type` text PK, `current_stock` int4 | 종류는 4종만, 재고는 0 이상, 기본 1000 |
| `inventory_logs` | `id` uuid PK, `nut_type` FK, `change_amount` int4, `reason` text, `created_at` | 종류 삭제 제한(`on delete restrict`) |

`change_amount` 는 부호가 있다. 음수는 차감, 양수는 보충이다. `reason` 에는 어느 단계의 픽인지가 들어간다: `primary_pick_success`, `verify1_pick_success`, `verify2_pick_success` …

<p align="center">
  <img src="../assets/supabase-inventory.png" alt="Supabase 테이블 편집기의 inventory 테이블. 견과류 4종의 현재 재고가 보인다" width="620"><br>
  <sub><code>inventory</code> — 종류별 현재 재고. 기본값 1000 에서 줄어든 상태다.</sub>
</p>

<p align="center">
  <img src="../assets/supabase-inventory-logs.png" alt="inventory_logs 테이블. 종류, 변화량 -1, 사유, 시각이 행마다 기록되어 있다" width="820"><br>
  <sub><code>inventory_logs</code> — 픽 한 번이 한 행이다. <code>change_amount</code> 는 −1, <code>reason</code> 으로 본 작업의 픽(<code>primary_pick_success</code>)과 검증 라운드의 보충 픽(<code>verify1_pick_success</code>)이 구분된다.</sub>
</p>

### 2.3 `exception_logs`

| 열 | 타입 | 내용 |
|---|---|---|
| `id` | uuid PK | |
| `created_at` | timestamptz | 색인(내림차순) |
| `task_name` | text | `cluster_push` 또는 `verification_round` 만 허용(CHECK) |
| `state` | text | `MOTION_FAIL`, `COUNT_MISMATCH` |
| `error_code` | int4 | 액션 실패 코드, 또는 부족 개수 |
| `error_msg` | text | 사람이 읽는 설명 |
| `target_class` | text | 견과류 종류 |
| `target_xyz` | jsonb | 대상 좌표(mm) |
| `robot_pose` | jsonb | 로봇 자세(현재 호출부에서는 채우지 않음) |

기록되는 경우는 네 가지다.

| `task_name` | `state` | 시점 | `error_code` |
|---|---|---|---|
| `cluster_push` | `MOTION_FAIL` | 밀기 액션이 응답하지 않음 | 0 |
| `cluster_push` | `MOTION_FAIL` | 밀기 액션이 실패로 끝남 | 액션 실패 코드 |
| `verification_round` | `MOTION_FAIL` | 보정 라운드의 집기가 실패 | 액션 실패 코드 |
| `verification_round` | `COUNT_MISMATCH` | 검증에서 부족분 발견 | 부족 개수 |

기본 라운드의 집기 실패는 기록하지 않는다. 재시도 정책이 처리하고, 끝내 못 집으면 검증 라운드의 `COUNT_MISMATCH` 로 다시 잡히므로 중복이 되기 때문이다.

## 3. 재고 차감의 원자성

재고는 테이블을 직접 고치지 않고 RPC `update_inventory_atomic(p_nut_type, p_change_amount, p_reason)` 로만 바꾼다.

```mermaid
flowchart TD
    A["RPC 호출"] --> B{"종류가 4종 중 하나"}
    B -- 아니오 --> X1["예외 22023"]
    B -- 예 --> C{"변경량이 0 이 아님"}
    C -- 아니오 --> X2["예외 22023"]
    C -- 예 --> D["UPDATE inventory<br/>current_stock += 변경량"]
    D --> E{"결과가 0 이상"}
    E -- 아니오 --> X3["CHECK 위반 또는 예외 23514<br/>전체 되돌림"]
    E -- 예 --> F["INSERT inventory_logs"]
    F --> G["새 재고 반환"]
```

- 갱신과 이력 추가가 한 함수 안, 즉 한 트랜잭션에서 일어난다. 둘 중 하나만 반영되는 경우가 없다.
- `UPDATE ... SET current_stock = current_stock + n` 은 행 잠금 아래에서 계산되므로, 두 호출이 동시에 와도 읽고-쓰기 경쟁이 없다.
- 함수는 `SECURITY DEFINER` 다. 공개 키에는 테이블 쓰기 권한이 없지만 이 함수는 실행할 수 있다.

호출 시점은 집기 액션이 성공으로 끝난 직후이며 항상 `-1` 이다.

## 4. 권한 모델

로봇과 브라우저 모두 **공개(publishable/anon) 키**를 쓴다. 행 수준 보안(RLS) 정책은 다음과 같다.

| 테이블 | SELECT | INSERT | UPDATE | DELETE | 비고 |
|---|:-:|:-:|:-:|:-:|---|
| `robot_session` | ✅ | ✅ | ✅ | ✅ | `for all … using (true)` |
| `inventory` | ✅ | — | — | — | 변경은 RPC 로만 |
| `inventory_logs` | ✅ | — | — | — | 추가는 RPC 로만 |
| `exception_logs` | ✅ | ✅ | — | — | 추가 전용 |
| RPC `update_inventory_atomic` | 실행 가능 | | | | 부호 있는 임의의 변경량 |

### 4.1 이 모델이 뜻하는 것

공개 키를 가진 사람은 누구나 다음을 할 수 있다.

1. `robot_session` 을 고쳐 **주문을 만들 수 있다.** (로봇이 움직이려면 로컬 네트워크의 `/task/start` 호출도 필요하다.)
2. `robot_state` 를 `task_done` 으로 써서 화면을 완료로 바꿀 수 있다.
3. RPC 로 재고를 임의로 늘리거나 줄일 수 있다.
4. `exception_logs` 에 임의의 행을 넣을 수 있다.

SQL 주석은 이것이 의도임을 밝힌다. 이전 백엔드(Firestore)의 신뢰 모델을 그대로 옮긴 것이고, 이 테이블에는 사용자별 데이터가 없다. 폐쇄된 시연 환경에서는 문제가 되지 않는다.

다만 리포지토리의 `.env.example` 두 개(`cobot_db/`, `web_stt_supabase_v2/`)에 실제 값으로 보이는 프로젝트 URL 과 공개 키가 들어 있다. 공개 키는 원래 노출을 전제로 한 키지만, 위와 같이 쓰기 정책이 열려 있는 한 **리포지토리를 본 누구나 위 네 가지를 할 수 있다.** 조치 방안은 [08-retrospective.md](08-retrospective.md) 의 KI-10 에 있다.

## 5. 실시간 동기화

`robot_session` 은 Realtime 게시(`supabase_realtime`)에 추가돼 있다. 웹은 두 개의 채널로 구독한다.

| 채널 | 구독 위치 | 용도 |
|---|---|---|
| `robot_session:current` | `useRobotSession.ts` | 화면 표시용. 처음에 한 번 읽고, 이후 모든 변경 이벤트를 받는다 |
| `robot_session:current:wait` | `session.ts` (`waitForRobotCompletion`) | 주문 게시 뒤 완료·오류 신호를 기다리는 동안만 연다 |

UPDATE 이벤트의 페이로드는 **행 전체**다. 웹이 `display_state` 만 고쳐도 그 이벤트에는 `robot_state` 의 현재 값이 실려 온다. 그래서 사이클이 끝날 때 `robot_state` 를 비워 두지 않으면, 다음 사이클에서 웹 자신의 쓰기가 일으킨 이벤트에 이전의 `task_done` 이 실려 와 곧바로 완료로 판정된다. `resetSession` 이 `robot_state` 와 `robot_target_class` 를 null 로 되돌리는 이유다.

## 6. ROS 측 연동

### 6.1 접근 계층 — `cobot_db`

`CobotDbManager` 가 유일한 접근 창구다.

| 메서드 | 대상 | 호출자 |
|---|---|---|
| `read_robot_session()` | `robot_session` 조회 | `SupabaseOrderProvider` |
| `set_robot_state(state, **fields)` | `robot_session` upsert | `supabase_status_bridge` |
| `update_inventory(nut_type, amount, reason)` | RPC | `task_manager_node` |
| `log_robot_exception(...)` | `exception_logs` 추가 | `task_manager_node` |
| `get_inventory()`, `get_stock()` | `inventory` 조회 | 운영 도구 |

클라이언트는 처음 쓸 때 만들어진다(지연 초기화). 자격증명이 없어도 노드는 뜨고, 첫 호출에서 예외가 난다. 자격증명은 환경 변수 `SUPABASE_URL`, `SUPABASE_KEY` 로 받으며, `bringup_supabase.launch.py` 가 `.env` 파일을 읽어 넣어 준다([cobot_bringup](../../cobot_bringup/README.md)).

### 6.2 주문 읽기 — `SupabaseOrderProvider`

```mermaid
flowchart TD
    A["fetch()"] --> B["robot_session 행 읽기"]
    B --> C{"행이 있음"}
    C -- 아니오 --> X["예외"]
    C -- 예 --> D{"success 가 true"}
    D -- 아니오 --> X
    D -- 예 --> E{"request_id 가 직전과 같음"}
    E -- 예 --> X
    E -- 아니오 --> F["combo 를 종류별 개수로 변환"]
    F --> G{"개수 합이 1 이상"}
    G -- 아니오 --> X
    G -- 예 --> H["request_id 기억, OrderBook 반환"]
```

예외는 모두 `aborted order_fetch_failed` 로 이어진다. `request_id` 는 메모리에만 기억하므로 노드를 다시 띄우면 직전 주문을 한 번 더 받을 수 있다.

### 6.3 상태 미러링 — `supabase_status_bridge`

세 토픽을 듣고 `robot_state` 한 열로 옮긴다.

| 입력 | 조건 | `robot_state` | 함께 쓰는 값 |
|---|---|---|---|
| `/task/status` `init`, `detect` | | `detecting` | |
| `/task/status` `select_target`, `pick_and_place` | | `picking` | 부가정보가 견과류 이름이면 `robot_target_class` |
| `/task/status` `done` | | `task_done` | |
| `/task/status` `aborted`, `safety_stop` | | `error` | 부가정보를 `error` 로 |
| `/task/status` `idle`, `cluster_push`, `verify` | | (쓰지 않음) | |
| `/task/result` 성공 | | `task_done` | 마지막 `robot_target_class` |
| `/task/result` 실패 | | `error` | 사유를 `error` 로 |
| `/conveyor/place_ready` | False → True | `placing` 다음 `conveyor_moving` | 마지막 `robot_target_class` |

한 번의 쓰기는 한 번의 HTTP 요청이다. `placing` 과 `conveyor_moving` 은 같은 순간에 연달아 쓰이므로 `placing` 은 사실상 관측되지 않는다(KI-08).

### 6.4 실패 격리

| 실패 | 동작 |
|---|---|
| `cobot_db` 를 불러올 수 없음 | 작업 관리자는 DB 없이 동작, 브리지는 모든 쓰기를 건너뜀 |
| 자격증명 없음 | 첫 호출에서 예외 → 경고 로그 |
| 네트워크·권한·스키마 오류 | 호출마다 예외를 잡아 경고 로그 |
| 주문 읽기 실패 | **유일하게 작업을 막는다** (`order_fetch_failed`) |

기록 계열(재고·예외·상태)은 로봇을 멈추지 않고, 주문 읽기만 멈춘다. 주문이 없으면 할 일을 알 수 없기 때문이다.

## 7. 레거시 경로

Firebase(Firestore) 경로가 launch 인자로 남아 있다.

| 구성 요소 | Supabase(현행) | Firebase(레거시) |
|---|---|---|
| 웹 앱 | `web_stt_supabase_v2/` | `web_stt_firebase_v2/`, `web_stt_firebase/` |
| 상태 브리지 | `supabase_status_bridge` | `firebase_status_bridge` |
| 주문 공급자 | `order_source:=supabase` | `order_source:=firestore` |
| 재고·예외 | 있음 | 없음 |

두 브리지의 상태 매핑과 파싱 함수는 같다. 필드 대응표는 [09_supabase_migration.md](../09_supabase_migration.md) 부록 B 에 있다.

## 8. 설계 결정

| 결정 | 대안 | 근거 | 대가 |
|---|---|---|---|
| 세션을 단일 행으로 | 주문마다 행 추가 | 구독이 단순, 화면은 "지금"만 필요 | 주문 이력이 남지 않음, 동시 주문 불가 |
| 재고는 RPC 로만 변경 | 클라이언트에서 UPDATE + INSERT | 원자성, 테이블 쓰기 권한 불필요 | 함수 자체는 누구나 호출 가능 |
| 예외 로그의 `task_name` 을 CHECK 로 제한 | 자유 문자열 | 오타로 분류가 흩어지는 것을 방지 | 새 종류 추가 시 스키마 변경 필요 |
| 기본 라운드 실패는 기록하지 않음 | 모든 실패 기록 | 검증 단계에서 다시 잡히므로 중복 | 실패 **원인**(파지 미감지 등)의 통계가 남지 않음 |
| 공개 키 하나로 통일 | 로봇은 서비스 키, 웹은 공개 키 | 설정 단순 | 권한을 넓게 열어야 함 |

## 9. 알려진 한계

| 항목 | 내용 | 참조 |
|---|---|---|
| 주문 이력 없음 | 어떤 주문이 언제 들어와 어떻게 끝났는지 DB 에 남지 않는다. `inventory_logs` 의 `reason` 과 시각으로 추정만 가능하다 | — |
| 권한 개방 | §4.1 | KI-10 |
| 상태 누락 | `cluster_push`, `verify` 가 미러링되지 않는다 | KI-01 |
| 중복 방지의 휘발성 | `request_id` 기억이 프로세스 메모리에만 있다 | — |
| 재고 부족 미반영 | RPC 가 재고 부족으로 실패해도 로봇 동작에는 영향이 없다(경고만). 주문 전에 재고를 확인하지 않는다 | — |
| `robot_pose` 미기록 | 열은 있으나 호출부에서 넘기지 않는다 | — |
