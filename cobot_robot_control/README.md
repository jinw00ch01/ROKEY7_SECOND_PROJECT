# cobot_robot_control — 픽앤플레이스 액션 서버와 로봇·그리퍼 추상화

[← 메인 README](../README.md) · [프로덕트 보고서](../docs/report/README.md)

`cobot_robot_control` 은 "이 좌표의 견과류를 집어 저기에 놓아라" 라는 한 건의 요청을 Doosan M0609 의 모션과 OnRobot RG2 그리퍼 동작으로 바꾸는 **실행 계층**이다. 무엇을 집을지는 판단하지 않는다(그것은 [cobot_task_manager](../cobot_task_manager/README.md) 의 몫이다). 대신 받은 좌표가 안전한지 스스로 다시 검사하고, 단계별 진행을 피드백하며, 실패를 원인별 코드로 분류해 돌려준다. 모션·그리퍼 백엔드를 파라미터로 교체할 수 있어 같은 코드가 실기와 하드웨어 없는 mock 환경에서 모두 동작한다.

---

## 1. 한눈에 보기

| 항목 | 내용 |
|---|---|
| 역할 | `PickAndPlace` 액션 실행, 홈 복귀·정지·TCP 조회 서비스, 컨베이어 트리거 신호 발행 |
| 입력 | 액션 goal(파지 좌표·yaw·사전 개방 폭·배출 자세), `/robot/home`·`/robot/stop` 호출 |
| 출력 | 액션 feedback(stage)·result(`failure_code`), `/conveyor/place_ready` (Bool), `/robot/get_current_pose` 응답 |
| 하드웨어 | Doosan M0609 (`DSR_ROBOT2`), OnRobot RG2 (Modbus TCP) |
| 실행 파일 | `robot_control_node` (네임스페이스 `dsr01` 에서 실행) |
| 책임 경계 | 대상 선택·재시도 정책·주문 관리는 하지 않는다. 좌표 보정 중 "그리퍼 TCP 편심" 만 이 계층에서, "클래스별 오프셋" 은 task manager 에서 적용한다 |

## 2. 디렉토리 구성

```
cobot_robot_control/
├── cobot_robot_control/
│   ├── robot_control_node.py     # 노드 본체: 파라미터, 백엔드 선택, 액션/서비스, helper 노드·Executor
│   ├── motion_sequence.py        # 순수 함수형 시퀀스: execute_pick_and_place / execute_closed_gripper_push
│   ├── doosan_motion_client.py   # DSR_ROBOT2 래퍼(real) + MockMotionClient
│   ├── gripper_controller.py     # RG2 Modbus 백엔드 + Mock 백엔드 + wait_until_idle
│   └── pose_converter.py         # (xyz, yaw) / (xyz, zyz) → Doosan posx 변환
├── config/
│   ├── robot_control.yaml        # 기본값: mock 백엔드 (하드웨어 없이 안전)
│   └── robot_control.real.yaml   # 실기: real + modbus
├── launch/robot_control.launch.py
└── test/test_motion_sequence_workspace.py
```

`motion_sequence.py` 는 ROS 에 의존하지 않는다. `motion`·`gripper` 객체와 콜백만 받는 함수라서 mock 을 넣어 단위 테스트할 수 있고(§8), 노드는 이 함수에 ROS 의 goal·feedback 을 연결하는 얇은 어댑터 역할만 한다.

## 3. 외부 인터페이스

### 3.1 액션·서비스·토픽

launch 가 노드를 `dsr01` 네임스페이스에 두지만, 아래 이름은 모두 절대 경로라 네임스페이스의 영향을 받지 않는다.

| 이름 | 타입 | 방향 | 제공 노드 | 설명 |
|---|---|---|---|---|
| `/robot/pick_and_place` | `cobot_msgs/action/PickAndPlace` | 서버 | `robot_action_helper` | 픽앤플레이스 1회 또는 군집 push 1회. 동시에 한 goal 만 수락 |
| `/robot/home` | `std_srvs/srv/Trigger` | 서버 | `robot_action_helper` | `home_joints_deg` 로 `movej` |
| `/robot/stop` | `std_srvs/srv/Trigger` | 서버 | `robot_action_helper` | 정지 플래그 설정 + 그리퍼 개방 (§9 의 한계 참조) |
| `/robot/get_current_pose` | `cobot_msgs/srv/GetCurrentPose` | 서버 | `robot_pose_helper` | Doosan `get_current_pose`(task space) 패스스루 |
| `/dsr01/system/get_current_pose` | `dsr_msgs2/srv/GetCurrentPose` | 클라이언트 | `robot_pose_helper` | 위 패스스루의 원본 |
| `/conveyor/place_ready` | `std_msgs/msg/Bool` | 발행 (10 Hz) | `robot_control_node` | 견과류를 놓은 순간에만 True. 컨베이어가 False→True 에지로 구동 |

