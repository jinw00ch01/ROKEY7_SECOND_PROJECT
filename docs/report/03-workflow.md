# 03. 동작 흐름 명세

[← 메인 README](../../README.md) · [문서 지도](README.md) · 이전: [02. 아키텍처](02-architecture.md) · 다음: [04. 음성·웹 파이프라인](04-voice-web-pipeline.md)

주문 한 건이 호출어에서 완료 안내까지 가는 길을 시간 순서로 따라간다. 각 구간의 내부 알고리즘은 해당 패키지 README 에 있고, 여기서는 **구간 사이에 무엇이 오가는지**와 **어긋났을 때 어디로 빠지는지**를 다룬다.

## 1. 전체 시퀀스

<p align="center">
  <img src="../assets/demo-end-to-end.gif" alt="음성 주문 화면과 로봇의 견과류 집기 시연" width="720"><br>
  <sub>최종 시연 — 화면의 진행 막대가 "로봇 동작 중"에 머무는 동안 로봇이 조합의 견과류를 하나씩 집어 컨베이어에 놓는다. 화면 아래 "Active Nut" 이 지금 집는 종류다.</sub>
</p>

```mermaid
sequenceDiagram
    autonumber
    actor U as 사용자
    participant W as 웹 UI
    participant AI as OpenAI
    participant DB as Supabase
    participant TM as task_manager
    participant P as perception
    participant RC as robot_control
    participant CV as conveyor
    participant BR as status_bridge

    U->>W: 호출어
    W->>DB: display_state = wake_detected
    W->>U: 직업 질문 (TTS)
    U->>W: 답변 (5초 녹음)
    W->>AI: Whisper 전사, gpt-4o 분석
    W->>U: 포만감 질문 (TTS)
    U->>W: 답변 (5초 녹음)
    W->>AI: Whisper 전사, gpt-4o 분석
    W->>DB: combo, success, request_id 게시
    W->>TM: /task/start (rosbridge)
    TM->>DB: 주문 읽기, request_id 중복 확인
    TM->>RC: /robot/home
    TM->>P: detect_once (처음 개수)
    loop 주문 수량만큼
        TM->>P: detect_once
        P->>RC: get_current_pose
        P-->>TM: 검출 목록 (베이스 좌표)
        TM->>RC: pick_and_place goal
        RC-->>TM: stage 피드백
        RC->>CV: place_ready 상승
        CV->>CV: R80 을 5초 구동 후 STOP
        RC-->>TM: 결과
        TM->>DB: 재고 -1
    end
    loop 검증 라운드 최대 5회
        TM->>RC: /robot/home
        TM->>P: detect_once (나중 개수)
        TM->>TM: 부족분 계산, 있으면 다시 집기
    end
    TM->>BR: /task/status, /task/result
    BR->>DB: robot_state = task_done
    DB-->>W: Realtime UPDATE
    W->>U: 완료 안내, 5초 뒤 대기 화면
```

## 2. 구간별 계약

구간 사이에서 "누가 무엇을 보장하고 무엇을 기대하는지"를 표로 고정한다.

| # | 구간 | 보내는 쪽이 보장 | 받는 쪽이 기대 | 어긋나면 |
|---|---|---|---|---|
| 1 | 웹 → DB (주문) | `success=true`, `combo=[{nut,count}]`, 새 `request_id` | 세 값이 한 번의 쓰기로 들어옴 | `success=false` 면 주문 거부 |
| 2 | 웹 → task_manager | DB 쓰기가 끝난 **뒤** `/task/start` 호출 | 호출 시점에 주문이 이미 있음 | 순서가 바뀌면 이전 주문의 `request_id` 로 거부 |
| 3 | task_manager → perception | 로봇이 정지해 있음(홈 이동 후, 픽 뒤 0.5 s 대기) | 요청 이후 색상 프레임만 사용 | 2초 안에 1장도 못 받으면 실패 응답. 1~4장이면 그만큼으로 융합 |
| 4 | perception → robot_control | — | 현재 TCP 자세 응답 | 미가용·타임아웃이면 `detect_once` 전체가 실패 응답(`tcp source error`) |
| 5 | task_manager → robot_control | 좌표가 작업 영역 안, 파지 폭이 15~80 mm | 동시에 goal 하나만 | 영역 밖이면 `failure_code=5`, 중복이면 거부 |
| 6 | robot_control → conveyor | 그리퍼가 열렸고 TCP 가 놓는 위치 ±3 mm 일 때만 True | 상승 에지 1회 = 이송 1회 | 구동 중 다시 에지가 와도 무시 |
| 7 | task_manager → bridge → DB | 상태 문자열 `"<state> <info>"` | 알려진 상태만 옮김 | 모르는 상태는 버림 |
| 8 | DB → 웹 | `robot_state` 가 `task_done` 또는 `error` 로 바뀜 | 180초 안에 도착 | 넘으면 시간 초과 오류 표시 |

