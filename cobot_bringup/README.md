# cobot_bringup — 시스템 기동(launch) 구성

[← 메인 README](../README.md) · [프로덕트 보고서](../docs/report/README.md)

> 노드 코드는 한 줄도 없는 **조립 전용 패키지**다. 어떤 노드를 어떤 설정으로 함께 띄울지,
> mock 과 실기를 어떤 인자로 가를지를 launch 파일 5개로 정의한다. 소스(`35bb7a3`)를 읽고 작성했다.

---

## 1. 한눈에 보기

| launch 파일 | 띄우는 것 | 용도 |
|---|---|---|
| `bringup_supabase.launch.py` | `.env` → 환경 변수 주입 + `full_system` | **현재 운영 진입점** (Supabase 주문·상태 미러) |
| `full_system.launch.py` | `perception` + `robot` + `host_system` | 백엔드 중립 통합 기동 (mock 기본) |
| `perception.launch.py` | RealSense(`rs_launch.py`) + `perception_transform_node` | 인지 서브시스템 |
| `robot.launch.py` | `dsr_bringup2_rviz.launch.py` + `robot_control_node` | 로봇 서브시스템 |
| `host_system.launch.py` | `task_manager_node` + 상태 브리지 2종(조건부) | 오케스트레이션 서브시스템 |

빌드 타입은 `ament_cmake` 이고, `launch/` 와 `config/` 를 share 로 설치만 한다([CMakeLists.txt](CMakeLists.txt)).

---

## 2. 디렉토리 구성

```
cobot_bringup/
├── launch/
│   ├── bringup_supabase.launch.py
│   ├── full_system.launch.py
│   ├── perception.launch.py
│   ├── robot.launch.py
│   └── host_system.launch.py
├── config/
│   └── params.yaml          # 어디서도 로드하지 않음 (§7)
├── CMakeLists.txt
└── package.xml
```

---

## 3. 포함 관계

```mermaid
flowchart TD
    BS["bringup_supabase.launch.py"] -- "SUPABASE_URL / SUPABASE_KEY<br/>SetEnvironmentVariable" --> FS["full_system.launch.py"]
    FS --> P["perception.launch.py"]
    FS --> R["robot.launch.py"]
    FS --> H["host_system.launch.py"]

    P -. "enable_realsense" .-> RS["realsense2_camera<br/>rs_launch.py"]
    P --> PT["perception_transform_node"]

    R -. "enable_dsr_bringup" .-> DSR["dsr_bringup2<br/>dsr_bringup2_rviz.launch.py"]
    R --> RC["robot_control_node<br/>namespace = dsr_namespace"]

    H --> TM["task_manager_node"]
    H -. "enable_supabase_status_bridge" .-> SB["supabase_status_bridge"]
    H -. "enable_firebase_status_bridge" .-> FB["firebase_status_bridge"]
```

실선은 항상 기동, 점선은 인자가 `true` 일 때만 기동이다.

**이 패키지가 띄우지 않는 것** — 전체 데모에는 아래 세 가지가 더 필요하며 각각 별도 터미널에서 기동한다.

| 구성 요소 | 기동 명령 | 문서 |
|---|---|---|
| 컨베이어 | `ros2 launch conveyor_controller conveyor_controller.launch.py` | [conveyor_controller](../conveyor_controller/README.md) |
| rosbridge | `ros2 launch rosbridge_server rosbridge_websocket_launch.xml` | [web_stt_supabase_v2](../web_stt_supabase_v2/README.md) |
| 웹 UI | `web_stt_supabase_v2/` 에서 `npm run dev` | 위와 같음 |

