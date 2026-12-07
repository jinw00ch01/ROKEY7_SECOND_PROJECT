# cobot_task_manager — 주문을 픽 사이클로 바꾸는 오케스트레이터

[← 메인 README](../README.md) · [프로덕트 보고서](../docs/report/README.md)

`cobot_task_manager` 는 "아몬드 2개, 호두 1개" 같은 주문을 받아 **인지 → 대상 선택 → (군집 분산) → 픽앤플레이스 → 검증** 을 주문이 채워질 때까지 반복하는 최상위 제어 노드다. 스스로 로봇을 움직이거나 영상을 처리하지 않는다. 인지([cobot_perception](../cobot_perception/README.md))와 실행([cobot_robot_control](../cobot_robot_control/README.md))을 서비스·액션으로 호출하고, 그 결과를 해석해 "다음에 무엇을 할지" 만 결정한다. 실패를 재시도할지, 건너뛸지, 멈출지의 정책도 이 패키지에 모여 있다.

---

## 1. 한눈에 보기

| 항목 | 내용 |
|---|---|
| 역할 | 주문 수신, 사이클 진행, 대상 선택, 군집 판정, 재시도·중단 정책, 사후 검증, 재고·예외 기록 |
| 입력 | `/task/start` 트리거, 주문(5가지 공급원 중 하나), `/perception/detect_once` 응답, `/robot/pick_and_place` 결과 |
| 출력 | `/robot/pick_and_place` goal, `/task/status`·`/task/result` (String), Supabase `inventory`·`exception_logs` 기록 |
| 실행 파일 | `task_manager_node` |
| 책임 경계 | 좌표 변환·영상 처리는 인지, 모션·그리퍼·좌표 안전 검사는 로봇 제어의 책임. 이 노드는 좌표에 **클래스별 오프셋만** 더한다 |

## 2. 디렉토리 구성

```
cobot_task_manager/
├── cobot_task_manager/
│   ├── task_manager_node.py   # 노드 본체: 파라미터, 워커 스레드, 사이클·검증 루프, DB 기록
│   ├── task_state.py          # TaskState 열거형 (10개 상태)
│   ├── order_provider.py      # OrderBook + 주문 공급자 5종
│   ├── target_selector.py     # 후보 필터·정렬 (WorkspaceBox, choose_target)
│   ├── cluster_policy.py      # 군집 판정과 push 계획 (ClusterPlan, choose_cluster_plan)
│   ├── retry_policy.py        # 재시도 / skip / 중단 결정
│   └── pick_offsets.py        # 클래스별 XYZ 오프셋 YAML 로더
├── config/task_manager.yaml
├── launch/task_manager.launch.py
└── test/
    ├── test_order_provider_db.py
    └── test_pick_offsets.py
```

노드 본체를 제외한 여섯 모듈은 ROS 메시지 타입에 의존하지 않는다. 검출 객체를 "`base_xyz`, `confidence` 같은 속성을 가진 무언가" 로만 다루므로 가짜 객체로 단위 테스트할 수 있다.

## 3. 외부 인터페이스

### 3.1 서비스·액션·토픽

| 이름 | 타입 | 방향 | 설명 |
|---|---|---|---|
| `/task/start` | `std_srvs/srv/Trigger` | 서버 | 사이클 1회 시작. 이미 실행 중이면 `success=false, "task already running"` |
| `/task/status` | `std_msgs/msg/String` | 발행 | 상태 전이마다 `"<state>[ <info>]"` |
| `/task/result` | `std_msgs/msg/String` | 발행 | 사이클 종료 시 `"success <info>"` 또는 `"failure <info>"` |
| `/perception/detect_once` | `cobot_msgs/srv/DetectOnce` | 클라이언트 | 인지 1회 |
| `/robot/pick_and_place` | `cobot_msgs/action/PickAndPlace` | 클라이언트 | 픽앤플레이스·군집 push |
| `/robot/home` | `std_srvs/srv/Trigger` | 클라이언트 | 사이클 시작과 검증 라운드 진입 시 홈 복귀 |
| `/db/get_nut_order` | `cobot_msgs/srv/GetNutOrder` | 클라이언트 | `order_source:=db` 일 때만. 서버는 리포지토리에 없다 |

`/task/status` 의 info 는 상태마다 다르다.

| 상태 문자열 | info | 예 |
|---|---|---|
| `init` | 없음 | `init` |
| `detect` | 단계(`primary` / `verifyN`) | `detect primary` |
| `select_target` | 대상 클래스 | `select_target almond` |
| `cluster_push` | 클래스, 이웃과의 중심 거리, 해당 클래스 push 횟수 | `cluster_push cashew dist=21.4mm #1` |
| `pick_and_place` | 대상 클래스 | `pick_and_place almond` |
| `verify` | 라운드 번호 | `verify round=1` |
| `done` | 없음 | `done` |
| `aborted` | 사유 | `aborted failure_code=3` |
| `safety_stop` | 없음 | `safety_stop` |

`aborted` 의 사유는 `order_fetch_failed`, `home_failed`, `initial_verify_detect_failed`, `final_verify_detect_failed`, `cluster_push_failure`, `action_failure`, `failure_code=N` 중 하나이며, 같은 문자열이 `/task/result` 의 `failure` 뒤에도 실린다. 웹 화면으로의 전달은 `supabase_status_bridge` 가 이 두 토픽을 구독해 수행한다([cobot_voice](../cobot_voice/README.md)).

### 3.2 파라미터