## 3. 작업 관리자 상태 머신

```mermaid
stateDiagram-v2
    [*] --> idle
    idle --> init: /task/start 또는 autostart
    init --> aborted: 주문 읽기 실패, 홈 실패, 첫 검출 실패
    init --> detect: 주문 확보, 처음 개수 기록
    detect --> select_target: 검출 성공
    detect --> detect: 대상 없음, 재시도
    select_target --> cluster_push: 이웃과 간격 10 mm 미만
    select_target --> pick_and_place: 단독 대상
    cluster_push --> detect: 밀기 성공 후 재관측
    cluster_push --> pick_and_place: 밀기 실패, 그대로 시도
    cluster_push --> aborted: 액션 응답 없음
    pick_and_place --> detect: 성공 또는 재시도
    pick_and_place --> aborted: 모션 실패, 영역 위반
    pick_and_place --> verify: 주문 소진
    verify --> detect: 부족분 있음
    verify --> done: 부족분 없음 또는 라운드 소진
    verify --> aborted: 검증 검출 실패
    detect --> safety_stop: 정지 요청
    pick_and_place --> safety_stop: 정지 요청
    done --> [*]
    aborted --> [*]
    safety_stop --> [*]
```

| 상태 | 발행 시점 | 부가정보(`info`) | 화면에 옮겨지는 값 |
|---|---|---|---|
| `idle` | 발행하지 않음 | — | — |
| `init` | `_run` 시작 | — | `detecting` |
| `detect` | 매 반복의 검출 직전 | 단계명(`primary`, `verify1`…) | `detecting` |
| `select_target` | 대상 종류가 정해진 뒤 | 종류 | `picking` + 종류 |
| `cluster_push` | 밀기 goal 직전 | 종류 | **옮겨지지 않음** |
| `pick_and_place` | 집기 goal 직전 | 종류 | `picking` + 종류 |
| `verify` | 검증 라운드 진입 | `round=N` | **옮겨지지 않음** |
| `done` | 정상 종료 | — | `task_done` |
| `aborted` | 중단 | 사유 | `error` + 사유 |
| `safety_stop` | 정지 신호로 종료 | — | `error` |

종료 사유 문자열(`/task/result` 와 `aborted` 의 부가정보)은 다음 일곱 가지다:
`order_fetch_failed`, `home_failed`, `initial_verify_detect_failed`, `final_verify_detect_failed`, `cluster_push_failure`, `action_failure`, `failure_code=<n>`.

## 4. 픽 한 번의 내부

```mermaid
sequenceDiagram
    participant TM as task_manager
    participant P as perception
    participant RC as robot_control
    participant G as RG2
    participant CV as conveyor

    TM->>P: detect_once
    Note over P: 요청 이후 프레임 5장 수집<br/>YOLO 추론, 융합<br/>깊이 중앙값, 베이스 좌표 변환
    P-->>TM: DetectedObjectArray
    Note over TM: 종류, 신뢰도 0.40 이상, 영역 안<br/>면적이 큰 것 우선<br/>파지 폭 = 짧은 변 + 12 mm
    TM->>RC: goal (좌표, 각, 폭, 놓는 자세)
    RC->>G: 폭 설정 (pre_grasp_width)
    RC->>RC: 접근 (대상 위 80 mm)
    RC->>RC: 하강 (저속)
    RC->>G: 닫기
    G-->>RC: grip_detected
    alt 파지 미감지
        RC-->>TM: failure_code 2
    else 파지 감지
        RC->>RC: 들어올림, 이송
        RC->>G: 열기
        Note over RC: 열림 + TCP 가 놓는 위치 ±3 mm
        RC->>CV: place_ready True
        RC->>RC: 후퇴, 홈
        RC-->>TM: success
    end
```

