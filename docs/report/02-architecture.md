# 02. 아키텍처 설계서

[← 메인 README](../../README.md) · [문서 지도](README.md) · 이전: [01. 요구사항](01-requirements.md) · 다음: [03. 동작 흐름](03-workflow.md)

## 1. 설계 원칙

| 원칙 | 구체적으로 |
|---|---|
| 경계는 ROS 인터페이스로 | 인식은 서비스 하나, 로봇 동작은 액션 하나로만 노출한다. 내부 구현(mock ↔ real)은 경계 뒤에서 바꾼다 |
| 판단은 한곳에 | "무엇을 언제 집을지"는 작업 관리자만 결정한다. 인식과 제어는 요청받은 일만 한다 |
| 주문과 화면은 같은 데이터 | 웹과 로봇은 Supabase 의 한 행(`robot_session`)을 함께 읽고 쓴다. 별도의 주문 메시지를 만들지 않는다 |
| 결과는 관측으로 확인 | 동작 결과를 믿지 않고, 작업 전후에 다시 세어 차이를 본다 |
| 클라우드는 부가 기능 | 클라우드가 멈춰도 로봇 동작은 계속된다. 기록 실패는 경고로만 남긴다 |

## 2. 시스템 컨텍스트

```mermaid
flowchart TB
    user(["사용자"])
    op(["운영자"])

    subgraph sys["cobot2 시스템"]
        web["웹 UI<br/>음성 대화와 상태 표시"]
        ros["로봇 측 ROS 2 노드"]
    end

    openai["OpenAI<br/>Whisper, gpt-4o"]
    eleven["ElevenLabs TTS<br/>선택"]
    supa[("Supabase<br/>Postgres, Realtime")]
    robot["Doosan M0609<br/>RG2 그리퍼"]
    cam["RealSense<br/>RGB-D"]
    conv["Arduino 컨베이어"]

    user -->|"음성"| web
    web -->|"음성, 화면"| user
    op -->|"launch"| ros
    web --> openai
    web --> eleven
    web <-->|"주문, 상태"| supa
    ros <-->|"주문, 상태, 재고"| supa
    web -->|"rosbridge<br/>작업 시작"| ros
    ros <--> robot
    cam --> ros
    ros --> conv
```

## 3. 계층 구조

<p align="center">
  <img src="../assets/architecture-overview.svg" alt="웹·AI, Supabase, ROS 2, 로봇 하드웨어 네 영역과 그 사이의 데이터 흐름을 그린 구성도" width="860"><br>
  <sub>한 장 요약(팀원 작성 도식) — 웹·AI, Supabase, ROS 2, 로봇 하드웨어 네 영역. 갈색 선은 검증 뒤 부족분을 다시 집는 경로다.</sub>
</p>

위 도식을 계층과 호출 방향까지 풀어 그리면 다음과 같다.

```mermaid
flowchart TB
    subgraph L1["표현 계층 — 브라우저"]
        ui["React 화면<br/>StatusPanel, Three.js 지형"]
        orch["음성 오케스트레이터<br/>orchestrator.ts"]
    end

    subgraph L2["데이터 계층 — Supabase"]
        sess[("robot_session")]
        inv[("inventory<br/>inventory_logs")]
        exc[("exception_logs")]
    end

    subgraph L3["조정 계층 — ROS 2"]
        tm["task_manager_node"]
        bridge["supabase_status_bridge"]
    end

    subgraph L4["기능 계층 — ROS 2"]
        perc["perception_transform_node"]
        ctrl["robot_control_node"]
        conv["conveyor_serial_node"]
    end

    subgraph L5["장치 계층"]
        cam["RealSense"]
        arm["M0609, RG2"]
        belt["스텝모터"]
    end

    orch --> sess
    sess --> ui
    orch -->|"/task/start"| tm
    tm --> sess
    tm --> inv
    tm --> exc
    tm -->|"/task/status"| bridge
    bridge --> sess
    tm -->|"detect_once"| perc
    tm -->|"pick_and_place"| ctrl
    ctrl -->|"place_ready"| conv
    ctrl -->|"place_ready"| bridge
    perc -->|"get_current_pose"| ctrl
    cam --> perc
    ctrl --> arm
    conv --> belt
```