`object_detection_node` 도 더 이상 launch 에 포함되지 않는다. 2026-05-09 트리거 방식 재설계로
`perception_transform_node` 가 요청 시점에 YOLO 추론까지 직접 수행하기 때문이다
([perception.launch.py#L81-L85](launch/perception.launch.py#L81-L85), [cobot_perception](../cobot_perception/README.md)).

---

## 4. launch 인자

### 4.1 `full_system.launch.py` ([#L47-L124](launch/full_system.launch.py#L47-L124))

| 인자 | 기본값 | 전달 대상 | 효과 |
|---|---|---|---|
| `enable_realsense` | `true` | perception | RealSense 드라이버 포함 여부. 색상 1280×720@30, 깊이 848×480@30, `align_depth`·`enable_rgbd`·`pointcloud`·`initial_reset` 켬 |
| `config_perception` | `cobot_perception/config/perception.yaml` | perception | `perception_transform_node` 파라미터 파일 |
| `config_object_detection` | `cobot_object_detection/config/object_detection.yaml` | perception | **선언만 되고 쓰이지 않음** (호환용 잔존) |
| `enable_dsr_bringup` | `false` | robot | Doosan 드라이버(`dsr_bringup2_rviz`, `gui:=false`) 포함 여부 |
| `dsr_mode` | `virtual` | robot | 드라이버 모드 `virtual` / `real`. `enable_dsr_bringup:=true` 일 때만 의미 있음 |
| `dsr_host` / `dsr_port` | `192.168.1.100` / `12345` | robot | 제어기 주소 |
| `dsr_model` | `m0609` | robot | 로봇 모델 |
| `dsr_namespace` | `dsr01` | robot | 드라이버 이름이자 `robot_control_node` 의 네임스페이스 |
| `config_robot_control` | `cobot_robot_control/config/robot_control.yaml` (mock) | robot | **mock ↔ 실기를 가르는 실제 스위치** (§5) |
| `config_task_manager` | `cobot_task_manager/config/task_manager.yaml` | host | `task_manager_node` 파라미터 파일 |
| `task_autostart` | `true` | host | `false` 면 워커가 idle 로 대기하다 `/task/start` 로 시작 |
| `order_source` | `mock` | host | `mock` / `db` / `file` / `firestore` / `supabase` |
| `file_order_path` | `""` | host | `order_source:=file` 일 때 `latest_order.json` 절대 경로 |
| `enable_supabase_status_bridge` | `true` | host | Supabase 상태 미러 노드 기동 |
| `enable_firebase_status_bridge` | `false` | host | 레거시 Firestore 상태 미러 노드 기동 |

`host_system.launch.py` 는 `task_autostart`·`order_source`·`file_order_path` 를 YAML 위에 덮어쓰는 방식으로 전달한다
([host_system.launch.py#L70-L83](launch/host_system.launch.py#L70-L83)). 따라서 `task_manager.yaml` 의 `autostart`, `order_source` 값은
이 launch 를 거치면 인자 기본값(`true`, `mock`)에 항상 가려진다.

### 4.2 `bringup_supabase.launch.py` 가 바꾸는 것

| 인자 | 기본값 | 비고 |
|---|---|---|
| `db_env_path` | `~/cobot_ws/src/cobot2/cobot_db/.env` (`Path.home()` 기준) | `SUPABASE_URL`, `SUPABASE_KEY` 를 읽을 파일 |
| `order_source` | **`supabase`** | `full_system` 기본(`mock`)을 덮어씀 |
| `enable_supabase_status_bridge` | `true` | |
| `enable_firebase_status_bridge` | `false` | |

이 래퍼가 명시적으로 넘기는 인자는 위 세 개뿐이지만([#L99-L112](launch/bringup_supabase.launch.py#L99-L112)),
명령줄에서 준 다른 인자(`dsr_mode:=real`, `config_robot_control:=...` 등)도 같은 launch 컨텍스트를 공유하므로
`full_system` 까지 그대로 적용된다. 팀이 쓰는 `bringup_supabase` alias 가 이 방식이다([Supabase 문서 §8.3](../docs/09_supabase_migration.md)).

---

## 5. `.env` 주입 방식

`bringup_supabase` 의 핵심은 **노드 파라미터를 건드리지 않고 프로세스 환경으로 자격 증명을 내려보내는 것**이다.

```mermaid
sequenceDiagram
    participant U as 운영자 셸
    participant L as bringup_supabase
    participant N as task_manager / status_bridge
    participant D as CobotDbManager
    U->>L: ros2 launch 실행 (db_env_path 인자 선택)
    L->>L: sys.argv 에서 db_env_path 추출
    L->>L: _parse_dotenv 로 .env 파싱
    L->>N: SetEnvironmentVariable 후 노드 기동
    N->>D: CobotDbManager 생성
    D->>D: os.getenv 로 URL 과 KEY 확보
```

구현상 알아 둘 점([#L42-L93](launch/bringup_supabase.launch.py#L42-L93)):

1. **`sys.argv` 를 직접 읽는다.** `.env` 는 launch description 을 *만드는* 시점에 읽어야 하는데,
   `LaunchConfiguration` 은 그보다 늦게 풀리기 때문이다. 그래서 `db_env_path:=` 는 **명령줄에 직접 줄 때만** 인식된다
   (다른 launch 가 이 파일을 include 하며 넘기는 값은 보이지 않는다).
2. **절대 경로만 안전하다.** `~` 확장을 하지 않는다(`os.path.isfile` 그대로 검사).
3. **파서가 단순하다.** 빈 줄·`#` 주석·`=` 없는 줄을 건너뛰고 첫 `=` 로만 나눈다. 따옴표 제거나 변수 확장은 없다.
4. **파일이 없어도 launch 는 진행된다.** 이때 두 변수는 **빈 문자열로 설정**된다. 셸에 남아 있던 오래된 값이
   새어 들어가는 것을 막으려는 의도다. 부작용으로, 셸에서 `export SUPABASE_URL=...` 만 해 두고 이 launch 를 쓰면
   값이 빈 문자열로 덮여 Supabase 기능이 꺼진다. **자격 증명은 반드시 `.env` 파일로 준다.**
5. 값이 비면 `CobotDbManager` 가 첫 쓰기에서 예외를 내고, 호출 측(브리지·task manager)이 경고만 남긴 뒤 계속 돈다.
   즉 Supabase 가 없어도 로봇 파이프라인은 멈추지 않는다.

`.env` 에 들어갈 변수 이름은 `SUPABASE_URL`, `SUPABASE_KEY` 두 개다. 값은 문서·커밋에 남기지 않는다
([cobot_db README](../cobot_db/README.md) 의 설정 절차 참고).

---

## 6. mock ↔ 실기 전환

전환 스위치는 네 개이고 서로 독립이다. **`dsr_mode:=real` 만으로는 실기가 되지 않는다는 점**이 가장 흔한 함정이다.

| 스위치 | mock 쪽 | 실기 쪽 | 결정하는 것 |
|---|---|---|---|
| `config_robot_control` | `robot_control.yaml` (`motion_backend: mock`, `gripper_backend: mock`) | `robot_control.real.yaml` (`real`, `modbus`) | 로봇·그리퍼가 실제로 움직이는가 |
| `enable_dsr_bringup` (+ `dsr_mode`, `dsr_host`) | `false` | `true` 또는 별도 터미널에서 드라이버 기동 | Doosan 드라이버를 이 launch 가 띄우는가 |
| `enable_realsense` | `false` | `true` 또는 별도 터미널에서 카메라 기동 | 카메라 드라이버를 이 launch 가 띄우는가 |
| `order_source` | `mock` (YAML 의 `mock_order_*` 수량) | `supabase` / `file` | 주문을 어디서 읽는가 |

대표 조합:

```bash
# (A) 하드웨어 없이 기동만 확인 — 카메라 프레임이 없으므로 detect 는 실패한다
ros2 launch cobot_bringup full_system.launch.py \
    task_autostart:=false enable_realsense:=false enable_dsr_bringup:=false \
    enable_supabase_status_bridge:=false

# (B) 실기 + Supabase, 드라이버와 카메라는 다른 터미널에서 이미 실행 중 (팀 운영 방식)
ros2 launch cobot_bringup bringup_supabase.launch.py \
    task_autostart:=false enable_realsense:=false enable_dsr_bringup:=false \
    config_robot_control:=$(ros2 pkg prefix cobot_robot_control)/share/cobot_robot_control/config/robot_control.real.yaml

# (C) 실기 일괄 기동 — 드라이버와 카메라까지 이 launch 가 띄움
ros2 launch cobot_bringup bringup_supabase.launch.py \
    enable_dsr_bringup:=true dsr_mode:=real dsr_host:=<제어기 IP> \
    config_robot_control:=$(ros2 pkg prefix cobot_robot_control)/share/cobot_robot_control/config/robot_control.real.yaml
```

(A)에서 인지까지 mock 으로 돌리려면 `full_system` 대신 서브시스템을 따로 띄우고
`ros2 run cobot_perception mock_perception_node` 를 쓴다. `perception.launch.py` 는 `enable_realsense:=false` 여도
실제 `perception_transform_node` 를 항상 띄우므로, mock 인지 노드와 함께 쓰면 `/perception/detect_once` 서버가 둘이 된다.
절차는 [실행 매뉴얼 §5](../docs/03_run_manual.md)에 있다.

> 실기 조합은 로봇이 실제로 움직인다. 비상 정지를 손에 든 상태에서만 실행한다.

---

## 7. 설계 결정과 근거

| 결정 | 대안 | 근거 | 대가 |
|---|---|---|---|
| 서브시스템별 launch 3개 + 합성 launch | 단일 거대 launch | 인지·로봇·호스트를 따로 재시작하며 디버깅할 수 있다 | 인자를 두 번 선언(부모·자식)해야 해 기본값 이중 관리 |
| 기본값을 mock 으로 (2026-05-07 "Make robot launch default to mock backends") | 기본값 실기 | 인자를 빠뜨렸을 때 로봇이 움직이는 쪽보다 안 움직이는 쪽이 안전하다 | 실기 명령이 길어진다 → alias 로 보완 |
| 백엔드 프리셋을 래퍼 launch 로 분리 (`bringup_supabase`) | `full_system` 기본값 변경 | Firebase 경로로 즉시 롤백할 수 있게 `full_system` 은 중립으로 둔다 | 진입점이 두 개 |
| 자격 증명을 환경 변수로 주입 | 노드별 파라미터(`db_env_path`)로 전달 | 띄워지는 모든 노드가 그대로 상속하므로 파라미터 배선이나 노드별 YAML 이 필요 없다(launch docstring 에 명시된 이유) | `sys.argv` 파싱이라는 우회가 필요(§5-1) |
| 드라이버·카메라를 조건부 include | 항상 include | 드라이버는 재기동 비용이 커서 별도 터미널에 띄워 두고 애플리케이션만 재시작하는 운영이 편하다 | 조합 수가 늘어 함정(§6)이 생긴다 |

---

## 8. 검증 방법

```bash
ros2 launch cobot_bringup full_system.launch.py --show-args      # 인자와 기본값 확인
ros2 launch cobot_bringup bringup_supabase.launch.py --print     # 실제 포함되는 액션 확인
ros2 node list     # 기대: /perception_transform_node /dsr01/robot_control_node /task_manager_node /supabase_status_bridge
ros2 param get /task_manager_node order_source                   # launch 인자가 YAML 을 덮었는지 확인
```

이 패키지에는 자동 테스트가 없다. launch 파일의 유효성 점검 절차는
[검증 체크리스트 §2.2](../docs/04_validation_checklist.md)에 수동 항목으로 있다.

---

## 9. 알려진 한계와 개선 방향

| # | 한계 | 근거 | 개선 방향 |
|---|---|---|---|
| 1 | `config/params.yaml` 은 어떤 launch·노드도 읽지 않는다. `ros_domain_id: 66`, `rmw_implementation` 은 ROS 파라미터가 아니라 환경 변수로 정해지는 값이다 | 리포지토리 전체 검색 결과 참조 0건, 최초 커밋(2026-04-30) 이후 변경 없음 | 삭제하거나 셋업 스크립트(`export ROS_DOMAIN_ID=66`)로 대체 |
| 2 | `full_system` 의 `pass_args` 리스트가 정의만 되고 쓰이지 않는다 | [full_system.launch.py#L25-L45](launch/full_system.launch.py#L25-L45) | 삭제하거나 실제 전달 루프에 사용 |
| 3 | `config_object_detection` 인자가 선언·전달되지만 소비되지 않는다 | [perception.launch.py#L81-L85](launch/perception.launch.py#L81-L85) | 인자 제거 |
| 4 | `package.xml` 에 `cobot_voice`(브리지 실행 파일 제공)가 없고, 더 이상 띄우지 않는 `cobot_object_detection` 은 있다 | [package.xml](package.xml) | 의존성 정정 |
| 5 | 컨베이어·rosbridge 가 통합 launch 밖에 있어 전체 데모에 터미널이 최소 4개 필요하다 | §3 | `enable_conveyor`, `enable_rosbridge` 조건부 include 추가 |
| 6 | `db_env_path` 가 명령줄에서만 인식되고 `~` 를 확장하지 않는다 | §5 | `OpaqueFunction` 으로 옮겨 `LaunchConfiguration` 을 정식으로 해석 |
| 7 | docstring 일부가 낡았다: `host_system` 은 `order_source` 를 `mock\|db\|file` 로만 적고 `cobot_safety` 추가 예정이라 적는다(해당 패키지는 2026-05-13 삭제). `perception` 은 `/detection/objects` 를 발행 토픽으로 적는다(현재 미발행) | [host_system.launch.py#L1-L16](launch/host_system.launch.py#L1-L16), [perception.launch.py#L1-L16](launch/perception.launch.py#L1-L16) | docstring 갱신 |

---

## 10. 관련 문서

- [아키텍처 보고서](../docs/report/02-architecture.md) · [E2E 워크플로](../docs/report/03-workflow.md) · [데이터 백엔드](../docs/report/05-data-backend.md)
- [트러블슈팅](../docs/report/07-troubleshooting.md) · [회고](../docs/report/08-retrospective.md)
- 기동 대상 패키지: [cobot_perception](../cobot_perception/README.md) · [cobot_robot_control](../cobot_robot_control/README.md) · [cobot_task_manager](../cobot_task_manager/README.md) · [cobot_voice](../cobot_voice/README.md)
- 팀 문서: [실행 매뉴얼](../docs/03_run_manual.md) · [ROS 노드 아키텍처 §7](../docs/02_ros_node_architecture.md) · [Supabase 백엔드](../docs/09_supabase_migration.md)