피드백으로 올라오는 stage 이름: `pre_grasp_width → approach → grasp → verify_grip → lift → transit → place → retreat → home`.
군집 밀기일 때는 `close_gripper → approach → descend → push → retreat → home → open` 이다.

<p align="center">
  <img src="../assets/demo-gripper-pick.gif" alt="그리퍼가 견과류를 집어 옮기는 장면을 여러 각도에서 촬영한 모음" width="640"><br>
  <sub>일반 픽의 실제 모습 — 여러 각도에서 촬영한 장면 모음이다.</sub>
</p>

## 5. 군집 분산 분기

대상을 고른 뒤 집기 전에 한 번 더 판단한다.

```mermaid
flowchart TD
    A["대상 선택"] --> B{"가장 가까운 이웃과<br/>가장자리 간격 10 mm 미만"}
    B -- 아니오 --> P["집기"]
    B -- 예 --> C{"이 종류의 밀기 횟수<br/>10회 미만"}
    C -- 아니오 --> P
    C -- 예 --> D["두 중심을 잇는 선의 수직 방향으로<br/>양쪽 25 mm 지점을 진입 후보로"]
    D --> E{"다른 견과류에<br/>막히지 않은 후보가 있는가"}
    E -- 없음 --> P
    E -- 있음 --> F["진입점에서 대상을 지나<br/>반대편으로 밀기"]
    F --> G["0.5초 대기 후 다시 검출"]
    G --> A
```

간격은 중심 사이 거리에서 각 회전 사각형의 반폭 투영을 뺀 값이다. 진입 후보가 둘 다 유효하면 y 가 큰 쪽을 고른다. 계산 과정은 [cobot_task_manager README](../../cobot_task_manager/README.md) 와 [팀 문서 08](../08_cluster_handling_implementation.md) 에 있다.

## 6. 컨베이어 연동

```mermaid
sequenceDiagram
    participant RC as robot_control
    participant CV as conveyor_serial_node
    participant AR as Arduino

    loop 10 Hz
        RC->>CV: place_ready (False)
    end
    Note over RC: 그리퍼 열림 + TCP 가 놓는 위치
    RC->>CV: place_ready (True)
    Note over CV: False 에서 True 로 바뀐 순간만 반응
    CV->>AR: R80
    AR-->>CV: OK
    Note over CV: 5.0초 1회성 타이머
    CV->>AR: STOP
    AR-->>CV: OK
    Note over RC: 후퇴하면 다시 False
```

- 로봇 제어 노드는 컨베이어의 존재를 모른다. 토픽만 발행한다.
- 컨베이어 노드는 `/conveyor_cmd` 로 수동 명령(`F`/`R` + 1~100, `STOP`)도 받는다.
- 이송량은 "속도 80 으로 5초"라는 시간으로만 정해진다. 벨트가 실제로 얼마나 갔는지는 확인하지 않는다.

상세: [conveyor_controller README](../../conveyor_controller/README.md).

## 7. 검증과 보정

작업 전후의 개수 차이로 "실제로 옮겨진 수"를 추정한다.

```
옮겨진 수 = max(0, 처음 개수 − 나중 개수)
남은 수   = min(주문 수, max(0, 주문 수 − 옮겨진 수))
```

| 상황 | 주문 | 처음 | 나중 | 옮겨진 수 | 남은 수 | 결과 |
|---|---|---|---|---|---|---|
| 정상 | 2 | 5 | 3 | 2 | 0 | 종료 |
| 1개 낙하(작업면으로 되돌아옴) | 2 | 5 | 4 | 1 | 1 | 1개 더 집기 |
| 검출 흔들림으로 나중이 더 많음 | 2 | 5 | 6 | 0 | 2 | 주문 수로 제한 |
| 과다 이동 | 2 | 5 | 2 | 3 | 0 | 종료(음수 방지) |

라운드마다 홈으로 돌아가 다시 세고, 부족분이 0 이면 즉시 끝낸다. 최대 5 라운드다. 부족분이 생긴 종류는 `exception_logs` 에 `COUNT_MISMATCH` 로 남는다.

