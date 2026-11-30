# 음성 주문 견과류 Pick & Place 협동로봇 시스템

![ROS 2 Humble](https://img.shields.io/badge/ROS%202-Humble-22314E?logo=ros)
![Python](https://img.shields.io/badge/Python-3.10-3776AB?logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-React%2019-3178C6?logo=typescript&logoColor=white)
![YOLOv8-OBB](https://img.shields.io/badge/YOLOv8-OBB-00FFFF)
![Supabase](https://img.shields.io/badge/Supabase-Postgres%20%2B%20Realtime-3ECF8E?logo=supabase&logoColor=white)
![Doosan M0609](https://img.shields.io/badge/Robot-Doosan%20M0609-005EB8)

> 말로 주문하면 협동로봇이 견과류를 종류별·개수별로 집어 컨베이어로 내보낸다.
> 붙어 있는 알은 밀어서 떼고, 떨어뜨린 만큼은 다시 세어 보충한다.

ROKEY 7기 협동로봇 2차 프로젝트 · 2026-04-30 ~ 2026-05-13 (2주) · 팀 프로젝트

**바로 가기** · [프로덕트 보고서](docs/report/README.md) · [요구사항](docs/report/01-requirements.md) · [아키텍처](docs/report/02-architecture.md) · [동작 흐름](docs/report/03-workflow.md) · [시험 결과](docs/report/06-testing.md) · [문제 해결 기록](docs/report/07-troubleshooting.md) · [회고](docs/report/08-retrospective.md)

<p align="center">
  <img src="docs/assets/demo-end-to-end.gif" alt="음성 주문 화면과 로봇의 견과류 집기 시연" width="720"><br>
  <sub>최종 시연 — 왼쪽은 웹 화면(주문 문장 · 추천 조합 · 지금 집는 견과류), 오른쪽은 같은 시점의 로봇. 집은 견과류를 컨베이어 위에 내려놓는다.</sub>
</p>

---

## 목차

1. [프로젝트 개요](#1-프로젝트-개요)
2. [해결한 문제](#2-해결한-문제)
3. [시스템 구성](#3-시스템-구성)
4. [동작 흐름](#4-동작-흐름)
5. [핵심 기술](#5-핵심-기술)
6. [주요 설계 결정](#6-주요-설계-결정)
7. [문제 해결 사례](#7-문제-해결-사례)
8. [검증 결과](#8-검증-결과)
9. [담당 역할](#9-담당-역할)
10. [빠른 시작](#10-빠른-시작)
11. [리포지토리 구조](#11-리포지토리-구조)
12. [문서 지도](#12-문서-지도)
13. [한계와 다음 단계](#13-한계와-다음-단계)

---

## 1. 프로젝트 개요

| 항목 | 내용 |
|---|---|
| 한 줄 설명 | 음성 대화로 견과류 조합을 주문받아 로봇이 집어 내보내는 ROS 2 시스템 |
| 사용자 흐름 | 호출어 → "직업은?" → "포만감은?" → 조합 추천 → 로봇 동작 → 완료 안내 |
| 대상 물체 | 아몬드 · 캐슈넛 · 피스타치오 · 호두 (4종) |
| 로봇 | Doosan M0609 (6축) + OnRobot RG2 그리퍼 |
| 센서·구동기 | Intel RealSense D 시리즈(그리퍼 장착) · Arduino UNO 스텝모터 컨베이어 |
| 소프트웨어 | ROS 2 Humble · Python · YOLOv8-OBB · React 19 + Vite + Three.js · Supabase |
| 외부 서비스 | OpenAI Whisper · gpt-4o · ElevenLabs TTS |
| 규모 | 커밋 103건 · ROS 패키지 11개 · Python 약 11,000줄 · 웹 약 3,700줄 |

## 2. 해결한 문제

| 문제 | 왜 어려운가 | 이 시스템의 답 | 상세 |
|---|---|---|---|
| 작고 비슷하고 방향이 제각각인 물체 | 축 정렬 상자로는 파지 방향을 알 수 없다 | 회전 사각형(OBB) 검출 → 짧은 변 방향으로 파지 각 계산 | [검출](cobot_object_detection/README.md) · [3D 인식](cobot_perception/README.md) |
| 로봇이 움직이는 동안 찍힌 영상 | 과거 프레임 + 현재 자세 = 엉뚱한 좌표 | 요청 **이후**의 프레임만 모아 한 번에 추론·변환 | [3D 인식](cobot_perception/README.md) |
| 서로 붙어 있는 견과류 | 그리퍼 손가락이 옆 알을 튕겨 낸다 | 가장자리 간격으로 군집 판정 → 그리퍼를 닫은 채 밀어 분리 | [작업 관리](cobot_task_manager/README.md) |
| 조용한 실패 | 이송 중 떨어뜨려도 "성공"으로 끝난다 | 작업 전후 개수를 다시 세어 부족분을 보충 | [동작 흐름](docs/report/03-workflow.md) |
| 말로 하는 주문 | 자유 발화를 로봇이 수행할 수 있는 수량으로 | LLM 분석 + 허용 목록 검증 + 규칙 기반 수량 | [음성·웹](docs/report/04-voice-web-pipeline.md) |

## 3. 시스템 구성

<p align="center">
  <img src="docs/assets/system-setup.jpg" alt="로봇, 그리퍼, 작업판, 컨베이어로 이루어진 실제 장비 구성" width="640"><br>
  <sub>실제 구성 — Doosan M0609 와 그리퍼(카메라 장착), 견과류가 놓인 흰 작업판, 앞쪽의 컨베이어.</sub>
</p>

```mermaid
flowchart LR
    user(["사용자"])

    subgraph web["브라우저"]
        voice["음성 오케스트레이터<br/>호출어, STT, LLM, TTS"]
        view["상태 화면<br/>React, Three.js"]
    end

    supa[("Supabase<br/>세션, 재고, 예외 로그")]

    subgraph ros["로봇 PC — ROS 2 Humble"]
        tm["task_manager<br/>상태 머신, 정책"]
        perc["perception<br/>YOLO-OBB, 3D 변환"]
        ctrl["robot_control<br/>모션, 그리퍼"]
        conv["conveyor"]
        bridge["status_bridge"]
    end

    cam["RealSense"]
    arm["M0609 + RG2"]
    belt["컨베이어"]

    user <-->|"음성"| voice
    voice -->|"주문"| supa
    supa -->|"실시간"| view
    voice -->|"/task/start"| tm
    supa -->|"주문 읽기"| tm
    tm -->|"detect_once"| perc
    tm -->|"pick_and_place"| ctrl
    tm -->|"재고, 예외"| supa
    tm --> bridge -->|"진행 상태"| supa
    perc -.->|"TCP 자세"| ctrl
    cam --> perc
    ctrl --> arm
    ctrl -->|"place_ready"| conv --> belt
```

웹과 로봇은 **Supabase 의 한 행**을 함께 읽고 쓴다. 웹은 주문을 쓰고 로봇은 진행 상태를 쓴다. ROS 로는 "시작하라"는 신호만 간다.
계층·배치·인터페이스 목록은 [02-architecture.md](docs/report/02-architecture.md) 에 있다.

## 4. 동작 흐름

```mermaid
sequenceDiagram
    actor U as 사용자
    participant W as 웹
    participant DB as Supabase
    participant TM as task_manager
    participant P as perception
    participant RC as robot_control
    participant CV as conveyor

    U->>W: 호출어, 답변 2회
    W->>DB: 주문 게시 (조합, request_id)
    W->>TM: /task/start
    TM->>DB: 주문 읽기
    TM->>P: 처음 개수 세기
    loop 주문 수량만큼
        TM->>P: detect_once
        P-->>TM: 베이스 좌표, 파지 각
        opt 이웃과 붙어 있음
            TM->>RC: 밀어서 분리
        end
        TM->>RC: 집기, 놓기
        RC->>CV: place_ready
        CV->>CV: 5초 이송
    end
    loop 검증 최대 5회
        TM->>P: 나중 개수 세기
        TM->>RC: 부족분 다시 집기
    end
    TM->>DB: 완료
    DB-->>W: 실시간 반영
    W->>U: 완료 안내
```

구간별 계약, 상태 머신, 실패 경로는 [03-workflow.md](docs/report/03-workflow.md) 에 있다.

<p align="center">
  <img src="docs/assets/demo-gripper-pick.gif" alt="그리퍼가 견과류를 집어 옮기는 장면을 여러 각도에서 촬영한 모음" width="640"><br>
  <sub>집기 한 번 — 접근 → 하강 → 파지 → 상승 → 이송 → 놓기. 여러 각도에서 촬영한 장면 모음이다. 단계별 설명은 <a href="cobot_robot_control/README.md">cobot_robot_control</a>.</sub>
</p>

## 5. 핵심 기술

| 영역 | 구현 요점 | 보고서 |
|---|---|---|
| **검출 모델** | 446장·3,559개 인스턴스로 YOLOv8n-OBB 2단계 학습(640 → 800 px). 180° 회전 증강. nano 와 small 비교 후 nano 운영 | [experiments](experiments/README.md) |
| **다중 프레임 융합** | 5 프레임의 검출을 종류별 거리 임계값으로 묶어 중심·크기는 중앙값, 각도는 주기 π 의 원형 평균 | [cobot_object_detection](cobot_object_detection/README.md) |
| **3D 변환** | 회전 사각형 안쪽 70% 영역의 깊이 중앙값 → 핀홀 역투영 → Hand-Eye 행렬 × 현재 TCP 자세로 베이스 좌표 | [cobot_perception](cobot_perception/README.md) |
| **모션 시퀀스** | 접근 → 파지 → 파지 확인 → 들어올림 → 이송 → 놓기 → 복귀. 모든 경유점을 동작 전에 작업 영역과 대조 | [cobot_robot_control](cobot_robot_control/README.md) |
| **그리퍼** | RG2 를 Modbus TCP 로 직접 제어. 명령 직후 busy 가 오르기를 기다린 뒤 내려가기를 기다리는 2단계 대기 | [cobot_robot_control](cobot_robot_control/README.md) |
| **실행기 구조** | 스스로 spin 하는 로봇 SDK 와 충돌하지 않도록 보조 노드와 실행기를 분리 | [cobot_robot_control](cobot_robot_control/README.md) |
| **작업 정책** | 면적 큰 것 우선 선택, 파지 폭 = 짧은 변 + 여유, 실패 코드별 재시도·건너뜀·중단 | [cobot_task_manager](cobot_task_manager/README.md) |
| **군집 분산** | 회전 사각형의 투영 반폭으로 가장자리 간격 계산, 막히지 않은 쪽에서 진입해 밀기 | [cobot_task_manager](cobot_task_manager/README.md) |
| **음성 대화** | 브라우저에서 호출어·녹음·전사·분석·합성. 모델 출력은 허용 목록으로 검증, 실패 시 기본값으로 진행 | [04-voice-web-pipeline](docs/report/04-voice-web-pipeline.md) |
| **데이터** | 단일 행 실시간 세션, 한 트랜잭션으로 묶은 재고 차감 RPC, 예외 로그 | [05-data-backend](docs/report/05-data-backend.md) |
| **인터페이스** | 액션 1 · 메시지 2 · 서비스 3 | [cobot_msgs](cobot_msgs/README.md) |
| **기동·설정** | launch 5종, mock ↔ real 전환, 공유 YAML 탐색 순서 | [cobot_bringup](cobot_bringup/README.md) · [cobot_config](cobot_config/README.md) |

## 6. 주요 설계 결정

| 결정 | 버린 대안 | 얻은 것 | 치른 대가 |
|---|---|---|---|
| 인식을 **요청-응답**으로 | 상시 스트림 + 최신 값 사용 | 영상·깊이·자세가 같은 정지 시점 | 요청당 지연, 상시 시각화 없음 |
| 주문은 **DB**, ROS 는 시작 신호만 | 주문을 ROS 메시지로 전달 | 화면과 로봇이 같은 주문을 봄, 중복 방지 | 주문 수신이 클라우드에 의존 |
| 로봇 동작은 **액션 하나** | 동작마다 인터페이스 | 인터페이스 변경 없이 밀기 추가 | 예약어에 따라 필드 뜻이 달라짐 |
| 완료는 **개수 관측**으로 판정 | 그리퍼 신호만 신뢰 | 추가 센서 없이 낙하 보정 | 개수만 비교하는 한계 |
| 컨베이어는 **토픽 에지**로 구동 | 작업 관리자가 직접 호출 | 컨베이어 없이도 전체 동작 | 시간 기반 개루프 |
| 기록 실패는 **동작을 막지 않음** | 실패 시 중단·재시도 | 네트워크 문제로 멈추지 않음 | 누락을 알기 어려움 |

열두 건의 결정 기록(맥락·대안·결과)은 [02-architecture.md §8](docs/report/02-architecture.md#8-설계-결정-기록) 에 있다.

## 7. 문제 해결 사례

| 증상 | 근본 원인 | 조치 |
|---|---|---|
| 홈 복귀가 **두 번째 호출부터** 10초 타임아웃 | 로봇 SDK 가 콜백 안에서 실행기를 다시 돌리는 중첩 구조 | 서비스를 별도 실행기의 보조 노드로 이동 |
| 2~3번째 픽이 **50~100 mm** 빗나감 | 이동 중 프레임에 정지 후 자세를 곱함 | 픽 사이 대기 → 이후 인식을 요청-응답으로 재설계 |
| 카메라 프레임 **0 Hz** | CycloneDDS 에서 신뢰성 QoS 불일치 + 2.7 MB 메시지 | RELIABLE · KEEP_LAST(1) 로 구독 |
| 자세 조회에 **2초** | polling 하는 핸들러가 실행기 스레드를 모두 점유 | 스레드 2 → 4, 타임아웃을 계층으로 |
| 붙은 **아몬드 두 알이 하나로** 검출 | 크기와 무관한 단일 중복 제거 임계값 | 종류별 임계값을 공유 설정으로 |
| 로봇이 움직이기 전에 화면이 **완료** | 접수 응답을 완료로 해석 | 완료를 별도 신호(DB 실시간)로 분리 |

열두 건 전체와 되풀이된 패턴은 [07-troubleshooting.md](docs/report/07-troubleshooting.md) 에 있다.

## 8. 검증 결과

| 항목 | 결과 | 근거 |
|---|---|---|
| 검출 정확도 (test) | mAP@0.5 **0.992** · mAP@0.5:0.95 0.872 · 캐슈넛 재현율 0.980 | 학습 PC 평가, [experiments](experiments/README.md) |
| 추론 시간 | 약 15 ms/장 (RTX 5060 Laptop, 800 px) | 같은 출처 |
| 단위 테스트 | 68건 중 **54 통과** · 4 실패 · 10 미실행 | 2026-11-30 실측, [06-testing](docs/report/06-testing.md) |
| 웹 빌드 | 타입 검사·빌드 통과, 린트 오류 1건 | 같은 출처 |
| 작업 영역 가드 | 영역 밖 좌표는 모션 명령 전에 거부 (3건 통과) | 같은 출처 |
| 실기 통합 | 음성 주문 → 집기 → 컨베이어 → 완료 표시 | 팀 작업 기록 |

실패한 테스트 4건은 코드 변경을 테스트가 따라가지 못한 경우이며, 그중 1건은 실제 누락(상태 매핑)을 가리킨다.
**집기 성공률과 주문당 소요 시간은 측정 기록이 없다.** 검증된 범위와 그렇지 않은 범위는 [06-testing.md](docs/report/06-testing.md) 에 구분해 두었다.

<p align="center">
  <img src="docs/assets/obb-detection-result.png" alt="견과류 영상에 회전 사각형과 클래스, 신뢰도가 표시된 검출 결과 화면" width="480"><br>
  <sub>회전 사각형(OBB) 검출 결과 예 — 종류·신뢰도와 함께 물체의 방향이 사각형의 기울기로 나온다. 학습 과정은 <a href="experiments/README.md">experiments</a>.</sub>
</p>

## 9. 담당 역할

커밋 기록(`jinw00ch01` / `jin_w00_ch01`, 10건)에 근거한 본인 작업이다.

| 영역 | 내용 | 커밋 |
|---|---|---|
| 프로젝트 골격 | ROS 2 패키지 구조, 인터페이스 초안 | `7e0efe4` |
| 데이터 수집 | TCP 좌표가 붙은 이미지 수집 도구 | `d531c6e` |
| 검출 모델 | 데이터셋 통합·분할, YOLOv8-OBB nano·small 학습과 평가 | `12921e1` |
| 로봇 파이프라인 | 인식 → 작업 관리 → 로봇 제어 통합. 액션·서비스 정의, 모션 시퀀스, 그리퍼 제어, mock 구현 | `a828956` |
| 대상 선택 | 면적 기반 선택, 종류별 할당량 연속 집기 도구 | `09475b5` |
| 음성 ↔ 로봇 연결 | 주문 파일 공급자, `/task/start`, 중복 주문 방지 | `b6cecd8` |
| 문제 해결 | 홈 서비스 교착 수정, 이동 중 프레임 문제의 원인 규명과 대기 도입 | `b6cecd8`, `9133df1` |
| 마무리 | 실행 매뉴얼, 빈 패키지 제거, 캘리브레이션 튜닝 | `53d33c1`, `4de668b`, `35bb7a3` |

팀 전체의 기여는 [08-retrospective.md §6.2](docs/report/08-retrospective.md#62-기여) 에 커밋 기록 기준으로 정리했다.

## 10. 빠른 시작

> 작업공간은 `~/cobot_ws`, 이 리포지토리는 `src/cobot2` 에 있다고 가정한다.
> 사전 점검과 환경 변수는 [docs/03_run_manual.md](docs/03_run_manual.md), launch 인자는 [cobot_bringup](cobot_bringup/README.md) 참조.

**사전 준비**

| 항목 | 내용 |
|---|---|
| OS·ROS | Ubuntu 22.04 · ROS 2 Humble · `ROS_DOMAIN_ID=66` |
| 로봇 패키지 | `doosan-robot2` (mock 모드에서도 `dsr_msgs2` 필요) |
| DB | Supabase 프로젝트에 [`cobot_db/sql/init.sql`](cobot_db/sql/init.sql) 적용, `cobot_db/.env` 작성 |
| 웹 | Node.js, `web_stt_supabase_v2/.env` 작성 ([변수 목록](docs/report/04-voice-web-pipeline.md#5-환경-변수)) |

**빌드와 실행**

```bash
cd ~/cobot_ws
colcon build --symlink-install
source install/setup.bash

# 1) 로봇 측 — 카메라, 인식, 로봇 제어, 작업 관리, 상태 브리지
#    - 기본값은 로봇·그리퍼 mock 이다. 실기는 config_robot_control 로 real 설정을 지정한다.
#    - task_autostart:=false 로 웹의 /task/start 를 기다린다 (기본값 true 는 기동 직후 주문을 읽는다).
#    - 실기 조합은 로봇이 실제로 움직인다. 비상 정지를 손에 든 상태에서만 실행한다.
ros2 launch cobot_bringup bringup_supabase.launch.py \
    task_autostart:=false \
    enable_dsr_bringup:=true dsr_mode:=real dsr_host:=<제어기 IP> \
    config_robot_control:=$(ros2 pkg prefix cobot_robot_control)/share/cobot_robot_control/config/robot_control.real.yaml

# 2) 컨베이어 (별도 터미널)
ros2 launch conveyor_controller conveyor_controller.launch.py

# 3) 웹 ↔ ROS 연결 (별도 터미널)
ros2 launch rosbridge_server rosbridge_websocket_launch.xml

# 4) 웹 UI (별도 터미널)
cd src/cobot2/web_stt_supabase_v2 && npm install && npm run dev
```

**하드웨어 없이 흐름만 확인** — mock 인식·로봇·주문으로 상태 머신을 돌리는 절차는 [docs/03_run_manual.md §5](docs/03_run_manual.md), mock ↔ 실기를 가르는 네 개의 스위치와 조합 예시는 [cobot_bringup](cobot_bringup/README.md) 에 있다.

**단계별 점검 도구** — 종류 하나만 집기(`pick_one.py`), 할당량대로 연속 집기(`pick_all.py`), 검출 시각화(`yolo_rqt_view.py`): [scripts](scripts/README.md).

## 11. 리포지토리 구조

```
cobot2/
├── cobot_msgs/               # 액션·메시지·서비스 정의
├── cobot_object_detection/   # YOLOv8-OBB 추론, 다중 프레임 융합
├── cobot_perception/         # detect_once: 캡처 → 추론 → 3D 변환
├── cobot_robot_control/      # PickAndPlace 액션 서버, 모션, RG2
├── cobot_task_manager/       # 상태 머신, 선택·군집·재시도·검증 정책
├── cobot_voice/              # Supabase 상태 브리지 (+ 레거시 음성 흐름)
├── cobot_db/                 # Supabase 래퍼, 스키마 SQL
├── conveyor_controller/      # 직렬 노드, Arduino 펌웨어
├── cobot_bringup/            # launch
├── cobot_config/             # 공유 YAML
├── web_stt_supabase_v2/      # 음성 UI (React, Vite, Three.js)
├── experiments/              # 검출 모델 학습 스크립트와 결과
├── nuts_data_recording/      # 이미지 수집 도구
├── scripts/                  # 단계별 검증 스크립트
├── docs/
│   ├── report/               # 프로덕트 보고서 (요구사항 ~ 회고)
│   ├── assets/               # 시연 GIF, 장비 사진, 구성도, 화면 캡처
│   ├── 01 ~ 09_*.md          # 팀 작성 운영·설계 문서
│   └── changelog/            # 일자별 작업 기록
├── web_stt_firebase*/        # 레거시 웹 (Firebase)
├── Dockerfile, docker-compose.yml   # 검출 노드 전용 이미지
└── _archive_cleanup/, docs/_archive/   # 보존용, 빌드·실행 대상 아님
```

## 12. 문서 지도

### 프로덕트 보고서 — [`docs/report/`](docs/report/README.md)

| # | 문서 | 내용 |
|---|---|---|
| 01 | [요구사항 명세](docs/report/01-requirements.md) | 문제 정의, 시나리오, 기능·비기능 요구사항, 추적표 |
| 02 | [아키텍처 설계서](docs/report/02-architecture.md) | 계층, 배치, 인터페이스 목록, 설계 결정 12건 |
| 03 | [동작 흐름 명세](docs/report/03-workflow.md) | 전체 시퀀스, 구간별 계약, 상태 머신, 실패 경로 |
| 04 | [음성·웹 파이프라인](docs/report/04-voice-web-pipeline.md) | 대화 사이클, 분석·추천, 주문 게시, 화면 |
| 05 | [데이터 백엔드](docs/report/05-data-backend.md) | 스키마, 원자적 재고 차감, 권한 모델, 실시간 동기화 |
| 06 | [시험 보고서](docs/report/06-testing.md) | 단위 테스트 실측, 모델 평가, 미검증 범위 |
| 07 | [문제 해결 기록](docs/report/07-troubleshooting.md) | 증상 → 원인 → 조치 12건 |
| 08 | [회고](docs/report/08-retrospective.md) | 결과, 알려진 이슈 32건, 로드맵, 이력과 기여 |

### 패키지별 기술 보고서

| 패키지 | 문서 |
|---|---|
| 인터페이스 | [cobot_msgs/README.md](cobot_msgs/README.md) |
| 객체 검출 | [cobot_object_detection/README.md](cobot_object_detection/README.md) |
| 3D 인식 | [cobot_perception/README.md](cobot_perception/README.md) |
| 로봇 제어 | [cobot_robot_control/README.md](cobot_robot_control/README.md) |
| 작업 관리 | [cobot_task_manager/README.md](cobot_task_manager/README.md) |
| 음성·상태 브리지 | [cobot_voice/README.md](cobot_voice/README.md) |
| 기동 | [cobot_bringup/README.md](cobot_bringup/README.md) |
| 공유 설정 | [cobot_config/README.md](cobot_config/README.md) |
| 모델 학습 | [experiments/README.md](experiments/README.md) |
| 데이터 수집 | [nuts_data_recording/README.md](nuts_data_recording/README.md) |
| 검증 스크립트 | [scripts/README.md](scripts/README.md) |
| 데이터베이스 *(팀 작성)* | [cobot_db/README.md](cobot_db/README.md) |
| 컨베이어 *(팀 작성)* | [conveyor_controller/README.md](conveyor_controller/README.md) |
| 웹 UI *(팀 작성)* | [web_stt_supabase_v2/README.md](web_stt_supabase_v2/README.md) |
| Docker *(팀 작성)* | [README_DOCKER.md](README_DOCKER.md) |

### 팀 작성 운영·설계 문서

| 문서 | 내용 |
|---|---|
| [01_system_architecture.md](docs/01_system_architecture.md) | 시스템 구성, 데이터 계약, 하드웨어 |
| [02_ros_node_architecture.md](docs/02_ros_node_architecture.md) | 노드별 ROS 인터페이스와 파라미터 |
| [03_run_manual.md](docs/03_run_manual.md) | 단계별 실행·운영 매뉴얼 |
| [04_validation_checklist.md](docs/04_validation_checklist.md) | 사전 점검·수용 시험 체크리스트 |
| [05_clustered_nuts_handling.md](docs/05_clustered_nuts_handling.md) | 군집 처리 설계 |
| [06_perception_trigger_redesign.md](docs/06_perception_trigger_redesign.md) | 인식 재설계 보고 |
| [07_verification_and_correction_loop.md](docs/07_verification_and_correction_loop.md) | 검증·보정 루프 보고 |
| [08_cluster_handling_implementation.md](docs/08_cluster_handling_implementation.md) | 군집 처리 구현 보고 |
| [09_supabase_migration.md](docs/09_supabase_migration.md) | Supabase 백엔드 이전 |
| [cleanup_deletion_proposal.md](docs/cleanup_deletion_proposal.md) | 아카이브·삭제 계획 |
| [changelog/](docs/changelog/) | 일자별 작업 기록 7건 |

팀 문서 일부는 이후 코드 변경을 반영하지 못했다. 확인된 차이는 [회고의 KI-13](docs/report/08-retrospective.md#34-품질문서) 에 있다.

## 13. 한계와 다음 단계

| 구분 | 내용 |
|---|---|
| 측정 | 시스템 수준의 성공률·소요 시간 기록이 없다 |
| 보안 | 외부 API 키가 브라우저에 들어가고, DB 쓰기 권한이 공개 키에 열려 있다. 로컬 시연 전용 구조다 |
| 검증 | 놓는 쪽을 확인하지 않고 작업면의 개수만 비교한다 |
| 컨베이어 | 시간 기반 개루프로, 도착을 확인하지 않는다 |
| 정지 | 소프트웨어 정지 요청은 진행 중인 모션을 즉시 끊지 못한다. 실기에서는 비상 정지를 우선한다 |
| 운영 | 컨베이어·rosbridge·웹을 따로 띄워야 한다. 테스트가 자동으로 실행되지 않는다 |

알려진 이슈 32건과 단계별 로드맵은 [08-retrospective.md](docs/report/08-retrospective.md) 에 있다.

---

`_archive_cleanup/` 과 `docs/_archive/` 는 이력 보존용이며 빌드·실행 대상이 아니다. 사유는 [cleanup_deletion_proposal.md](docs/cleanup_deletion_proposal.md) 참조.