"코드 기본값" 은 [`declare_parameter`](cobot_task_manager/task_manager_node.py#L72-L162), "yaml" 은 [config/task_manager.yaml](config/task_manager.yaml) 의 값이다. launch 는 항상 yaml 을 넘기므로 운영 값은 yaml 열이다. 굵은 글씨는 둘이 다른 항목이다.

| 파라미터 | 코드 기본값 | yaml | 의미 |
|---|---|---|---|
| `order_source` | `mock` | `mock` | `mock` \| `db` \| `file` \| `firestore` \| `supabase`. 운영 launch 는 `supabase` 로 덮어쓴다 |
| `mock_order_<class>` | 각 2 | 각 2 | mock 주문 수량 |
| `file_order_path` / `file_order_require_success` | `""` / true | 동일 | `file` 공급원 설정 |
| `firestore_*` | `robot_session` / `current` / `""` / true | 동일 | `firestore` 공급원 설정 |
| `supabase_require_success` | true | true | `success=false` 주문 거부 |
| `db_logging_enabled` / `db_env_path` | true / `""` | 동일 | Supabase 재고·예외 기록 |
| `class_priority` | `[almond, cashew, pistachio, walnut]` | 동일 | 클래스 처리 순서 |
| `conf_gate` | 0.40 | 0.40 | 후보 최소 confidence |
| `min_depth_mm` | 2.0 | 2.0 | 후보 최소 base z |
| `workspace_x/y min~max_mm` | 200\~700 / -300\~300 | 동일 | 후보 xy 범위 |
| `workspace_zmin_mm` / `zmax_mm` | **0.0 / 500.0** | **40.0 / 80.0** | 후보 z 범위 |
| `return_xyz_mm` | **`[367, -150, 340]`** | **`[367, -125, 90]`** | 배출 위치 |
| `return_zyz_deg` | `[168, 179, 168]` | 동일 | 배출 자세 |
| `pre_grasp_margin_mm` | **8.0** | **12.0** | 사전 개방 여유 |
| `pre_grasp_min_mm` / `max_mm` | 15.0 / 80.0 | 동일 | 사전 개방 폭 clamp |
| `pick_offsets_path` | `""` | `""` | 비우면 자동 탐색(§4.4) |
| `cluster_enabled` | true | true | 군집 분산 사용 |
| `cluster_dist_threshold_mm` | **35.0** | **10.0** | 군집 판정 간격(gap) 임계값 |
| `cluster_candidate_offset_mm` | **10.0** | **25.0** | 진입점까지의 거리 |
| `cluster_push_scale` | 1.5 | 1.5 | 종점 배율 |
| `cluster_push_z_offset_mm` | **2.0** | **3.0** | push 높이 = 파지 높이 + 이 값 |
| `max_cluster_pushes_per_class` | **2** | **10** | 사이클당 클래스별 push 상한 |
| `max_detect_misses` / `max_grasp_failures` | 2 / 2 | 동일 | 연속 실패 한도 |
| `service_timeout_sec` / `action_timeout_sec` | 10.0 / 60.0 | 동일 | 서비스·액션 대기 한도 |
| `inter_pick_delay_sec` | 0.5 | (미지정 → 0.5) | 모션 종료 후 다음 인지까지의 안정화 대기 |
| `verification_enabled` / `max_verification_rounds` | true / 5 | 동일 | 사후 검증 |
| `autostart` | true | true | 노드 기동 즉시 사이클을 한 번 시작. launch 인자 `task_autostart` 로 덮어쓴다(기본 true, §9-3 참조) |

yaml 없이 노드를 직접 실행하면 왼쪽 열 값으로 동작한다. 특히 z 범위(0~500)와 군집 임계값(35 mm)이 운영 값과 크게 달라지므로, 단독 실행 시에도 `--params-file` 로 yaml 을 주는 것이 안전하다.

## 4. 동작 원리

### 4.1 스레드 모델

```mermaid
flowchart LR
    subgraph EXE["MultiThreadedExecutor (main 스레드)"]
        S["/task/start 콜백"]
        R["서비스 응답·액션 결과 수신"]
    end
    subgraph WORK["워커 스레드 (daemon)"]
        L["_run 사이클 루프"]
        P["_await_future<br/>0.05 s 폴링"]
    end
    S -- "start_worker" --> L
    L --> P
    R -. "future.done = True" .-> P
```

사이클 루프는 서비스 응답과 액션 결과를 **기다려야** 하는데, 콜백 안에서 기다리면 그 응답을 배분할 executor 가 멈춘다. 그래서 루프는 별도 워커 스레드에서 돌고, executor 는 응답 배분만 맡는다. 워커는 `spin_until_future_complete` 를 쓰지 않고 [`_await_future`](cobot_task_manager/task_manager_node.py#L530-L541) 로 `future.done()` 을 0.05 s 간격으로 확인한다(이미 spin 중인 노드를 다른 스레드에서 다시 spin 하면 충돌한다). 폴링 루프는 정지 이벤트도 함께 확인한다. 클라이언트와 서비스는 모두 `ReentrantCallbackGroup` 에 속해, 워커가 대기하는 동안에도 `/task/start` 가 즉시 응답한다.

### 4.2 상태 머신

```mermaid
stateDiagram-v2
    [*] --> idle
    idle --> init: task start 또는 autostart
    init --> aborted: 주문 조회 실패, 홈 실패, 초기 인지 실패
    init --> detect: 초기 개수 기록 완료
    detect --> select_target: 인지 성공
    detect --> detect: 인지 실패 (재시도 또는 클래스 skip)
    select_target --> detect: 후보 없음
    select_target --> cluster_push: 군집 판정
    select_target --> pick_and_place: 단독 대상
    cluster_push --> detect: push 성공 후 재관측
    cluster_push --> pick_and_place: push 실패 시 그대로 pick
    cluster_push --> aborted: 액션 불가, 타임아웃
    pick_and_place --> detect: 성공 또는 재시도
    pick_and_place --> aborted: 실패 코드 1, 3, 4, 5 또는 액션 불가
    detect --> verify: 주문 소진
    verify --> detect: 부족분 존재
    verify --> aborted: 검증 인지 실패
    verify --> done: 부족분 없음 또는 라운드 소진
    detect --> safety_stop: 정지 이벤트
    done --> [*]
    aborted --> [*]
    safety_stop --> [*]
```

상태는 [task_state.py](cobot_task_manager/task_state.py) 의 `TaskState` 에 정의돼 있고, [`_set_state`](cobot_task_manager/task_manager_node.py#L377-L382) 가 전이마다 `/task/status` 로 내보낸다. `idle` 은 노드 생성 직후의 초기값일 뿐 발행되지 않으며, 사이클이 끝나도 상태는 `done`·`aborted` 에 머문다(다음 `/task/start` 가 `init` 으로 다시 시작한다).

### 4.3 한 사이클의 흐름

[`_run`](cobot_task_manager/task_manager_node.py#L848-L950) 과 [`_process_order_book`](cobot_task_manager/task_manager_node.py#L648-L844) 의 순서다.

1. 군집 push 카운터를 초기화하고 주문을 가져온다.
2. 홈으로 이동하고 `inter_pick_delay_sec` 만큼 기다린 뒤 인지해 **초기 개수**를 기록한다.
3. 주문이 남아 있는 동안 반복한다(primary 단계).
   1. `class_priority` 순서로 다음 클래스를 고른다.
   2. `detect_once` 를 호출한다.
   3. 해당 클래스의 최적 후보를 고른다(§4.5).
   4. 후보가 군집 상태면 push 를 보내고 3-2 로 돌아간다(§4.7).
   5. 픽앤플레이스 goal 을 보내고 결과에 따라 차감·재시도·skip·중단한다(§4.8).
4. 검증 라운드를 최대 `max_verification_rounds` 회 수행한다(§4.9).
5. `done` 과 결과를 발행한다.

클래스는 한 종류씩 차례로 처리된다. `next_class` 가 우선순위 목록에서 "수량이 남았고 skip 되지 않은 첫 클래스" 를 돌려주므로, 아몬드를 모두 집은 뒤에야 캐슈넛으로 넘어간다.

**안정화 대기.** 픽앤플레이스의 `home` 단계가 끝나도 카메라 버퍼에는 이동 중 촬영된 프레임이 남아 있을 수 있다. 이 프레임과 이동 후의 TCP 가 짝지어지면 좌표가 y 방향으로 50~100 mm 어긋나는 현상이 실제로 관찰됐다. `inter_pick_delay_sec`(0.5 s)는 이를 막기 위한 대기이며, 픽 성공 후·push 성공 후·홈 복귀 후에 적용된다([주석](cobot_task_manager/task_manager_node.py#L147-L154)). 이후 인지 쪽이 "트리거 이후 프레임만 사용" 하도록 재설계되면서 근본 원인도 함께 해소됐다([인지 README](../cobot_perception/README.md)).

### 4.4 주문 공급자

모든 공급자는 `fetch() -> OrderBook` 하나만 구현한다([order_provider.py](cobot_task_manager/order_provider.py)). `OrderBook` 은 클래스별 남은 수량과 연속 실패 카운터, skip 집합을 함께 가진다.

| `order_source` | 클래스 | 읽는 곳 | 중복 방지 | 상태 |
|---|---|---|---|---|
| `mock` | `MockOrderProvider` | `mock_order_*` 파라미터 | 없음(매번 같은 주문) | 개발·시험용 |
| `supabase` | `SupabaseOrderProvider` | Supabase `robot_session` 의 `current` 행 | `request_id` | **운영 경로** |
| `firestore` | `FirestoreOrderProvider` | Firestore `robot_session/current` | `request_id` | 이전 경로(롤백용) |
| `file` | `FileOrderProvider` | `latest_order.json` | `request_id` | Python 음성 흐름용 |
| `db` | `DBOrderProvider` | `/db/get_nut_order` 서비스 | 없음 | 서버 미구현 |

`supabase`·`firestore`·`file` 은 같은 규칙을 적용한다.

- `success` 가 true 가 아니면 거부한다. 음성 인식이 실패한 주문으로 로봇이 움직이는 것을 막는다.
- 직전에 처리한 `request_id` 와 같으면 거부한다. `/task/start` 가 두 번 눌려도 같은 주문이 다시 실행되지 않는다.
- `combo` 는 `[{"nut": "cashew", "count": 3}, ...]` 형식이며, 네 클래스가 아니거나 수량이 0 이하인 항목은 버리고 같은 클래스는 합산한다. 유효 항목이 없으면 거부한다.

거부는 예외로 표현되고, `_run` 이 이를 잡아 `aborted order_fetch_failed` 로 끝낸다. `supabase` 공급자와 재고 기록은 [cobot_db](../cobot_db/README.md) 의 `CobotDbManager` 를 지연 import 하므로, 해당 패키지가 없어도 `mock` 주문으로는 노드가 동작한다.

**클래스별 오프셋.** [pick_offsets.py](cobot_task_manager/pick_offsets.py#L54-L84) 는 다음 순서로 YAML 을 찾아 **처음 존재하는 파일**을 읽는다: ① `pick_offsets_path` 파라미터 → ② 환경변수 `COBOT_PICK_OFFSETS_PATH` → ③ 설치된 `cobot_config` 의 share 디렉토리 → ④ 소스 트리의 `cobot_config/config/pick_offsets.yaml`. 파일에 없는 축·클래스와 숫자로 바꿀 수 없는 값은 내장 기본값(x·y 는 0, z 는 walnut 만 -1.0)으로 채운다. 현재 값은 다음과 같다([cobot_config](../cobot_config/README.md)).

| 클래스 | x (mm) | y (mm) | z (mm) |
|---|---|---|---|
| almond | 0.0 | -1.0 | -2.5 |
| cashew | 0.0 | -0.5 | -2.0 |
| pistachio | 0.0 | -0.5 | -2.0 |
| walnut | 0.0 | -1.0 | -2.0 |

### 4.5 대상 선택

[`choose_target`](cobot_task_manager/target_selector.py#L39-L67) 은 다섯 조건을 모두 만족하는 검출만 남긴다.

| 조건 | 기준(운영 값) |
|---|---|
| 클래스 일치 | `class_name == target_class` |
| 좌표 유효 | `transform_valid == true` |
| 신뢰도 | `confidence ≥ 0.40` |
| 최소 높이 | `base_xyz.z > 2.0` |
| workspace | x 200\~700, y -300\~300, **z 40\~80** mm |

남은 후보는 **OBB 픽셀 면적(`width × height`) 내림차순**, 동률이면 confidence 순으로 정렬해 첫 번째를 고른다. 면적이 큰 검출일수록 가려지지 않은 단독 견과류일 가능성이 높아 파지가 안정적이라는 판단이다. YOLO 점수는 작거나 일부 가려진 대상에서도 높게 나오는 경우가 있어 보조 기준으로만 쓴다.

z 범위를 40\~80 mm 로 좁힌 것은 관측된 견과류 윗면 높이(61\~66 mm)에 맞춘 것이다. 깊이 결손 픽셀에서 나온 이상치(z 85 이상 등)를 걸러내 같은 클래스의 다른 후보가 선택되게 한다.

### 4.6 goal 구성

[`_send_pick_goal`](cobot_task_manager/task_manager_node.py#L543-L595) 이 후보를 goal 로 바꾼다.

```
pre_grasp_width = clamp(short_axis_mm + pre_grasp_margin_mm, pre_grasp_min_mm, pre_grasp_max_mm)
                = clamp(short_axis_mm + 12, 15, 80)          (운영 값)
grasp_xyz       = base_xyz + (x_offset, y_offset, z_offset)[class]
grasp_yaw       = 후보의 grasp_yaw 그대로
return_xyz      = [367, -125, 90],  return_zyz_deg = [168, 179, 168]
```

`short_axis_mm` 이 0 이하이거나 여유가 음수면 폭을 0 으로 보내 서버가 사전 개방을 건너뛴다. 좌표 보정은 두 계층에 나뉘어 있다. 클래스마다 다른 보정(이 노드, 베이스 좌표계 기준)과 그리퍼 TCP 편심 보정(로봇 제어, 그리퍼 로컬 좌표계 기준)이다.

### 4.7 군집 정책

붙어 있는 견과류를 그대로 집으면 손가락이 이웃을 튕겨 낸다. [`choose_cluster_plan`](cobot_task_manager/cluster_policy.py#L44-L117) 은 대상이 군집인지 판정하고, 군집이면 **닫은 그리퍼로 대상을 옆으로 밀어 떼어 놓는** 계획을 만든다.

**(1) 이웃 탐색.** 대상 자신을 제외하고, 대상 선택과 같은 게이트(좌표 유효·confidence·높이·workspace)를 통과한 검출 가운데 xy 중심 거리가 가장 가까운 것을 이웃으로 삼는다. 클래스는 따지지 않는다.

**(2) 간격 계산.** 중심 거리만으로는 큰 호두와 작은 아몬드를 같은 기준으로 판정하게 된다. 그래서 두 OBB 를 중심 연결선 방향에 투영해(분리축 정리의 투영) **가장자리 사이의 간격**을 구한다.

```
u     = (n − t) / ‖n − t‖                          대상 t 에서 이웃 n 으로의 단위벡터
r(d)  = |L/2 · (cos ψ · ux + sin ψ · uy)| + |S/2 · (−sin ψ · ux + cos ψ · uy)|
gap   = ‖n − t‖ − r(대상) − r(이웃)
군집  ⇔ gap < cluster_dist_threshold_mm (10 mm)
```

`L`·`S` 는 `long_axis_mm`·`short_axis_mm`, `ψ` 는 `grasp_yaw` 다. 그리퍼는 로컬 Y 축으로 닫히고 인지가 "긴 축에 수직으로 닫히도록" yaw 를 정하므로, yaw 방향(로컬 X)이 곧 긴 축 방향이라는 전제다([구현](cobot_task_manager/cluster_policy.py#L194-L204)). 중심 거리가 사실상 0 이면 중복 검출로 보고 군집으로 취급하지 않는다.

**(3) 진입점 후보.** 연결선에 수직인 방향 `a = (−uy, ux)` 로 대상에서 `cluster_candidate_offset_mm`(25 mm) 떨어진 두 점 `t ± 25·a` 를 만든다. 수직 방향으로 밀어야 이웃을 건드리지 않고 대상만 옆으로 뺄 수 있다.

**(4) 선정.** 후보 점이 대상을 제외한 다른 검출의 OBB 안에 들어가는지 검사한다.

| 후보 A | 후보 B | 선택 |
|---|---|---|
| 비어 있음 | 막힘 | A |
| 막힘 | 비어 있음 | B |
| 비어 있음 | 비어 있음 | y 가 큰 쪽 |
| 막힘 | 막힘 | push 포기 → 일반 pick 진행 |

**(5) 종점.** 진입점의 반대편으로 `cluster_push_scale` 배 지점이다: `end = t − 1.5 · (entry − t)`. 운영 값으로 진입점은 대상에서 25 mm, 종점은 반대편 37.5 mm 이므로 그리퍼는 대상을 지나 총 62.5 mm 를 직선으로 이동한다.

**(6) 높이.** `push z = base z + 클래스 z 오프셋 + cluster_push_z_offset_mm`. 운영 값으로 아몬드는 base z + 0.5 mm, 나머지는 + 1.0 mm 다.

**(7) 안전 확인.** 진입점과 종점이 모두 이 노드의 workspace(z 40~80 포함) 안이어야 한다. 아니면 계획을 버리고 일반 pick 으로 간다.

```mermaid
flowchart TD
    A["후보 선정"] --> B{"cluster_enabled 이고<br/>클래스 push 횟수 < 상한 ?"}
    B -- "아니오" --> PICK["일반 pick"]
    B -- "예" --> C{"gap < 10 mm ?"}
    C -- "아니오" --> PICK
    C -- "예" --> D{"유효한 진입점과<br/>종점 존재 ?"}
    D -- "아니오" --> PICK
    D -- "예" --> E["cluster_push goal 전송"]
    E --> F{"결과"}
    F -- "성공" --> G["안정화 대기 후 재관측"]
    F -- "실패 코드" --> PICK
    F -- "액션 불가, 타임아웃" --> ABORT["aborted cluster_push_failure"]
```

계획은 [`_send_cluster_push_goal`](cobot_task_manager/task_manager_node.py#L597-L644) 이 같은 `PickAndPlace` 액션으로 보낸다. `target_class` 를 sentinel `__cluster_push__` 로, `grasp_xyz` 를 진입점, `return_xyz` 를 종점, `grasp_yaw` 를 `atan2(종점 − 진입점)` 으로 채운다. 서버 쪽 동작은 [로봇 제어 README](../cobot_robot_control/README.md) 에 있다. push 횟수는 계획이 만들어지는 시점에 클래스별로 증가하며, 사이클당 `max_cluster_pushes_per_class`(10)를 넘으면 군집이어도 일반 pick 을 시도한다. push 해도 군집이 풀리지 않는 경우의 무한 반복을 막는 상한이다.

### 4.8 실패 대응 정책

[retry_policy.py](cobot_task_manager/retry_policy.py) 는 실패를 "다시 해 볼 만한 것" 과 "사람이 봐야 하는 것" 으로 나눈다.

| 사건 | 판정 | 결과 |
|---|---|---|
| `detect_once` 실패 또는 해당 클래스 후보 없음 | 연속 횟수 < 2 | 다시 인지 |
| 〃 | 연속 횟수 ≥ 2 | 해당 클래스 skip |
| 픽 실패, `failure_code = 2` (빈 파지) | 연속 횟수 < 2 | 다시 인지 후 재시도 |
| 〃 | 연속 횟수 ≥ 2 | 해당 클래스 skip |
| 픽 실패, `failure_code = 1, 3, 5` | — | 사이클 중단 (`aborted failure_code=N`) |
| 픽 실패, `failure_code = 4` | — | 사이클 중단 |
| 알 수 없는 코드 | — | 사이클 중단 (보수적 기본값) |
| goal 거절, 액션 서버 없음, 결과 타임아웃 | — | 사이클 중단 (`aborted action_failure`) |

한도가 2 이므로 실제로는 "첫 실패는 재시도, 두 번째 연속 실패에서 skip" 이다. 두 연속 카운터는 해당 클래스의 픽이 성공할 때 함께 0 으로 돌아간다. 빈 파지는 서버가 이미 그리퍼를 열고 접근 높이로 물러난 상태라 안전하게 재시도할 수 있지만, 모션 오류·workspace 위반은 환경이나 캘리브레이션이 어긋났다는 신호이므로 자동으로 계속하지 않는다.

### 4.9 검증 라운드

액션의 `success` 는 "그리퍼가 무언가를 감지했고 모션이 끝났다" 는 뜻일 뿐, 견과류가 실제로 배출 위치에 도착했다는 보증이 아니다(이송 중 낙하 등). 그래서 사이클의 시작과 끝에 **작업 영역의 개수를 세어 차이로 실제 이동량을 추정**한다.

```
moved     = initial − final                      사이클 시작 대비 줄어든 개수
remaining = min(ordered, max(0, ordered − moved))
```

[`_remaining_from_verification`](cobot_task_manager/task_manager_node.py#L513-L528) 이 클래스별로 계산한다. 개수는 대상 선택과 **같은 게이트**로 센다([`_count_detected_objects`](cobot_task_manager/task_manager_node.py#L472-L497)). 그래야 "셀 수 있는 것" 과 "집을 수 있는 것" 이 일치한다.

| 상황 (주문 2개) | initial | final | moved | remaining | 조치 |
|---|---|---|---|---|---|
| 정상 | 5 | 3 | 2 | 0 | 종료 |
| 1개가 영역 안으로 다시 떨어짐 | 5 | 4 | 1 | 1 | 1개 보정 픽 |
| 주문보다 더 줄어듦(외란) | 5 | 2 | 3 | 0 | 종료 (음수 방지) |
| 개수가 오히려 늘어남(오검출) | 5 | 6 | -1 | 2 | 주문 수량까지만 보정 (`min` 으로 상한) |

각 라운드는 홈 복귀 → 안정화 대기 → 인지 → remaining 계산 순이며, remaining 이 모두 0 이면 즉시 끝난다. 남아 있으면 그 수량으로 새 `OrderBook` 을 만들어 §4.3 의 루프를 `verifyN` 단계로 다시 돈다. 라운드는 최대 5회다. 마지막 라운드의 보정 주문에 skip 된 수량이 남아 있으면 `/task/result` 가 `failure counts=… correction=… skipped=…` 로 나가고, 그렇지 않으면 `success counts=… final_counts=… skipped=…` 다. 설계 배경과 시나리오는 [검증 루프 보고서](../docs/07_verification_and_correction_loop.md) 에 더 자세히 있다.

### 4.10 재고·예외 기록

`db_logging_enabled` 가 true 이고 `cobot_db` 를 import 할 수 있으면 Supabase 에 기록한다. **모든 DB 호출은 예외를 삼키고 경고 로그만 남긴다.** 네트워크나 권한 문제가 로봇 사이클을 멈추게 하지 않기 위해서다([구현](cobot_task_manager/task_manager_node.py#L419-L464)).

| 시점 | 기록 | 내용 |
|---|---|---|
| 픽 성공 | 재고 차감 | 해당 클래스 -1, 사유 `primary_pick_success` 또는 `verifyN_pick_success` |
| 군집 push 액션 불가·타임아웃 | `exception_logs` | `cluster_push` / `MOTION_FAIL` / `action_unavailable_or_timeout`, 진입점 좌표 |
| 군집 push 가 실패 코드 반환 | `exception_logs` | `cluster_push` / `MOTION_FAIL` / 실패 코드·메시지, 종점 좌표 |
| 검증 라운드에서 부족분 발견 | `exception_logs` | `verification_round` / `COUNT_MISMATCH` / `error_code` = 부족 개수, `round=N ordered=… moved=… missing=…` |
| 검증 단계의 보정 픽 실패 | `exception_logs` | `verification_round` / `MOTION_FAIL` / 실패 코드, 대상 좌표 |

primary 단계의 픽 실패는 기록하지 않는다. 재시도·skip 으로 처리되고, 결국 채워지지 않으면 검증에서 `COUNT_MISMATCH` 로 잡히므로 중복이 되기 때문이다. `task_name` 이 `cluster_push`·`verification_round` 두 가지뿐인 것은 테이블의 CHECK 제약과 맞춘 것이다. 스키마와 권한은 [데이터 백엔드 보고서](../docs/report/05-data-backend.md) 참조.

## 5. 설계 결정과 근거

| 결정 | 대안 | 근거 | 대가 |
|---|---|---|---|
| 사이클 루프를 워커 스레드 + future 폴링으로 구현 | 콜백 체인 또는 async 상태 머신 | 절차가 위에서 아래로 읽히는 순차 코드가 되고, executor 재진입 문제가 없다 | 0.05 s 폴링 지연, 스레드 간 상태 공유 주의 |
| 주문 공급원을 `fetch()` 하나로 추상화 | 노드가 Supabase 를 직접 호출 | mock → file → Firestore → Supabase 로 백엔드가 바뀌는 동안 사이클 코드는 그대로였다 | 공급자 세 개의 combo 파싱이 복붙 상태 |
| `request_id` 로 중복 주문 거부 | 주문 행을 읽고 지우기 | 읽기 전용으로 충분하고 웹 화면이 같은 행을 계속 구독할 수 있다 | 노드를 재시작하면 기억이 사라져 직전 주문이 다시 실행될 수 있다 |
| 면적 우선 대상 선택 | confidence 우선, 최근접 우선 | 가려지지 않은 단독 대상을 먼저 집어 파지 성공률을 높인다 | 이동 거리 최적화는 하지 않는다 |
| 군집을 가장자리 간격(gap)으로 판정 | 중심 거리 임계값 | 견과류 크기와 방향이 달라도 같은 기준이 된다(초기 중심 거리 30~35 mm → gap 10 mm) | OBB 실측 크기와 yaw 의 정확도에 의존 |
| 닫은 그리퍼로 밀어 분리 | 군집을 건너뛰기, 흡착 그리퍼 | 추가 하드웨어 없이 기존 액션·그리퍼로 해결 | push 가 다른 견과류를 건드릴 수 있고, 한 번에 풀린다는 보장이 없다 |
| 개수 차이로 사후 검증 | 배출부 카메라·무게 센서 | 기존 카메라만으로 "실제로 옮겨졌는가" 를 확인 | 개체를 식별하지 않으므로 외란·오검출에 영향받는다(§9) |
| DB 오류를 삼킴 | 실패 시 사이클 중단 | 시연 중 네트워크 문제로 로봇이 서는 일을 방지 | 기록 누락이 조용히 발생할 수 있다 |
| 실패 코드에 따라 재시도/skip/중단 분리 | 모든 실패에 재시도 | 원인을 모르는 채 로봇을 계속 움직이지 않는다 | 일시적 모션 오류에도 사이클 전체가 중단된다 |

## 6. 설정값과 튜닝 이력

`git log -- cobot_task_manager/config/task_manager.yaml` 과 관련 파일에서 확인되는 변경이다.

| 날짜 | 커밋 | 변경 |
|---|---|---|
| 2026-05-06 | `a828956` | 패키지와 초기 설정 추가 |
| 2026-05-07 | `b6cecd8` | `file` 주문 공급원과 `/task/start` 트리거 경로 추가 |
| 2026-05-07 | `9133df1` | `inter_pick_delay_sec` 도입 (이동 중 프레임으로 인한 좌표 오차 수정), 후보 z 범위 0\~500 → 40\~80, 배출 z 70 → 90 |
| 2026-05-07 | `9402030` | 클래스별 z 오프셋을 `cobot_config/config/pick_offsets.yaml` 로 이전 |
| 2026-05-09 | `2ab751b` | 검증 라운드 도입 |
| 2026-05-09 | `68d2674` | 군집 push 도입: 임계값 30, 진입 25, 배율 1.5, z +2, 상한 2 |
| 2026-05-09 | `e3bd8f0` | cashew z 오프셋 0.0 → -2.0 |
| 2026-05-10 | `5b3df4d` | `firestore` 주문 공급원 추가 |
| 2026-05-11 | `75d496d` | x·y 오프셋 축 추가, z 를 전 클래스 -2.0 으로, 군집 임계값 30 → 35, push 상한 2 → 10 |
| 2026-05-11 | `69e86dd` | `supabase` 주문 공급원과 DB 기록 추가 |
| 2026-05-11 | `6f930e2` | 배출 y -150 → -110, 사전 개방 여유 8 → 9, 군집 임계값 35 → 15, push z +2 → +1, almond z -2.5, walnut y -1 |
| 2026-05-12 | `297106b` | 군집 판정을 중심 거리에서 gap 으로 변경, 임계값 15 → 13, 배출 y -110 → -123, 여유 9 → 12, push z +1 → +3 |
| 2026-05-13 | `35bb7a3` | 배출 y -123 → -125, 군집 임계값 13 → 10 |

군집 임계값이 30 → 35 → 15 → 13 → 10 으로 움직인 것은 판정 기준 자체가 바뀐 결과다. 중심 거리 기준에서는 호두 두 알이 닿아 있어도 걸리도록 값을 키워야 했고, gap 기준으로 바꾼 뒤에야 크기와 무관한 작은 값으로 내려올 수 있었다. 코드 기본값(35.0)은 중심 거리 시절의 값이 남은 것이다.

## 7. 실행·단독 검증 방법

### 7.1 mock 통합 실행 (로봇·카메라·DB 불필요)

```bash
# 터미널 1 — 로봇 제어 (mock 백엔드)
ros2 launch cobot_robot_control robot_control.launch.py

# 터미널 2 — 가짜 인지 (4종 × 2개 고정 장면)
ros2 run cobot_perception mock_perception_node

# 터미널 3 — task manager (트리거 대기, DB 기록 끔, 검증 끔)
ros2 run cobot_task_manager task_manager_node --ros-args \
  --params-file $(ros2 pkg prefix cobot_task_manager)/share/cobot_task_manager/config/task_manager.yaml \
  -p autostart:=false -p db_logging_enabled:=false -p verification_enabled:=false

# 터미널 4 — 관찰과 트리거
ros2 topic echo /task/status &
ros2 topic echo /task/result &
ros2 service call /task/start std_srvs/srv/Trigger "{}"
```

2026-11-30 에 소스 트리의 세 노드를 한 프로세스에 올려 mock 주문(아몬드 1개)으로 실측한 결과는 다음과 같다.

| 조건 | `/task/status` 순서 | `/task/result` | place_ready 상승 에지 | 인지 호출 |
|---|---|---|---|---|
| 검증 끔 | `init → detect primary → select_target almond → pick_and_place almond → done` | `success counts={… 0 …} final_counts=None skipped=[]` | 1 | 1 |
| 검증 켬, 2라운드 | 위 흐름 뒤에 `verify round=1 → detect verify1 → select_target → pick_and_place → verify round=2 → …` 반복 후 `done` | `success … final_counts={'almond': 2, …}` | **3** | 6 |

실행 중 두 번째 `/task/start` 는 `success=False, "task already running"` 으로 거절됐다.

**mock 에서 검증을 꺼야 하는 이유.** `mock_perception_node` 는 매번 같은 8개를 돌려주므로 "집어도 개수가 줄지 않는" 장면이 된다. 검증을 켜 두면 매 라운드가 주문 전량을 부족분으로 계산해 다시 집는다. 위 실측에서 주문 1개에 픽이 3번 일어난 것이 그 결과이며, 기본 5라운드면 주문의 6배를 집는다. 검증 로직 자체를 시험하려면 장면이 변하는 인지가 필요하다.

**DB 기록을 꺼야 하는 이유.** `.env` 가 탐색되면 mock 실행의 픽 성공이 실제 Supabase 재고를 차감한다.

### 7.2 운영 실행

운영에서는 [cobot_bringup](../cobot_bringup/README.md) 의 `bringup_supabase.launch.py` 가 이 노드를 `order_source:=supabase` 로 띄우고, 웹 화면이 rosbridge 를 통해 `/task/start` 를 호출한다. 이 launch 는 `task_autostart` 를 따로 지정하지 않아 기본값 true 로 동작하므로, 기동 직후 워커가 한 번 돌아 `robot_session` 의 현재 행을 읽는다(§9-3). 트리거로만 움직이게 하려면 `task_autostart:=false` 를 명시한다. 전체 순서는 [워크플로 보고서](../docs/report/03-workflow.md) 와 [실행 매뉴얼](../docs/03_run_manual.md) 을 따른다. 디버깅에는 다음 명령이 유용하다.

```bash
ros2 topic echo /task/status            # 상태 전이
ros2 topic echo /task/result            # 사이클 결과
ros2 param get /task_manager_node cluster_dist_threshold_mm
```

파라미터는 생성자에서 한 번 읽어 멤버 변수에 보관하므로, `ros2 param set` 으로 바꿔도 실행 중인 노드에는 반영되지 않는다. yaml 을 고치고 노드를 재시작해야 한다.

## 8. 테스트

| 파일 | 건수 | 검증 내용 |
|---|---|---|
| [test_order_provider_db.py](test/test_order_provider_db.py) | 5 | `DBOrderProvider`: 정상 응답의 수량 변환, 서비스 없음·실패 응답·타임아웃 시 예외, 정지 콜백에 의한 대기 중단. 가짜 클라이언트·future 를 써서 노드를 spin 하지 않는다 |
| [test_pick_offsets.py](test/test_pick_offsets.py) | 8 | 오프셋 로더: 명시 경로 우선, 일부 누락 시 기본값 보충, 잘못된 값 처리, 최상위 키 누락, 환경변수 경로, 명시 경로가 환경변수보다 우선, 리포지토리의 실제 YAML 파싱 |

```bash
cd cobot_task_manager && python3 -m pytest test -q
```

2026-11-30 실측 결과: **12 passed, 1 failed**.

실패한 것은 `test_pick_offsets.py::test_missing_file_falls_back_to_defaults` (`assert -1.0 == 0.0`)다. 테스트는 "존재하지 않는 경로를 주면 내장 기본값이 나온다" 고 기대하지만, 로더는 명시 경로가 없으면 **다음 후보로 넘어간다**([pick_offsets.py#L132-L134](cobot_task_manager/pick_offsets.py#L132-L134)). 설치된 share 디렉토리나 소스 트리에 실제 `pick_offsets.yaml` 이 있으므로 그 값(almond y = -1.0)이 읽힌다. 즉 로더는 주석에 적힌 4단계 탐색대로 동작하고 있고, 실제 YAML 이 존재하는 환경에서는 이 테스트의 전제가 성립하지 않는다. 환경에 의존하지 않게 하려면 테스트에서 후보 경로 목록을 대체해야 한다. 이번 문서화 작업에서는 코드를 수정하지 않았다.

테스트가 다루지 않는 영역: `choose_target`, `choose_cluster_plan`, `RetryPolicy`, `_remaining_from_verification`, 세 가지 `request_id` 기반 공급자, 노드의 사이클 루프. 모두 ROS 없이 시험 가능한 순수 로직이라 단위 테스트 추가 비용이 낮다. 전체 시험 현황은 [테스트 보고서](../docs/report/06-testing.md) 에 있다.

## 9. 알려진 한계와 개선 방향

| # | 한계 | 근거 | 개선 방향 |
|---|---|---|---|
| 1 | **검증이 개수 비교일 뿐 개체를 추적하지 않는다.** 사이클 중 사람이 견과류를 넣거나 빼면, 또는 마지막 인지가 하나를 놓치면 remaining 이 틀린다. 놓친 경우에는 부족분이 있는데도 완료로 판정된다 | [task_manager_node.py#L513-L528](cobot_task_manager/task_manager_node.py#L513-L528) | 배출부 확인 센서, 다중 프레임 합의로 개수 확정 |
| 2 | 장면의 개수가 줄지 않으면(고정 장면, 집은 뒤 다시 떨어짐) 라운드마다 다시 집고, 마지막 보정 픽만 성공하면 결과는 `success` 다 | §7.1 실측 | 라운드 간 개수 변화가 없으면 중단하고 실패로 보고 |
| 3 | **`autostart` 기본값이 true 이고 `bringup_supabase.launch.py` 가 이를 끄지 않는다.** 기동 직후 워커가 주문을 조회하므로, `robot_session` 에 `success=true` 인 이전 주문이 남아 있으면 `/task/start` 없이 그 주문이 실행된다(재시작으로 `request_id` 기억이 사라진 상태이기 때문). `success=false` 면 `aborted order_fetch_failed` 가 한 번 발행되고 이후 트리거는 정상 동작한다 | [bringup_supabase.launch.py](../cobot_bringup/launch/bringup_supabase.launch.py#L99-L112), [task_manager_node.py#L350-L351](cobot_task_manager/task_manager_node.py#L350-L351) | 운영 launch 에서 `task_autostart:=false` 를 기본으로 |
| 4 | 사이클 도중 멈출 인터페이스가 없다. `/task/stop` 이 없고, 정지 이벤트는 노드 종료 시에만 설정된다. 따라서 `safety_stop` 상태는 사실상 종료 과정에서만 나타난다 | [task_manager_node.py#L372-L373](cobot_task_manager/task_manager_node.py#L372-L373) | `/task/stop` 서비스 추가, goal cancel 과 `/robot/stop` 연동 |
| 5 | 액션 결과가 60 s 안에 오지 않으면 `aborted` 로 끝내지만 **goal 을 취소하지 않는다.** 로봇은 하던 동작을 계속한다 | [task_manager_node.py#L591-L594](cobot_task_manager/task_manager_node.py#L591-L594) | 타임아웃 시 `cancel_goal_async` 호출 |
| 6 | workspace 가 로봇 제어(z 0\~500)와 이 노드(z 40\~80)에 따로 정의돼 있다 | 두 yaml | 공용 설정으로 단일화 |
| 7 | `yaml` 없이 실행하면 코드 기본값(z 0~500, 군집 임계값 35, 배출 z 340 등)이 운영 값과 크게 다르다 | §3.2 | 코드 기본값을 운영 값과 맞추거나 필수 파라미터로 선언 |
| 8 | `cluster_push` 의 `dist=` 와 `ClusterPlan.neighbor_distance_mm` 는 판정에 쓰는 gap 이 아니라 **중심 거리**다. 로그만 보면 임계값(10 mm)과 맞지 않아 보인다 | [cluster_policy.py#L111-L117](cobot_task_manager/cluster_policy.py#L111-L117) | gap 을 함께 기록 |
| 9 | 워커 스레드의 예상 밖 예외는 잡히지 않는다. 스레드가 조용히 끝나고 `/task/result` 가 나가지 않아 웹 화면이 타임아웃까지 기다린다 | [task_manager_node.py#L848-L950](cobot_task_manager/task_manager_node.py#L848-L950) | `_run` 전체를 감싸 `aborted` 로 보고 |
| 10 | 노드를 재시작하면 `request_id` 기억이 사라져, Supabase 에 남아 있는 직전 주문이 다시 실행될 수 있다 | [order_provider.py#L379-L384](cobot_task_manager/order_provider.py#L379-L384) | 처리 완료 표시를 DB 에 기록 |
| 11 | 클래스별 push 횟수가 검증 라운드를 포함한 사이클 전체에서 누적된다 | [task_manager_node.py#L852](cobot_task_manager/task_manager_node.py#L852) | 라운드별 초기화 여부 결정 |
| 12 | 사전 개방 비활성 조건의 설명이 어긋난다. 파라미터 선언부 주석은 "여유 ≤ 0 이면 비활성", yaml 은 "< 0", 코드는 `>= 0.0` 이면 활성(즉 음수일 때만 비활성)이다 | [#L116-L118](cobot_task_manager/task_manager_node.py#L116-L118), [#L554](cobot_task_manager/task_manager_node.py#L554) | 주석 정정 |
| 13 | 모듈 설명이 구현보다 오래됐다. `order_provider.py` 머리말은 공급자를 3종으로, 노드 머리말은 mock·db 2종으로 적고 있으나 실제는 5종이다. `pick_offsets.yaml` 주석은 "누락 키는 0.0" 이라 하나 walnut z 의 내장 기본값은 -1.0 이다 | 각 파일 머리말 | 주석 정정 |
| 14 | [팀 문서](../docs/02_ros_node_architecture.md) 는 군집을 "같은 클래스 후보" 사이의 판정으로 설명하지만, 코드는 클래스와 무관하게 가장 가까운 유효 검출을 이웃으로 삼는다 | [cluster_policy.py#L123-L162](cobot_task_manager/cluster_policy.py#L123-L162) | 문서 정정 |
| 15 | `db` 주문 공급원은 서버가 없어 사용할 수 없다 | [cobot_msgs README](../cobot_msgs/README.md) | 제거 또는 서버 구현 |

## 10. 관련 문서

- [cobot_msgs](../cobot_msgs/README.md) — 액션·서비스·검출 메시지 정의와 `failure_code`
- [cobot_robot_control](../cobot_robot_control/README.md) — goal 을 실행하는 쪽: 시퀀스 단계, workspace guard, 군집 push 동작
- [cobot_perception](../cobot_perception/README.md) · [cobot_object_detection](../cobot_object_detection/README.md) — 검출과 좌표 변환
- [cobot_config](../cobot_config/README.md) — `pick_offsets.yaml`
- [cobot_db](../cobot_db/README.md) · [데이터 백엔드 보고서](../docs/report/05-data-backend.md) — 재고·예외 테이블
- [cobot_voice](../cobot_voice/README.md) — `/task/status`·`/task/result` 를 웹으로 전달하는 브리지
- [scripts](../scripts/README.md) — 이 노드 없이 인지·픽을 직접 호출하는 보조 스크립트
- [아키텍처 보고서](../docs/report/02-architecture.md) · [워크플로 보고서](../docs/report/03-workflow.md) · [테스트 보고서](../docs/report/06-testing.md) · [트러블슈팅 보고서](../docs/report/07-troubleshooting.md) · [회고](../docs/report/08-retrospective.md)
- 팀 문서: [군집 처리 설계](../docs/05_clustered_nuts_handling.md) · [검증 루프 보고서](../docs/07_verification_and_correction_loop.md) · [군집 처리 구현 보고서](../docs/08_cluster_handling_implementation.md)