필드 의미와 단위는 [cobot_msgs README](../cobot_msgs/README.md) 에 정리돼 있다.

### 3.2 파라미터

"코드 기본값" 은 [`declare_parameter`](cobot_robot_control/robot_control_node.py#L62-L95) 의 값, 나머지 두 열은 각 yaml 의 값이다. 굵은 글씨는 서로 다른 항목이다.

| 파라미터 | 코드 기본값 | `robot_control.yaml` (mock) | `robot_control.real.yaml` | 의미 |
|---|---|---|---|---|
| `robot_id` / `robot_model` | `dsr01` / `m0609` | 동일 | 동일 | `DR_init` 바인딩 값 |
| `motion_backend` | `mock` | `mock` | **`real`** | `real` \| `mock` |
| `gripper_backend` | `mock` | `mock` | **`modbus`** | `modbus` \| `mock` \| `tool_dio`(미구현) |
| `gripper_ip` / `gripper_port` | `192.168.1.1` / `502` | 동일 | 동일 | RG2 Modbus TCP 주소 |
| `gripper_force_x10` | **200** (20 N) | **150** (15 N) | **150** (15 N) | 파지력, 0.1 N 단위 |
| `gripper_open_width_x10` | 1100 | 1100 | 1100 | 완전 개방 폭, 0.1 mm 단위 (110 mm) |
| `home_joints_deg` | `[0, 0, 90, 0, 90, 0]` | 동일 | 동일 | 홈 관절각 |
| `approach_offset_z_mm` | 80.0 | 80.0 | 80.0 | 파지·배출 위치 위 접근 높이 |
| `velocity` / `acceleration` | 60 / 60 | 60 / 60 | **120 / 100** | 일반 구간 속도·가속도 |
| `velocity_slow` / `acceleration_slow` | 30 / 30 | 30 / 30 | 30 / 30 | 하강·배출·push 구간 |
| `grip_settle_timeout_sec` | 5.0 | 5.0 | 5.0 | 그리퍼 동작 완료 대기 한도 |
| `grasp_local_offset_xy_mm` | **`[0.0, 0.0]`** | **`[1.0, 0.0]`** | **`[0.5, -3.0]`** | 그리퍼 로컬 프레임 XY 보정 |
| `pose_passthrough_timeout_sec` | **2.0** | (미지정 → 2.0) | **4.0** | Doosan 포즈 응답 대기 한도 |
| `place_y_margin_mm` | 3.0 | 3.0 | 3.0 | place_ready 판정의 TCP y 허용 오차 |
| `place_ready_publish_period_sec` | 0.1 | 0.1 | 0.1 | place_ready 발행 주기 |
| `workspace_enabled` | true | true | true | 서버 측 workspace guard 사용 여부 |
| `workspace_x/y/z min~max_mm` | 200\~700 / -300\~300 / 0\~500 | 동일 | 동일 | guard 범위 |
| `action_name` 등 이름 5종 | §3.1 의 이름 | 동일 | 동일 | 인터페이스 이름 재지정용 |

`velocity` 한 값이 `movej`(관절, deg/s)와 `movel`(직선, mm/s)에 **같은 숫자로** 전달된다([doosan_motion_client.py](cobot_robot_control/doosan_motion_client.py#L99-L115)). 두 단위가 다르므로 값을 바꿀 때는 양쪽 동작을 모두 확인해야 한다.

## 4. 동작 원리

### 4.1 노드·Executor 구조

한 프로세스 안에 노드 3개와 Executor 3개가 있다. 이 구조는 처음부터 설계한 것이 아니라 실기에서 겪은 두 번의 교착을 해결하며 도달한 결과다(§5, [트러블슈팅 보고서](../docs/report/07-troubleshooting.md)).

```mermaid
flowchart TB
    subgraph PROC["robot_control_node 프로세스"]
        direction TB
        subgraph MAIN["메인 노드 robot_control_node<br/>MultiThreadedExecutor (main 스레드)"]
            DSRLIB["DSR_ROBOT2 가 만든<br/>구독자·서비스 클라이언트"]
            PRPUB["place_ready 타이머 발행"]
        end
        subgraph ACT["helper 노드 robot_action_helper<br/>MultiThreadedExecutor 4 스레드"]
            AS["PickAndPlace 액션 서버"]
            HOME["/robot/home · /robot/stop"]
        end
        subgraph POSE["helper 노드 robot_pose_helper<br/>MultiThreadedExecutor 4 스레드"]
            PSRV["/robot/get_current_pose"]
            PCLI["Doosan pose 클라이언트"]
        end
    end
    AS -- "movej / movel / mwait" --> DSRLIB
    HOME -- "movej" --> DSRLIB
    PSRV --> PCLI
```

- `DSR_ROBOT2` 는 `DR_init.__dsr__node` 로 넘겨받은 **메인 노드**에 자신의 구독자와 서비스 클라이언트를 만들고, 모션 함수 안에서 그 노드를 대상으로 `spin_until_future_complete` 를 돌린다.
- 액션·홈·정지 콜백을 메인 노드의 executor 스레드에서 실행하면 "spin 중인 노드를 그 콜백 안에서 다시 spin" 하는 중첩 spin 이 되어 두 번째 호출부터 교착한다. 그래서 이 콜백들은 별도 노드 `robot_action_helper` 와 전용 executor 로 옮겼다([robot_control_node.py](cobot_robot_control/robot_control_node.py#L201-L246)).
- TCP 조회는 다시 별도 노드 `robot_pose_helper` 로 분리했다. 픽앤플레이스가 한 번 끝난 뒤 메인 노드의 executor 가 `/robot/get_current_pose` 콜백을 더 이상 배분하지 않아 인지 노드의 `detect_once` 가 타임아웃하는 증상이 있었기 때문이다([robot_control_node.py](cobot_robot_control/robot_control_node.py#L247-L293)).
- 두 helper 노드는 `use_global_arguments=False` 로 만든다. 그렇지 않으면 launch 의 `__node:=robot_control_node` 리맵이 helper 에도 적용돼 세 노드가 같은 이름이 되고 서비스 라우팅이 깨진다.
- helper executor 의 스레드가 4개인 이유: 액션 쪽은 실행 중인 `execute` + 새 goal 거절 + cancel + 홈/정지 서비스가 동시에 들어올 수 있고, 포즈 쪽은 핸들러가 future 를 폴링하며 스레드를 점유하는 동안 Doosan 응답을 배분할 스레드가 따로 필요하다.

### 4.2 goal 수락과 동시성

```mermaid
sequenceDiagram
    participant C as 클라이언트
    participant G as goal_callback
    participant E as execute_callback
    C->>G: goal 요청
    alt busy_lock 잠김
        G-->>C: REJECT
    else 비어 있음
        G-->>C: ACCEPT
        C->>E: 실행
        E->>E: busy_lock 비차단 획득
        Note over E: 획득 실패 시 failure_code 3 "robot busy" 로 abort
        E->>E: stop_event 초기화 후 시퀀스 실행
        E-->>C: result
        E->>E: place_ready False, busy_lock 해제
    end
```

`ReentrantCallbackGroup` 덕분에 실행 중에도 `goal_callback` 이 돌아 새 goal 을 즉시 거절한다. 두 goal 이 거의 동시에 수락되는 경합에 대비해 `execute` 진입부에서 락을 한 번 더 비차단으로 잡는다([robot_control_node.py](cobot_robot_control/robot_control_node.py#L300-L321)).

### 4.3 일반 픽앤플레이스 시퀀스

[`execute_pick_and_place`](cobot_robot_control/motion_sequence.py#L136-L270) 의 단계다. 괄호 안은 feedback 으로 나가는 stage 이름이다.

| # | stage | 동작 | 속도 | 취소 확인 | 실패 시 코드 |
|---|---|---|---|---|---|
| 0 | — | 그리퍼 편심 보정, 4개 자세 계산, **workspace 검사** | — | — | 5 |
| 0' | — | `place_ready=False` 강제 | — | — | — |
| 1 | `pre_grasp_width` | 그리퍼를 `pre_grasp_width_mm` 로 이동 (`> 0` 일 때만) | — | — | 3 (예외) |
| 2 | `approach` | 파지점 위 80 mm 로 `movel` | 일반 | 진입 전 | 4 / 3 |
| 3 | `grasp` | 파지 높이로 하강 → 그리퍼 닫기 → idle 대기 | 저속 | 진입 전 | 4 / 3 (settle 타임아웃) |
| 4 | `verify_grip` | RG2 grip_detected 비트 확인. 0 이면 그리퍼를 열고 접근 높이로 후퇴 | 일반 | — | **2** |
| 5 | `lift` | 접근 높이로 상승 | 일반 | — | 3 |
| 6 | `transit` | 배출점 위 80 mm 로 이동 | 일반 | 진입 전 | 4 / 3 |
| 7 | `place` | 배출 높이로 하강 → 그리퍼 열기 → idle 대기 → **place_ready 판정** | 저속 | — | 3 |
| 8 | `retreat` | 배출점 위로 후퇴 → `place_ready=False` | 일반 | — | 3 |
| 9 | `home` | `movej` 로 홈 복귀 | 일반 | — | 3 |

<p align="center">
  <img src="../docs/assets/demo-gripper-pick.gif" alt="그리퍼가 견과류를 집어 옮기는 장면을 여러 각도에서 촬영한 모음" width="640"><br>
  <sub>위 시퀀스의 실제 모습 — 접근해 내려가 집고, 들어 올려 옮긴 뒤 놓는다. 여러 각도에서 촬영한 장면 모음이다.</sub>
</p>

자세 계산은 [pose_converter.py](cobot_robot_control/pose_converter.py#L28-L65) 가 담당한다. 파지 쪽은 top-down 자세를 고정하고 yaw 만 반영해 `posx = [x, y, z (+80), 0, 180, degrees(yaw)]` 로 만들고, 배출 쪽은 goal 의 ZYZ 세 각을 그대로 쓴다.

**그리퍼 편심 보정.** Doosan 에 설정된 TCP 가 두 손가락의 정중앙과 일치하지 않아, 한쪽 손가락만 견과류에 닿는 현상이 있었다. 보정량 `(dx, dy)` 는 그리퍼 로컬 프레임 기준이므로 yaw 만큼 회전시켜 더한다([motion_sequence.py](cobot_robot_control/motion_sequence.py#L89-L107)).

```
world_dx = dx·cos(yaw) − dy·sin(yaw)
world_dy = dx·sin(yaw) + dy·cos(yaw)
grasp_corrected = (x + world_dx, y + world_dy, z)
```

### 4.4 workspace guard

모션을 **하나도 내보내기 전에** 다섯 지점을 검사하고, 하나라도 범위 밖이거나 유한한 수가 아니면 `failure_code=5` 로 즉시 반환한다([motion_sequence.py](cobot_robot_control/motion_sequence.py#L160-L171)).

| 검사 지점 | 의미 |
|---|---|
| `grasp_xyz` | goal 로 받은 원래 파지점 |
| `corrected_grasp_xyz` | 편심 보정 후 파지점 |
| `approach_xyz` | 보정 파지점 + z 80 mm |
| `return_xyz` | 배출점 |
| `above_return_xyz` | 배출점 + z 80 mm |

task manager 도 같은 xy 범위로 후보를 거르지만, 액션은 누구나 직접 호출할 수 있으므로(`scripts/pick_one.py` 등) 서버가 독립적으로 한 번 더 막는다. 범위는 `[xmin, xmax] × [ymin, ymax] × [zmin, zmax]` 축 정렬 상자이며 경계값은 포함이다([`WorkspaceBounds.contains`](cobot_robot_control/motion_sequence.py#L40-L60)).

### 4.5 RG2 Modbus 제어와 `wait_until_idle`

[`ModbusRG2Backend`](cobot_robot_control/gripper_controller.py#L66-L147) 는 holding register 4개만 사용한다(unit id 65).

| 레지스터 | 방향 | 의미 | 사용 값 |
|---|---|---|---|
| 0 | 쓰기 | 목표 힘 (0.1 N) | `gripper_force_x10` |
| 1 | 쓰기 | 목표 폭 (0.1 mm) | 열기 = `gripper_open_width_x10`, 닫기 = 0, `move_to` = 폭×10 을 [0, 최대]로 clamp |
| 2 | 쓰기 | 제어 명령 | 16 (`0x10`, grip with offset) |
| 268 | 읽기 | 상태 워드 | bit0 = busy, bit1 = grip_detected |

세 레지스터(0~2)는 한 번의 `write_registers(address=0, values=[힘, 폭, 16])` 로 함께 쓴다.

**2단계 대기.** 명령을 쓴 직후에는 busy 비트가 아직 0 이다. 이때 곧바로 폴링하면 "이미 idle" 로 오판해 약 7 ms 만에 `verify_grip` 으로 넘어가고, **이전 사이클의** grip_detected 값을 읽는 버그가 있었다. [`wait_until_idle`](cobot_robot_control/gripper_controller.py#L161-L202) 은 이를 두 단계로 막는다.

```mermaid
flowchart TD
    A["명령 직후"] --> B{"0.4 s 안에<br/>busy = 1 관측?"}
    B -- "아니오" --> NOOP["no-op 으로 간주, True 반환"]
    B -- "예" --> C{"busy = 0 ?"}
    C -- "아니오" --> T{"timeout 경과?"}
    T -- "아니오" --> C
    T -- "예" --> F["False 반환"]
    C -- "예" --> D["0.05 s 후 재확인"]
    D --> E{"여전히 busy = 0 ?"}
    E -- "예" --> OK["True 반환"]
    E -- "아니오" --> T
```

폴링 간격은 0.05 s, 시작 감지 창은 0.4 s, 전체 한도는 `grip_settle_timeout_sec`(5 s)다. 마지막의 재확인은 순간적인 idle 오독을 걸러내는 디바운스다. 닫기·열기 후 False 가 반환되면 시퀀스는 `failure_code=3` 으로 끝난다. `pre_grasp_width` 와 빈 파지 후 재개방에서는 반환값을 확인하지 않고 진행한다.

### 4.6 `place_ready` 발행 조건

컨베이어 노드는 `/conveyor/place_ready` 의 **False→True 에지** 한 번에 벨트를 한 번 전진시킨다([conveyor_controller](../conveyor_controller/README.md)). 따라서 이 신호는 "견과류가 실제로 놓인 순간" 에 정확히 한 번 올라가야 한다.

| 시점 | 값 | 사유 문자열 |
|---|---|---|
| 시퀀스 시작 | False | `pick_and_place_started` |
| `place` 에서 그리퍼 개방 완료 + `\|TCP y − return y\| ≤ place_y_margin_mm` | **True** | `gripper_open_at_place` |
| 위 조건에서 y 오차가 한도를 넘음 | False | `tcp_y_outside_place_margin` |
| TCP 조회 예외 | False | `tcp_check_failed: ...` |
| `retreat` 이동 완료 후 | False | `retreat` |
| 액션 종료(성공·실패 무관, `finally`) | False | `pick_and_place_finished` |
| `/robot/stop` | False | `stop` |

메인 노드의 타이머가 현재 값을 0.1 s 주기로 계속 발행하고, 값이 바뀌는 순간에는 즉시 한 번 더 발행한다([robot_control_node.py](cobot_robot_control/robot_control_node.py#L425-L438)). 주기 발행을 택했기 때문에 컨베이어 노드가 늦게 뜨거나 메시지를 한 번 놓쳐도 다음 주기에 상태를 따라잡는다. 군집 push 동안에는 이 값을 건드리지 않는다.

### 4.7 군집 분산 push

goal 의 `target_class` 가 sentinel `__cluster_push__` 이면 같은 액션이 [`execute_closed_gripper_push`](cobot_robot_control/motion_sequence.py#L273-L360) 로 분기한다([분기 지점](cobot_robot_control/robot_control_node.py#L343-L363)). `grasp_xyz` 는 진입점, `return_xyz` 는 종점, `grasp_yaw` 는 push 방향으로 재해석된다.

| # | stage | 동작 | 속도 |
|---|---|---|---|
| 0 | — | workspace 검사: 진입점, 진입점 위, 종점, 종점 위 | — |
| 1 | `close_gripper` | 그리퍼를 닫고 idle 대기 | — |
| 2 | `approach` | 진입점 위 80 mm 로 이동 | 일반 |
| 3 | `descend` | 진입점 높이로 하강 | 저속 |
| 4 | `push` | 같은 높이에서 종점까지 직선 이동 | 저속 |
| 5 | `retreat` | 종점 위 80 mm 로 상승 | 일반 |
| 6 | `home` | 홈 복귀 후 그리퍼를 다시 연다 | 일반 |

네 단계(1~4) 진입 전에 각각 취소를 확인한다. 파지가 없으므로 `failure_code` 는 3·4·5 만 발생한다. 홈에서 그리퍼를 다시 여는 것은 다음 goal 이 일반 pick 일 때 `pre_grasp_width` 단계에서 예상 밖의 큰 개방 동작이 나오지 않게 하기 위해서다. 진입점과 종점을 어떻게 정하는지는 [cobot_task_manager](../cobot_task_manager/README.md) 의 군집 정책 절에서 다룬다.

### 4.8 TCP 패스스루

[`_handle_get_current_pose`](cobot_robot_control/robot_control_node.py#L440-L503) 는 Doosan 서비스에 `space_type=1`(task space)로 요청하고 `posx` 6개 값을 `xyz_mm` + `zyz_deg` 로 나눠 돌려준다. 구현상의 선택이 두 가지 있다.

- `wait_for_service` 를 쓰지 않고 `service_is_ready()` 를 한 번만 확인한다. 부하 상태에서 `wait_for_service` 가 멈추는 현상이 관찰됐기 때문이다.
- future 완료를 `add_done_callback` 이 아니라 0.01 s 간격 폴링으로 기다린다. future 가 설정되는 스레드와 콜백을 등록하는 스레드가 다를 때 콜백이 호출되지 않는 경합을 겪었기 때문이다. 인지 노드와 task manager 도 같은 방식을 쓴다.

### 4.9 DSR_ROBOT2 바인딩

`DSR_ROBOT2` 는 import 시점에 `DR_init.__dsr__id / __dsr__model / __dsr__node` 를 읽는다. 이 대입을 클래스 본문 안에서 하면 Python 의 이름 맹글링 때문에 `DR_init._DoosanMotionClient__dsr__id` 로 바뀌어 값이 전달되지 않는다. 그래서 바인딩은 모듈 수준 함수 [`_bind_dsr_init`](cobot_robot_control/doosan_motion_client.py#L30-L49) 에 두고, 생성자가 이 함수를 먼저 부른 뒤 `DSR_ROBOT2` 를 import 한다.

## 5. 설계 결정과 근거

| 결정 | 대안 | 근거 | 대가 |
|---|---|---|---|
| 시퀀스를 ROS 비의존 순수 함수로 분리 | 노드 메서드에 직접 구현 | mock 으로 단위 테스트 가능, 일반 pick 과 군집 push 가 같은 골격 공유 | 콜백 인자(`feedback_cb`, `place_ready_cb`, `is_cancelled`)가 늘어난다 |
| 백엔드를 파라미터로 선택(real/mock, modbus/mock) | 실기 전용 코드 | 로봇 없이 task manager·인지와 통합 검증. 기본값을 mock 으로 두어 실수로 실기가 움직이는 일을 방지 | mock 은 그리퍼 지연·모션 시간을 재현하지 않는다 |
| 액션·홈·정지를 `robot_action_helper` 로 분리 | 메인 노드에 모두 등록 | DSR_ROBOT2 의 중첩 spin 교착 회피 | 한 프로세스에 노드 3개·스레드 다수. `ros2 node list` 에 helper 가 보인다 |
| TCP 조회를 `robot_pose_helper` 로 분리 | 액션 helper 에 함께 등록 | 픽앤플레이스 중 서비스 클라이언트 트래픽이 포즈 콜백을 굶기는 현상 차단 | 동일 |
| 동시 goal 을 거절(큐잉하지 않음) | 큐에 쌓아 순차 실행 | 로봇은 하나이고, 오래된 좌표로 나중에 움직이는 것이 더 위험 | 클라이언트가 거절을 처리해야 한다 |
| workspace 를 서버에서 다시 검사 | task manager 의 필터만 신뢰 | 액션은 누구나 호출 가능. 좌표 오류의 마지막 방어선 | 범위가 두 패키지에 중복 정의된다(§9) |
| 그리퍼 폭을 접근 전에 미리 조절 | 항상 완전 개방 후 닫기 | 닫히는 거리가 짧아져 이웃 견과류를 쓸지 않고, 사이클 시간도 준다 | 짧은 축 추정이 틀리면 진입 시 견과류를 건드릴 수 있다 |
| 닫은 뒤 grip_detected 로 빈 파지 판정 | 판정 없이 진행 | 빈손으로 배출 위치까지 가는 시간을 없애고 재시도 가능한 실패(코드 2)로 분류 | RG2 판정에 의존. 아주 작은 대상에서 오판 가능성 |
| place_ready 를 주기 발행 + 에지 의미 | 1회성 이벤트 메시지 | 구독자 기동 순서·메시지 유실에 강하다 | 에지 검출 책임이 구독자에게 있다 |
| 군집 push 를 같은 액션의 sentinel 로 처리 | 전용 액션 추가 | `cobot_msgs` 변경과 전체 재빌드를 피함 | 필드 의미가 값에 따라 달라지는 암묵 계약 |

## 6. 설정값과 튜닝 이력

`git log -- cobot_robot_control/config/` 에서 확인되는 값 변경이다.

| 날짜 | 커밋 | 변경 | 배경 |
|---|---|---|---|
| 2026-05-06 | `a828956` | 패키지와 초기 설정 추가 | 너트 픽앤플레이스 데모 |
| 2026-05-07 | `b6cecd8` | 홈/정지 서비스를 액션 helper 노드로 이동, `grasp_local_offset_xy_mm` `[1.5, 0.0]` → `[1.0, 0.0]` | 두 번째 `/robot/home` 호출에서 발생하던 중첩 spin 교착 수정 |
| 2026-05-07 | `58a2344` | `place_ready_topic`, `place_y_margin_mm` 등 추가 | 컨베이어를 place-ready 상태로 구동 |
| 2026-05-07 | `34ae1ab` | `workspace_*` 추가 | 서버 측 workspace guard |
| 2026-05-07 | `a4d91f9` | 기본 yaml 을 mock 으로, 실기 값은 `robot_control.real.yaml` 로 분리 | 하드웨어 없는 기동을 기본으로 |
| 2026-05-09 | `d0bcc8c` | real: `pose_passthrough_timeout_sec: 4.0` 추가, 포즈 executor 스레드 2 → 4 | Doosan 포즈 응답이 간헐적으로 약 2 s 걸려 인지 측 타임아웃과 경합 |
| 2026-05-09 | `2994f41` | real: `grasp_local_offset_xy_mm` `[1.0, 0.0]` → `[0.5, -3.0]` | 실기 파지 편심 보정 |
| 2026-05-12 | `297106b` | real: `velocity/acceleration` 60/60 → 120/100 | 사이클 시간 단축 |

mock yaml 의 `grasp_local_offset_xy_mm` 은 `[1.0, 0.0]` 그대로다. mock 에서는 좌표가 실제 파지에 영향을 주지 않으므로 문제는 없으나, 두 파일의 값이 다르다는 점은 알아 둘 필요가 있다.

## 7. 실행·단독 검증 방법

### 7.1 mock 모드 (하드웨어 불필요)

```bash
# 터미널 1 — mock 백엔드로 노드 기동
ros2 launch cobot_robot_control robot_control.launch.py

# 터미널 2 — 인터페이스 확인
ros2 action list | grep pick_and_place
ros2 service call /robot/home std_srvs/srv/Trigger "{}"
ros2 topic echo /conveyor/place_ready

# 터미널 3 — goal 직접 전송 (workspace 안 좌표)
ros2 action send_goal --feedback /robot/pick_and_place cobot_msgs/action/PickAndPlace \
  "{target_class: almond, grasp_xyz: {x: 400.0, y: 0.0, z: 60.0}, grasp_yaw: 0.0, \
    pre_grasp_width_mm: 25.0, return_xyz: {x: 367.0, y: -125.0, z: 90.0}, \
    return_zyz_deg: [168.0, 179.0, 168.0]}"
```

기대 결과: feedback 으로 9개 stage 가 순서대로 나오고 `success: true, failure_code: 0`. `place` 단계에서 `/conveyor/place_ready` 가 잠깐 `true` 가 된다(mock 모션은 마지막 `movel` 목표를 현재 포즈로 돌려주므로 y 조건이 성립한다). workspace guard 는 `grasp_xyz.x` 를 `750.0` 으로 바꿔 보내면 `failure_code: 5` 로 확인할 수 있다.

mock 모드의 제약 두 가지:

- `/robot/get_current_pose` 는 Doosan 서비스가 없으므로 항상 `success=false` 다(2026-11-30 실측 응답: `/dsr01/system/get_current_pose not ready`). mock 통합 실행에서는 실제 인지 노드 대신 `mock_perception_node` 를 써야 한다.
- `dsr_msgs2` 는 mock 모드에서도 import 된다([robot_control_node.py](cobot_robot_control/robot_control_node.py#L258)). 즉 Doosan 메시지 패키지는 빌드돼 있어야 한다.

### 7.2 실기 모드

실기에서는 상위 launch 를 통해 Doosan 드라이버와 함께 올린다. 인자와 순서는 [cobot_bringup](../cobot_bringup/README.md) 와 [실행 매뉴얼](../docs/03_run_manual.md) 을 따른다.

```bash
ros2 launch cobot_bringup full_system.launch.py \
  enable_dsr_bringup:=true dsr_mode:=real \
  config_robot_control:=$(ros2 pkg prefix cobot_robot_control)/share/cobot_robot_control/config/robot_control.real.yaml
```

실기 전 점검: RG2 가 `192.168.1.1:502` 로 응답하는지, 홈 자세에서 주변 간섭이 없는지, 로그에 `Initializing Modbus RG2 ... (force=15.0N)` 과 `robot_control_node ready` 가 찍히는지 확인한다. RG2 백엔드는 `pymodbus.client.sync` 와 `unit=` 인자를 사용하므로 pymodbus 2.x API 를 전제한다(`package.xml` 에는 의존성으로 선언돼 있지 않다).

## 8. 테스트

[test/test_motion_sequence_workspace.py](test/test_motion_sequence_workspace.py) 가 mock 모션·그리퍼로 시퀀스 함수를 직접 호출해 workspace guard 를 검증한다.

| 테스트 | 검증 내용 |
|---|---|
| `test_execute_rejects_grasp_outside_workspace_before_motion` | 파지점 x=750 → `(False, 5, "grasp_xyz outside workspace…")`, 모션 기록이 비어 있음 |
| `test_execute_rejects_computed_waypoint_outside_workspace_before_motion` | 배출 z=460 이면 +80 mm 접근점이 540 으로 상한 초과 → `above_return_xyz` 위반, 모션 없음 |
| `test_execute_allows_workspace_when_disabled` | `workspace_enabled=False` 면 같은 좌표로도 `(True, 0, "ok")` 까지 완주 |

```bash
cd cobot_robot_control && python3 -m pytest test -q
```

2026-11-30 실측 결과: **3 passed**. 세 번째 테스트는 guard 뿐 아니라 mock 백엔드로 시퀀스가 `approach` 부터 `home` 까지 예외 없이 끝나는지도 함께 확인한다(`pre_grasp_width_mm` 를 주지 않으므로 사전 개방 단계는 건너뛴다).

테스트가 다루지 않는 영역: 편심 보정 수식, 빈 파지(코드 2) 분기, 취소(코드 4) 분기, 군집 push 시퀀스, `wait_until_idle` 의 2단계 로직, place_ready 판정, 노드 수준의 goal 거절·helper executor 동작. 이들은 실기 통합 시험으로만 확인됐다([테스트 보고서](../docs/report/06-testing.md)).

## 9. 알려진 한계와 개선 방향

| # | 한계 | 근거 | 개선 방향 |
|---|---|---|---|
| 1 | **`/robot/stop` 이 진행 중인 모션을 멈추지 않는다.** 정지 플래그를 세우고 그리퍼를 열 뿐이며, 플래그는 stage 경계에서만 확인된다. Doosan 의 정지 명령은 호출하지 않는다 | [robot_control_node.py#L412-L423](cobot_robot_control/robot_control_node.py#L412-L423) | `DSR_ROBOT2` 의 정지 API 호출 추가, 비상 정지는 티치 펜던트·하드웨어 E-stop 을 1차 수단으로 명시 |
| 2 | `/robot/stop` 이 즉시 그리퍼를 열어, 이송 중이면 견과류를 떨어뜨린다 | 동일 | 정지 시 그리퍼 상태 유지 옵션 |
| 3 | 취소 확인 지점이 `approach`·`grasp`·`transit` 진입 전 세 곳뿐이다. `lift`·`place`·`retreat`·`home` 은 취소돼도 끝까지 수행된다 | [motion_sequence.py#L201-L236](cobot_robot_control/motion_sequence.py#L201-L236) | 모든 stage 진입 전 확인, 모션을 비동기 호출로 바꿔 중간 중단 지원 |
| 4 | `failure_code=1`(approach_fail)은 반환되지 않는다. approach 실패는 3 으로 보고된다 | [motion_sequence.py#L267-L270](cobot_robot_control/motion_sequence.py#L267-L270) | 코드 제거 또는 stage 별 코드 세분화 |
| 5 | `/robot/home` 은 `_busy_lock` 을 보지 않는다. 픽앤플레이스 도중 호출되면 두 모션 명령이 겹칠 수 있다 | [robot_control_node.py#L399-L410](cobot_robot_control/robot_control_node.py#L399-L410) | 홈도 락을 확인하고 busy 면 거절 |
| 6 | TCP y 판정이 실패하거나 조회가 예외를 내면 place_ready 가 올라가지 않아 **컨베이어가 움직이지 않는데도 액션은 성공**으로 끝난다 | [motion_sequence.py#L248-L253](cobot_robot_control/motion_sequence.py#L248-L253) | result 에 `place_confirmed` 추가 또는 경고 수준 실패 코드 |
| 7 | 주석은 "retreat 시작과 동시에" place_ready 를 내린다고 하나, 실제로는 retreat 이동이 **끝난 뒤** 내린다. 동작에는 문제가 없고 True 구간이 그만큼 길다 | [motion_sequence.py#L255-L260](cobot_robot_control/motion_sequence.py#L255-L260) | 주석 정정 |
| 8 | workspace 범위가 이 패키지(z 0\~500)와 task manager(z 40\~80)에 따로 정의돼 있다 | 두 yaml | 공용 설정([cobot_config](../cobot_config/README.md))으로 단일화 |
| 9 | `dsr_msgs2` 를 mock 모드에서도 무조건 import 하고, mock 에서는 `/robot/get_current_pose` 가 항상 실패한다 | [robot_control_node.py#L258](cobot_robot_control/robot_control_node.py#L258) | mock 일 때 `MockMotionClient` 포즈를 돌려주는 분기 |
| 10 | `velocity` 하나가 `movej`(deg/s)와 `movel`(mm/s)에 함께 쓰이고, import 한 `set_velx`/`set_accx` 는 사용하지 않는다 | [doosan_motion_client.py#L99-L115](cobot_robot_control/doosan_motion_client.py#L99-L115) | 관절·직선 속도 파라미터 분리 |
| 11 | `tool_dio` 그리퍼 백엔드는 `NotImplementedError` 다. 노드는 `modbus` 가 아닌 모든 값을 mock 으로 처리하므로 `tool_dio` 로 설정하면 경고와 함께 **mock 그리퍼**가 된다 | [robot_control_node.py#L125-L143](cobot_robot_control/robot_control_node.py#L125-L143) | 알 수 없는 백엔드는 기동 실패로 처리 |
| 12 | RG2 통신 오류는 일반 예외로 잡혀 코드 3 이 된다. 재연결 로직이 없다 | [gripper_controller.py#L127-L133](cobot_robot_control/gripper_controller.py#L127-L133) | Modbus 재연결·전용 실패 코드 |
| 13 | 액션 정의 주석은 코드 4 를 "`/safety/stop` 에 의한 선점" 이라 하지만 그런 인터페이스는 없다 | [cobot_msgs README](../cobot_msgs/README.md) | 주석 정정 |

## 10. 관련 문서

- [cobot_msgs](../cobot_msgs/README.md) — 액션·서비스 필드 정의
- [cobot_task_manager](../cobot_task_manager/README.md) — goal 을 만드는 쪽: 대상 선택, 클래스별 오프셋, 군집 정책, 실패 코드별 대응
- [cobot_perception](../cobot_perception/README.md) — `/robot/get_current_pose` 의 소비자
- [conveyor_controller](../conveyor_controller/README.md) — `/conveyor/place_ready` 의 소비자
- [cobot_bringup](../cobot_bringup/README.md) — Doosan 드라이버와 함께 올리는 launch
- [아키텍처 보고서](../docs/report/02-architecture.md) · [워크플로 보고서](../docs/report/03-workflow.md) · [트러블슈팅 보고서](../docs/report/07-troubleshooting.md) · [회고](../docs/report/08-retrospective.md)
- 팀 문서: [ROS 2 노드 아키텍처](../docs/02_ros_node_architecture.md) · [군집 처리 구현 보고서](../docs/08_cluster_handling_implementation.md)