| 계층 | 책임 | 하지 않는 일 |
|---|---|---|
| 표현 | 대화 진행, 추천 계산, 상태 표시 | 로봇을 직접 움직이지 않는다. 시작 신호만 보낸다 |
| 데이터 | 주문·상태의 단일 원본, 재고와 예외 이력 | 동작 판단을 하지 않는다 |
| 조정 | 주문 해석, 순서 결정, 재시도·검증 정책 | 좌표 계산이나 모션 생성을 하지 않는다 |
| 기능 | 인식, 모션, 컨베이어 구동 | 다음에 무엇을 할지 스스로 정하지 않는다 |
| 장치 | 센서와 구동기 | — |

## 4. 구성 요소

### 4.1 패키지와 책임

| 패키지 | 종류 | 책임 | 상세 |
|---|---|---|---|
| `cobot_msgs` | 인터페이스 | 액션·메시지·서비스 정의 | [README](../../cobot_msgs/README.md) |
| `cobot_object_detection` | 라이브러리 + 노드 | YOLOv8-OBB 추론, 다중 프레임 융합 | [README](../../cobot_object_detection/README.md) |
| `cobot_perception` | 노드 | 한 번의 요청으로 캡처 → 추론 → 3D 변환 | [README](../../cobot_perception/README.md) |
| `cobot_robot_control` | 노드 | 모션 시퀀스 실행, 그리퍼, 작업 영역 가드 | [README](../../cobot_robot_control/README.md) |
| `cobot_task_manager` | 노드 | 주문 수행 상태 머신과 정책 | [README](../../cobot_task_manager/README.md) |
| `cobot_voice` | 노드 + 레거시 | ROS 상태를 Supabase 로 미러링 | [README](../../cobot_voice/README.md) |
| `cobot_db` | 라이브러리 | Supabase 접근 래퍼 | [README](../../cobot_db/README.md) |
| `conveyor_controller` | 노드 + 펌웨어 | 놓기 완료 신호로 컨베이어 구동 | [README](../../conveyor_controller/README.md) |
| `cobot_bringup` | launch | 노드 조합과 인자 | [README](../../cobot_bringup/README.md) |
| `cobot_config` | 설정 | 여러 패키지가 함께 읽는 YAML | [README](../../cobot_config/README.md) |
| `web_stt_supabase_v2` | 웹 앱 | 음성 대화, 추천, 상태 표시 | [04](04-voice-web-pipeline.md) |
| `experiments` | 학습 산출물 | 검출 모델 학습과 평가 | [README](../../experiments/README.md) |

### 4.2 런타임 노드