## 8. 실패 경로 정리

| 발생 지점 | 조건 | 처리 | 최종 상태 | 사용자에게 보이는 것 |
|---|---|---|---|---|
| 웹 | 마이크 권한 거부, 전사 실패 | 예외 → `publishError` | — | 오류 화면, 5초 뒤 대기 |
| 웹 | 직업 분석 실패 | 재질문 1회 → 무작위 2종 | — | 정상 진행 |
| 웹 | rosbridge 연결 실패 | 경고 로그만, 완료 대기는 계속 | — | 180초 뒤 시간 초과 |
| 주문 | DB 읽기 실패, `success=false`, 중복 `request_id` | 중단 | `aborted order_fetch_failed` | 오류 |
| 초기화 | 홈 서비스 실패 | 중단 | `aborted home_failed` | 오류 |
| 검출 | 대상 종류가 안 보임 | 다시 검출, 연속 2회면 그 종류를 건너뜀 | 계속 | 계속 |
| 군집 | 밀기 액션 응답 없음 | 예외 로그 + 중단 | `aborted cluster_push_failure` | 오류 |
| 군집 | 밀기 실패 응답 | 예외 로그, 그대로 집기 시도 | 계속 | 계속 |
| 집기 | `failure_code=2` 파지 미감지 | 다시 시도, 연속 2회면 그 종류를 건너뜀 | 계속 | 계속 |
| 집기 | `failure_code=3` 모션 실패 | 중단 | `aborted failure_code=3` | 오류 |
| 집기 | `failure_code=4` 정지·취소 ² | 중단 | `aborted failure_code=4` | 오류 |
| 집기 | `failure_code=5` 영역 위반 | 중단 | `aborted failure_code=5` | 오류 |
| 집기 | 액션 60초 무응답 | 중단 | `aborted action_failure` | 오류 |
| 검증 | 5 라운드 후에도 부족 | `done` 발행 후 결과는 실패 | `done` + 실패 결과 | **완료로 표시됨** ¹ |
| 기록 | 재고·예외·상태 쓰기 실패 | 경고 로그만 | 영향 없음 | 영향 없음 |

¹ `done` 상태가 실패 결과보다 먼저 발행되고, 웹은 처음 도착한 `task_done` 에서 대기를 끝낸다. 브리지는 곧이어 `robot_state=error` 와 사유를 쓰지만 웹은 이미 완료 처리로 넘어간 뒤다. 보정이 끝내 실패해도 화면 제목은 완료가 된다(KI-19).

² `/robot/stop` 은 진행 중인 모션을 즉시 끊지 않는다. 정지 플래그를 세우고 그리퍼를 열며, 시퀀스가 다음 확인 지점(접근·파지·이송 진입 전)에 도달했을 때 중단된다(KI-16).

## 9. 시간 예산

코드에 정해진 대기 시간과 한도를 한곳에 모은다. 실측 소요 시간이 아니라 **설정값**이다.

| 항목 | 값 | 위치 |
|---|---|---|
| 답변 녹음 | 5.0 s × 질문당 1회(재질문 시 +1) | `orchestrator.ts` |
| `/task/start` 응답 대기 | 5.0 s | `rosbridge.ts` |
| 프레임 수집 한도 | 최대 2.0 s (5장이 모이면 즉시 종료) | `perception.yaml` |
| TCP 자세 조회 한도 | 5.0 s | `perception.yaml` |
| 서비스 응답 한도 | 10 s | `task_manager.yaml` |
| 액션 응답 한도 | 60 s | `task_manager.yaml` |
| 픽 사이 안정화 대기 | 0.5 s | `task_manager_node.py` 기본값 (YAML 에 없음) |
| 컨베이어 구동 | 5.0 s | `conveyor_controller.yaml` |
| 웹의 로봇 완료 대기 | 180 s | `session.ts` |
| 결과 표시 후 대기 화면 복귀 | 5.0 s | `orchestrator.ts` |

주문이 최대일 때(4종 × 3개 = 12개) 픽 한 번이 15초를 넘으면 180초 한도에 걸린다. 한도에 걸리면 로봇은 계속 동작하지만 화면은 시간 초과 오류를 보인다(KI-20).