| 노드 | 프로세스 내부 구조 | 비고 |
|---|---|---|
| `task_manager_node` | 워커 스레드 1 + `MultiThreadedExecutor` | 서비스·액션 응답을 future polling(0.05 s)으로 기다린다 |
| `perception_transform_node` | `MultiThreadedExecutor` + 재진입 콜백 그룹 | 서비스 처리 중에도 카메라 콜백이 계속 들어와야 한다 |
| `robot_control_node` | 본 노드 + `robot_action_helper` + `robot_pose_helper`, 각각 4 스레드 실행기 | `DSR_ROBOT2` 의 내부 spin 과 충돌하지 않게 분리 ([ADR-05](#adr-05-로봇-sdk-호출을-보조-노드와-별도-실행기로-분리)) |
| `conveyor_serial_node` | 단일 스레드 + 1회성 타이머 | 직렬 포트 재연결 포함 |
| `supabase_status_bridge` | 단일 스레드 | 쓰기 실패 시 조용히 건너뜀 |
| `realsense2_camera` | 외부 패키지 | color 1280×720, depth 848×480, 30 fps, 정렬 깊이 |
| `rosbridge_websocket` | 외부 패키지 | 브라우저 → `/task/start` |

## 5. 인터페이스 목록

### 5.1 ROS 2

| 이름 | 종류 | 타입 | 제공 → 사용 | 용도 |
|---|---|---|---|---|
| `/task/start` | 서비스 | `std_srvs/Trigger` | task_manager ← 웹(rosbridge), 스크립트 | 주문 1건 수행 시작 |
| `/task/status` | 토픽 | `std_msgs/String` | task_manager → 브리지 | `"<상태> <부가정보>"` |
| `/task/result` | 토픽 | `std_msgs/String` | task_manager → 브리지 | 성공/실패와 사유 |
| `/perception/detect_once` | 서비스 | `cobot_msgs/DetectOnce` | perception ← task_manager | 현재 장면의 검출 목록 |
| `/robot/pick_and_place` | 액션 | `cobot_msgs/PickAndPlace` | robot_control ← task_manager | 집기·놓기, 군집 밀기 |
| `/robot/home` | 서비스 | `std_srvs/Trigger` | robot_control ← task_manager | 홈 자세 이동 |
| `/robot/stop` | 서비스 | `std_srvs/Trigger` | robot_control ← 운영자 | 정지 요청 |
| `/robot/get_current_pose` | 서비스 | `cobot_msgs/GetCurrentPose` | robot_control ← perception | 현재 TCP 자세 |
| `/conveyor/place_ready` | 토픽 | `std_msgs/Bool` | robot_control → conveyor, 브리지 | 놓기 완료 상태(10 Hz) |
| `/conveyor_cmd` | 토픽 | `std_msgs/String` | 운영자 → conveyor | 수동 명령 `F`/`R` 1~100, `STOP` |
| `/camera/camera/...` | 토픽 | `sensor_msgs/Image`, `CameraInfo` | realsense → perception | color, 정렬 depth, 내부 파라미터 |

필드 정의는 [cobot_msgs README](../../cobot_msgs/README.md) 에 있다.

### 5.2 외부

| 대상 | 프로토콜 | 사용처 | 내용 |
|---|---|---|---|
| Doosan 제어기 | TCP `192.168.1.100:12345` (launch 기본값) | `dsr_bringup2` | 모션 명령, 상태 |
| OnRobot RG2 | Modbus TCP `192.168.1.1:502` | `ModbusRG2Backend` | 폭·힘 명령, 상태 비트 |
| Arduino | 직렬 `/dev/ttyACM0` 115200 | `conveyor_serial_node` | 줄 단위 텍스트 명령 |
| Supabase | HTTPS REST, Realtime(WebSocket) | 웹, `cobot_db` | 세션·재고·예외 |
| OpenAI | HTTPS | 웹 | 전사, 분석 |
| ElevenLabs | HTTPS | 웹 | 음성 합성 |
| rosbridge | WebSocket (예: `ws://localhost:9090`) | 웹 | 서비스 호출 |

## 6. 배치

<p align="center">
  <img src="../assets/system-setup.jpg" alt="로봇, 그리퍼, 작업판, 컨베이어로 이루어진 실제 장비 구성" width="640"><br>
  <sub>실제 장비 배치 — 로봇 베이스 옆에 흰 작업판, 그 앞에 컨베이어가 가로로 놓인다. 카메라는 그리퍼에 달려 있다.</sub>
</p>

```mermaid
flowchart LR
    subgraph browser["브라우저 — Chrome 또는 Edge"]
        app["web_stt_supabase_v2<br/>Vite 개발 서버"]
    end

    subgraph pc["로봇 PC — Ubuntu 22.04, ROS 2 Humble"]
        nodes["task_manager, perception,<br/>robot_control, bridge"]
        rb["rosbridge_websocket"]
        cv["conveyor_serial_node"]
        dsr["dsr_bringup2"]
    end

    subgraph net["로봇 네트워크 192.168.1.0/24"]
        ctl["M0609 제어기"]
        rg2["RG2 Compute Box"]
    end

    cloud[("Supabase")]
    ext["OpenAI, ElevenLabs"]
    cam["RealSense"]
    ard["Arduino UNO"]

    app -->|"WebSocket"| rb
    app --> cloud
    app --> ext
    nodes --> cloud
    dsr -->|"Ethernet"| ctl
    nodes -->|"Modbus TCP"| rg2
    cam -->|"USB 3"| nodes
    cv -->|"USB 직렬"| ard
```

기동 단위는 넷이다. 한 명령으로 묶이지 않은 부분이 있다는 점이 운영상 주의점이다.

| 단위 | 명령 | 포함 |
|---|---|---|
| 로봇 측 | `ros2 launch cobot_bringup bringup_supabase.launch.py` | 카메라, 인식, 로봇 제어, 작업 관리, 상태 브리지 |
| 컨베이어 | `ros2 launch conveyor_controller conveyor_controller.launch.py` | 직렬 노드 (별도 기동) |
| 브리지 | `ros2 launch rosbridge_server rosbridge_websocket_launch.xml` | 웹소켓 (별도 기동) |
| 웹 | `npm run dev` (`web_stt_supabase_v2/`) | 음성 UI |

Docker 이미지(`Dockerfile`, [README_DOCKER.md](../../README_DOCKER.md))는 객체 검출 스트림 노드만 담은 구성이다. 현재 주 경로에서는 `perception_transform_node` 가 모델을 직접 적재하므로 이 컨테이너의 출력(`/detection/objects`)을 읽는 노드가 없다(KI-18).

## 7. 데이터 설계 요약

```mermaid
erDiagram
    robot_session {
        text id PK "항상 current"
        text display_state
        jsonb combo
        bool success
        text request_id
        text robot_state
        text robot_target_class
        timestamptz updated_at
    }
    inventory {
        text nut_type PK
        int4 current_stock "0 이상"
    }
    inventory_logs {
        uuid id PK
        text nut_type FK
        int4 change_amount
        text reason
        timestamptz created_at
    }
    exception_logs {
        uuid id PK
        text task_name "cluster_push 또는 verification_round"
        text state
        int4 error_code
        text target_class
        jsonb target_xyz
        timestamptz created_at
    }
    inventory ||--o{ inventory_logs : "변동 이력"
```

`robot_session` 은 다른 테이블과 외래 키로 묶이지 않는 단일 행이다. 웹이 쓰는 열(`display_state`, `combo`, `request_id` 등)과 로봇이 쓰는 열(`robot_state`, `robot_target_class`)이 한 행 안에서 나뉘어 있다. 상세는 [05-data-backend.md](05-data-backend.md).

## 8. 설계 결정 기록

각 결정은 **맥락 → 결정 → 대안 → 결과(얻은 것과 치른 대가)** 순으로 적는다.

### ADR-01. 음성 파이프라인을 브라우저에서 실행

- **맥락**: 처음에는 Python 프로세스가 마이크·호출어·전사·추천·DB 쓰기를 모두 맡았고, 웹은 표시와 함께 로컬 HTTP 브리지(`127.0.0.1:8765`)를 호출하는 얇은 트리거였다. 음성 흐름을 돌리려면 Python 쪽 오디오 의존성과 브리지 프로세스가 함께 떠 있어야 했다.
- **결정**: 호출어 → 녹음 → 전사 → 분석 → 추천 → 주문 게시를 모두 브라우저에서 수행한다.
- **대안**: Python 흐름과 HTTP 브리지(`web_voice_bridge_server.py`)를 유지 — 직전까지의 구조.
- **결과**: 브리지 프로세스가 사라지고, 마이크 권한과 에코 제거를 브라우저가 처리하며, 화면 상태와 대화 단계가 같은 코드에서 나온다. 브라우저는 `ros2 service call` 을 할 수 없어 rosbridge 가 새로 필요해졌다. 대가로 외부 API 키가 브라우저 번들에 들어간다(KI-09). 호출어도 전용 모델 대신 Web Speech API 의 문구 일치로 바뀌어 브라우저 의존이 생겼다.

### ADR-02. 주문 데이터는 DB 로, ROS 에는 시작 신호만

- **맥락**: 주문(종류 × 개수)을 로봇에 전달하는 길이 필요했다.
- **결정**: 웹은 주문을 `robot_session` 에 쓰고, ROS 에는 인자 없는 `/task/start` 만 호출한다. 작업 관리자가 DB 에서 주문을 읽는다.
- **대안**: rosbridge 로 주문 내용을 담은 서비스/액션을 직접 호출.
- **결과**: 화면이 보는 주문과 로봇이 수행하는 주문이 항상 같은 행이다. `request_id` 로 중복 수행을 막는다. 대가로 주문 수신이 클라우드 가용성에 묶이고, 브라우저에 쓰기 권한이 필요해 권한 정책이 느슨해졌다(KI-10).

### ADR-03. 인식을 스트림에서 요청-응답으로 전환

- **맥락**: 검출 노드가 계속 추론해 발행하고 변환 노드가 최신 메시지를 쓰는 구조에서는, 로봇이 움직이는 동안 찍힌 프레임이 섞여 엉뚱한 좌표가 나왔다.
- **결정**: `detect_once` 요청이 들어온 **뒤**의 프레임만 5장 모아 한 노드 안에서 추론·융합·변환한다.
- **대안**: 스트림 유지 + 타임스탬프 동기화 필터.
- **결과**: 색상·깊이·TCP 자세가 같은 정지 시점을 가리킨다. GPU 도 필요할 때만 쓴다. 대가로 요청당 지연이 늘고, 상시 시각화가 없어져 별도 뷰어(`scripts/yolo_rqt_view.py`)가 필요해졌다. 상세: [cobot_perception](../../cobot_perception/README.md), [팀 문서 06](../06_perception_trigger_redesign.md).

### ADR-04. 로봇 동작을 액션 하나로, 군집 밀기는 예약어로 재사용

- **맥락**: 집기·놓기는 수 초가 걸리고 취소와 진행 단계 보고가 필요하다. 나중에 "밀기" 동작이 추가됐다.
- **결정**: `PickAndPlace` 액션 하나에 stage 피드백을 싣는다. 밀기는 `target_class="__cluster_push__"` 예약어로 같은 액션을 재사용한다.
- **대안**: 밀기 전용 액션 정의.
- **결과**: 인터페이스 패키지를 다시 빌드하지 않고 기능을 추가했다. 대가로 goal 필드의 의미가 예약어에 따라 달라져(`grasp_xyz` = 진입점, `return_xyz` = 밀기 종점) 인터페이스만 봐서는 알 수 없다.

### ADR-05. 로봇 SDK 호출을 보조 노드와 별도 실행기로 분리

- **맥락**: `DSR_ROBOT2` 는 전역 노드 하나에 묶여 내부에서 `spin_until_future_complete` 를 호출한다. 같은 노드의 콜백 안에서 SDK 를 부르면 중첩 spin 으로 멈춘다(홈 서비스 교착으로 실제 발생).
- **결정**: 액션·서비스를 받는 `robot_action_helper`, 자세 조회를 중계하는 `robot_pose_helper` 를 따로 만들고 각각 4 스레드 실행기에서 돌린다.
- **대안**: 단일 노드 + 단일 실행기, 또는 SDK 대신 서비스 직접 호출.
- **결과**: 동작 실행 중에도 자세 조회와 취소가 응답한다. 대가로 한 프로세스에 노드 셋과 실행기 셋이 있어 구조를 이해하기 어렵다. 상세: [cobot_robot_control](../../cobot_robot_control/README.md).

### ADR-06. 작업 관리자는 워커 스레드에서 순차 실행

- **맥락**: 주문 수행은 "검출 → 선택 → 동작 → 대기"의 긴 순차 흐름이다.
- **결정**: 콜백이 아닌 워커 스레드가 흐름을 진행하고, 서비스·액션 응답은 future 를 0.05 s 간격으로 확인한다.
- **대안**: 콜백 체인, 비헤이비어 트리.
- **결과**: 흐름이 위에서 아래로 읽히는 평범한 코드가 됐고 중첩 spin 이 없다. 대가로 상태 전이가 코드 흐름에 녹아 있어 전이 규칙만 따로 시험하기 어렵다.

### ADR-07. 동작 결과 대신 개수 관측으로 완료를 판정

- **맥락**: 액션이 성공으로 끝나도 이송 중 낙하는 알 수 없다.
- **결정**: 시작 시와 종료 시 홈 자세에서 종류별 개수를 세고, `남은 수 = min(주문, max(0, 주문 − (처음 − 나중)))` 만큼 다시 집는다. 최대 5 라운드.
- **대안**: 그리퍼 파지 신호만 신뢰, 놓는 위치에 별도 센서.
- **결과**: 추가 하드웨어 없이 낙하를 보정한다. 대가로 개수만 비교하므로 "다른 알이 시야 밖으로 굴러 나간 경우"를 옮긴 것으로 오인할 수 있다(KI-15).

### ADR-08. 컨베이어는 토픽의 상승 에지로 구동

- **맥락**: 놓은 뒤 벨트를 한 칸 보내야 한다.
- **결정**: 로봇 제어 노드가 "그리퍼가 열렸고 TCP 가 놓는 위치에 있다"를 10 Hz 로 발행하고, 컨베이어 노드가 False → True 전환에서 정해진 명령을 정해진 시간 동안 실행한다.
- **대안**: 작업 관리자가 컨베이어 서비스를 직접 호출.
- **결과**: 작업 관리자가 컨베이어 유무를 몰라도 된다. 컨베이어 없이도 전체가 동작한다. 대가로 이송량이 시간 기반 개루프라 벨트 도착을 확인하지 못한다(KI-06).

### ADR-09. 기록 실패는 동작을 막지 않는다

- **맥락**: 재고 차감·예외 기록·상태 미러링은 네트워크를 탄다.
- **결정**: DB 호출의 모든 예외를 잡아 경고 로그만 남긴다. 모듈을 불러오지 못해도 노드는 뜬다.
- **대안**: 실패 시 재시도 큐, 또는 작업 중단.
- **결과**: 시연 중 네트워크 문제로 로봇이 멈추지 않는다. 대가로 기록이 빠져도 알아차리기 어렵고 나중에 보충할 수단이 없다.

### ADR-10. 운영 모델은 nano

- **맥락**: YOLOv8n-OBB(3.08 M)와 YOLOv8s-OBB(11.4 M)를 같은 데이터로 학습했다.
- **결정**: nano 의 2단계 `best.pt` 를 패키지에 포함해 운영한다.
- **대안**: small (test mAP@0.5:0.95 0.894, nano 는 0.872).
- **결과**: mAP@0.5 는 사실상 같고(0.992 대 0.991) 모델이 3.7배 작다. 대가로 엄격한 IoU 기준 정확도와 호두 성능에서 small 보다 낮다. 상세: [experiments](../../experiments/README.md).

### ADR-11. 백엔드를 Firebase 에서 Supabase 로 통합

- **맥락**: 실시간 세션은 Firestore, 재고·이력은 SQL 이 맞았다. 두 백엔드를 함께 쓰면 자격증명과 권한 설정이 두 배가 된다.
- **결정**: Supabase 하나로 세션(Realtime)과 이력(Postgres)을 모두 처리한다. Firebase 경로는 launch 인자로 남겨 둔다.
- **결과**: 운영 표면이 줄고 재고 차감을 트랜잭션으로 묶을 수 있게 됐다. 대가로 레거시 코드(`web_stt_firebase*`, Firebase 브리지)가 리포지토리에 남아 있다. 상세: [팀 문서 09](../09_supabase_migration.md).

### ADR-12. 카메라 구독 QoS 를 RELIABLE 로 고정

- **맥락**: 센서 데이터의 관례인 BEST_EFFORT 로 구독하자 CycloneDDS 환경에서 프레임이 전혀 들어오지 않았다.
- **결정**: RELIABLE · KEEP_LAST(1) 로 구독한다.
- **결과**: RealSense 발행자와 맞물려 수신된다. 대가로 무선 등 손실 환경에서는 지연이 쌓일 수 있으나, 같은 PC 안의 통신이라 영향이 없다.

## 9. 품질 속성별 설계 대응

| 품질 속성 | 위협 | 대응 | 근거 |
|---|---|---|---|
| 안전 | 잘못된 좌표로 테이블·주변 충돌 | 동작 전 전 경유점 영역 검사, 작업 관리자 단계에서 z 범위 선별 | ADR 외, [robot_control](../../cobot_robot_control/README.md) |
| 정확성 | 움직이는 중의 프레임 사용 | 트리거 이후 프레임만 사용, 픽 간 대기 | ADR-03 |
| 강건성 | 군집, 낙하, 파지 실패 | 밀기, 검증 라운드, 재시도 정책 | ADR-04, ADR-07 |
| 가용성 | 클라우드·TTS 장애 | 예외 삼킴, 브라우저 TTS 대체 | ADR-09 |
| 변경 용이성 | 현장 튜닝 반복 | YAML 분리, 리졸버 | [cobot_config](../../cobot_config/README.md) |
| 시험 용이성 | 하드웨어 의존 | mock 3종, 주문 공급자 교체 | [06](06-testing.md) |

## 10. 알려진 구조적 부채

구조 차원의 미해결 사항만 추린다. 전체 목록은 [08-retrospective.md](08-retrospective.md).

| 항목 | 내용 |
|---|---|
| 작업 영역 정의 중복 | 작업 관리자(z 40\~80 mm)와 로봇 제어(z 0\~500 mm)가 각자 YAML 에 영역을 갖는다 (KI-05) |
| 기동 단위 분산 | 컨베이어·rosbridge·웹이 주 launch 밖에 있다 (KI-06) |
| 미사용 설정 | `cobot_config` 의 YAML 다섯 개와 `cobot_bringup/config/params.yaml` 은 어떤 노드도 읽지 않는다 (KI-04) |
| 레거시 공존 | Firebase 경로, Python 음성 플로우, 스트림 검출 노드가 남아 있다 |
| 상태 어휘 불일치 | 작업 관리자의 상태 10개 중 브리지가 옮기는 것은 7개다 (KI-01) |
