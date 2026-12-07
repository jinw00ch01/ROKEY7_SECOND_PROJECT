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

**바로 가기** · [시연 영상 (YouTube)](https://youtu.be/r4ntO0uRgcE) · [프로덕트 보고서](docs/report/README.md) · [요구사항](docs/report/01-requirements.md) · [아키텍처](docs/report/02-architecture.md) · [동작 흐름](docs/report/03-workflow.md) · [시험 결과](docs/report/06-testing.md) · [문제 해결 기록](docs/report/07-troubleshooting.md) · [회고](docs/report/08-retrospective.md)

https://github.com/user-attachments/assets/b5312ea5-a9c8-4ad0-96b1-44bab715dc9d

<p align="center">
  <sub>시연 영상. 왼쪽은 웹 화면(주문 문장 · 추천 조합 · 지금 집는 견과류), 오른쪽은 같은 시점의 로봇이고, 집은 견과류를 컨베이어 위에 내려놓는다. 재생기가 보이지 않으면 <a href="https://youtu.be/r4ntO0uRgcE">YouTube</a> 에서 볼 수 있다.</sub>
</p>

https://github.com/user-attachments/assets/030d7ea1-666e-4b2b-88ae-e53eabcc0823

<p align="center">
  <sub>군집 판정과 밀어서 분리의 실제 예시. 붙어 있는 견과류를 그리퍼를 닫은 채 밀어 떼어 놓은 뒤, 하나씩 집어 컨베이어 위에 내려놓는다. 판정 방법과 밀기 경로는 <a href="#cluster-push">5. 핵심 기술의 군집 판정과 밀어서 분리</a>에, 구현은 <a href="docs/08_cluster_handling_implementation.md">군집 처리 구현 보고</a>에 있다.</sub>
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
| 센서·구동기 | Intel RealSense D 시리즈(그리퍼 장착, 발표 자료 표기는 D435i) · Arduino UNO 스텝모터 컨베이어 |
| 소프트웨어 | ROS 2 Humble · Python · YOLOv8-OBB · React 19 + Vite + Three.js · Supabase |
| 외부 서비스 | OpenAI Whisper · gpt-4o · ElevenLabs TTS |
| 규모 | 커밋 103건 · ROS 패키지 11개 · Python 약 11,000줄 · 웹 약 3,700줄 |
| 발표 · 시연 | 프로젝트 발표 「음성 기반의 사용자 맞춤형 견과류 배식 협동로봇 시스템」 (A그룹 2조) · [시연 영상 (YouTube)](https://youtu.be/r4ntO0uRgcE) |

발표 자료에서 가져온 그림과 내용은 설명에 "발표 자료"라고 적었다. 원본 그림은 [`docs/assets/presentation/`](docs/assets/presentation/) 에 있다. 발표 자료와 리포지토리의 기록이 다른 값은 리포지토리(코드 · 설정 · 실험 리포트)를 따랐다.

**기획 배경 (발표 자료)** — 주제는 무인 견과 디스펜서다. 말 한마디로 맞춤형 견과류 조합이 사용자 앞에 나오게 하는 것이 기획 의도였다.

| 축 | 내용 |
|---|---|
| 헬스 스낵 | 아몬드 · 캐슈넛 · 피스타치오 · 호두 4종을 다룬다 |
| 개인 맞춤형 추천 | 사용자의 직업과 포만감에 따라 견과류 조합과 양을 정한다 |
| 무인화 | 키오스크, 오피스 라운지, 헬스장 자판기처럼 사람 없이 운영하는 자리를 겨냥한다 |
| 협동로봇 효용 검증 | 정밀 Pick & Place 와 AI(STT · LLM · CV)를 하나의 데모로 묶고, 품목을 늘릴 수 있는 기반을 만든다 |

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

<p align="center">
  <img src="docs/assets/presentation/system-architecture.jpg" alt="발표 자료의 시스템 구성도: 프런트엔드, 백엔드, AI Vision, ROS 2 영역" width="760"><br>
  <sub>같은 구성을 기술 스택 기준으로 그린 발표 자료의 구성도. 프런트엔드(React · Vite · Three.js · TypeScript, OpenAI Whisper), 백엔드(Supabase, rosbridge), AI Vision(Docker 안의 Ultralytics YOLOv8), ROS 2 쪽의 Doosan M0609 · OnRobot RG2 · Intel RealSense · Arduino 컨베이어로 나뉜다.</sub>
</p>

<p align="center">
  <img src="docs/assets/presentation/node-architecture.jpg" alt="발표 자료의 노드 구성도: 웹, Supabase, ROS 2 노드, 하드웨어" width="420"><br>
  <sub>노드 구성도 (발표 자료). 웹이 Supabase 에 주문을 쓰면 <code>task_manager_node</code> 가 <code>perception_transform_node</code> 와 <code>robot_control_node</code> 를 부르고, <code>supabase_status_bridge</code> 가 진행 상태를 Supabase 로 돌려보낸다.</sub>
</p>

**개발 환경 (발표 자료)**

| 구분 | 도구 |
|---|---|
| 협업 | Slack · Notion · Google Drive |
| 개발 | Docker · GitHub · VS Code |
| AI · DB | Roboflow · Supabase |
| 하드웨어 제어 | ROS 2 · Ubuntu · Arduino · RoboDK |

**Docker 로 맞춘 검출 환경 (발표 자료)** — 검출 노드는 Docker 이미지 하나로 실행한다. 실행 방법은 [README_DOCKER.md](README_DOCKER.md) 에 있다.

| 목적 | 내용 |
|---|---|
| 환경 표준화 | Ultralytics YOLO, OpenCV, ROS 2 를 이미지 하나에 담아, 팀원마다 라이브러리 버전이 달라 생기는 설치 오류를 막는다 |
| 하드웨어 가속 | 컨테이너에 GPU 를 넘겨 CUDA 로 추론한다. GPU 가 없을 때는 `device` 를 `cpu` 로 바꿔 같은 가중치로 돌린다 |
| 통신 | 호스트 네트워크 모드를 써서 컨테이너와 호스트의 ROS 2 노드가 같은 네트워크에서 토픽을 주고받는다 |
| 실행 | 명령 한 줄(`docker-compose up -d --build`)로 빌드와 실행을 마친다 |

**Supabase 테이블 (발표 자료)** — 재고는 사람이 세지 않고 DB 가 계산하며, 작업 중에 생긴 예외는 원인 분석에 쓰도록 기록한다.

| 테이블 | 용도 |
|---|---|
| `robot_session` | 웹과 ROS 가 함께 보는 실시간 세션 상태. 행은 하나뿐이다 |
| `inventory` | 견과류 종류별 현재 재고 |
| `inventory_logs` | 재고가 바뀔 때마다 쌓이는 이력(수량, 사유) |
| `exception_logs` | 작업 실패와 이상 상태 기록(작업 상태, 위치, 오류 메시지) |

<table>
  <tr>
    <td width="40%" align="center"><img src="docs/assets/supabase-inventory.png" alt="Supabase 테이블 편집기. 왼쪽에 테이블 목록, 오른쪽에 inventory 테이블의 종류별 재고가 보인다"><br><sub>Supabase 테이블 편집기. 왼쪽 목록에 위 네 테이블이 있고, 오른쪽은 종류별 현재 재고(<code>inventory</code>)다.</sub></td>
    <td width="60%" align="center"><img src="docs/assets/supabase-inventory-logs.png" alt="inventory_logs 테이블. 종류, 변화량, 사유, 시각이 행마다 기록되어 있다"><br><sub><code>inventory_logs</code>. 집기 한 번이 한 행이다. <code>reason</code> 으로 본 작업의 집기(<code>primary_pick_success</code>)와 검증 라운드의 보충 집기(<code>verify1_pick_success</code>)가 구분된다.</sub></td>
  </tr>
</table>

열 구성과 권한 모델은 [05-data-backend.md](docs/report/05-data-backend.md) 에 있다.

## 4. 동작 흐름

<p align="center">
  <img src="docs/assets/presentation/service-flow-timeline.png" alt="발표 자료의 주문 처리 타임라인: 대기부터 완료까지 일곱 단계" width="720"><br>
  <sub>주문 처리 타임라인 (발표 자료). 대기 → 음성 수집 → 추천 → 작업 전달 → 작업 루프 → 검증 → 완료의 일곱 단계다. 아래 시퀀스 다이어그램은 같은 흐름을 구성 요소 사이의 호출로 풀어 쓴 것이다.</sub>
</p>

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

<p align="center">
  <img src="docs/assets/presentation/task-manager-flow.jpg" alt="작업 관리자의 주문 큐, 상태 머신, 대상 선택, 재시도 정책" width="820"><br>
  <sub>작업 관리자 안의 흐름 (발표 자료). 주문을 읽어 큐에 넣고, 상태 머신이 <code>detect_once</code> 로 후보를 받아 대상을 고른 뒤 <code>pick_and_place</code> 를 보낸다. 결과는 재시도 정책을 거쳐 상태 머신으로 돌아온다.</sub>
</p>

<p align="center">
  <img src="docs/assets/presentation/conveyor-event-gate.jpg" alt="컨베이어 구동 조건: TCP 위치와 그리퍼 열림이 모두 참일 때 일정 시간 구동" width="820"><br>
  <sub>컨베이어가 도는 조건 (발표 자료). TCP 가 놓는 위치 안에 있고 그리퍼가 열렸을 때만 <code>place_ready</code> 가 참이 되고, 그 순간 컨베이어가 정해진 시간만큼 돈다.</sub>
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

**데이터셋 라벨링** — 로봇 손목 카메라로 찍은 이미지를 Roboflow 에서 라벨링했다. 처음에는 축 정렬 박스로 라벨을 달았고, 이후 견과류의 외곽을 따라 찍는 폴리곤 라벨로 바꿔 거기서 회전 사각형 형식의 데이터셋을 만들었다. 수집 도구는 [nuts_data_recording](nuts_data_recording/README.md), 라벨링 과정은 [experiments §3.4](experiments/README.md#34-라벨링-과정) 에 있다.

<table>
  <tr>
    <td width="43%" align="center"><img src="docs/assets/dataset-roboflow-annotated.png" alt="Roboflow 에서 라벨링을 마친 이미지 목록. 견과류마다 색이 다른 외곽선이 그려져 있다"><br><sub>라벨링을 마친 한 묶음. 떨어져 있는 장면과 붙어 있는 장면이 섞여 있다.</sub></td>
    <td width="57%" align="center"><img src="docs/assets/dataset-polygon-annotation.png" alt="Roboflow 폴리곤 라벨링 화면. 견과류의 외곽이 종류별 색 폴리곤으로 둘러져 있다"><br><sub>폴리곤 라벨링 화면. 실제 외곽을 따라가므로 기울어진 물체에서도 배경이 섞이지 않는다. 라벨링 도중의 화면이라 클래스 표기가 최종 4종 이름과 다르다.</sub></td>
  </tr>
</table>

아래는 발표 자료에서 다룬 내용을 영역별로 옮긴 것이다.

**검출 모델: 축 정렬 박스에서 회전 박스로 (발표 자료)** — 검출 모델은 세 번 바꿔 가며 골랐다. 표의 수치는 [experiments](experiments/README.md) 의 실험 리포트 기준이다.

| 항목 | 1차 YOLOv8n (축 정렬 박스) | 2차 YOLOv8n-OBB (채택) | 3차 YOLOv8s-OBB |
|---|---|---|---|
| test mAP@0.5 | 0.985 | 0.992 | 0.991 |
| test mAP@0.5:0.95 | 0.79 | 0.872 | 0.894 |
| 캐슈넛 재현율 | 0.88 | 0.980 | 0.992 |
| 회전 각 | 나오지 않는다. 따로 계산해야 한다 | 모델이 직접 출력 | 모델이 직접 출력 |
| 가중치 크기 | — | 6.6 MB | 23.3 MB |
| 결론 | 폐기 | 운영 모델 | 대안으로 보존 |

2차와 3차는 test 집합이 달라 수치를 그대로 맞비교할 수는 없다([experiments §3.2](experiments/README.md#32-분할)).

- **1차를 버린 이유.** 박스가 축에 맞춰 나와 파지 각을 따로 계산해야 했고, 붙어 있는 견과류가 한 박스로 묶였으며, 길쭉한 캐슈넛이 중복 제거(NMS)에서 빠졌다. 회전각 · 중심 · 자세를 구하는 후처리가 뒤 단계의 부담으로 남았다.
- **혼동 행렬을 보고 데이터 보강.** 1차 모델의 검증 혼동 행렬에서 캐슈넛이 피스타치오 · 호두 · 배경과 섞였다. 그래서 캐슈넛 비중이 높고 피스타치오와 호두가 섞인 장면 50장을 추가로 촬영했다(데이터셋의 `extra_cashew` 소스). 발표 자료에는 견과류가 없는 빈 배경 사진을 넣는 방안도 적혀 있다.
- **2차에서 바꾼 것.** 사전학습 가중치 `yolov8n-obb.pt` 로 출력 헤드를 회전 박스용으로 바꾸고, 라벨을 꼭짓점 네 개 형식으로 만들었다. 강한 증강으로 학습한 뒤 증강을 끄고 미세 조정하는 2단계 학습을 넣었고, conf · iou 조합을 훑어 conf 0.40, iou 0.50 에서 F1 이 가장 높다는 것을 확인했다.
- **3차를 시도한 이유와 결과.** nano 에서 호두의 박스 정밀도가 다른 종류보다 낮아 더 큰 small 모델을 시험했다. 정밀도는 조금 올랐지만 가중치는 약 3.5배, 1단계 학습 시간은 약 27배가 들어 운영 모델은 nano 로 유지했다.
- **운영 설정.** 신뢰도 임계값은 스윕 최적값 0.40 보다 보수적인 0.75 로 잡았다. 잘못 집어 사이클이 멈추는 손해가 더 크다고 보고 오검출 차단을 우선했다. 추론 해상도는 800 px, 장치는 `cuda:0` 이다.

<table>
  <tr>
    <td width="50%" align="center"><img src="docs/assets/presentation/detection-samples-aabb.jpg" alt="1차 축 정렬 박스 모델의 예측 예"><br><sub>1차 — 축 정렬 박스. 종류와 위치는 맞지만 물체가 어느 쪽으로 누워 있는지는 알 수 없다. (발표 자료)</sub></td>
    <td width="50%" align="center"><img src="docs/assets/presentation/detection-samples-obb.jpg" alt="2차 회전 박스 모델의 예측 예"><br><sub>2차 — 회전 박스(nano). 박스가 물체 방향을 따라 기울고, 붙어 있는 견과류도 하나씩 나뉜다. 윗줄은 처음 보는 촬영 세션이다. (발표 자료)</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/assets/presentation/detection-aabb-per-class.jpg" alt="1차 모델의 종류별 지표 막대그래프"><br><sub>1차 모델의 종류별 지표(test). 캐슈넛 재현율과 네 종류의 mAP@0.5:0.95 가 낮다. (발표 자료)</sub></td>
    <td align="center"><img src="docs/assets/presentation/detection-obb-per-class.jpg" alt="2차 모델의 종류별 지표 막대그래프"><br><sub>2차 모델의 종류별 지표(test). 캐슈넛 재현율이 회복됐고, 호두의 mAP@0.5:0.95 가 가장 낮다. (발표 자료)</sub></td>
  </tr>
</table>

<p align="center">
  <img src="docs/assets/presentation/aabb-confusion-matrix-counts.jpg" alt="1차 모델의 검증 혼동 행렬" width="520"><br>
  <sub>1차 모델의 검증 혼동 행렬 (발표 자료). 캐슈넛 열에 피스타치오 · 호두 · 배경으로 빠진 칸이 있다.</sub>
</p>

**3D 인식과 파지 보정 (발표 자료)**

<p align="center">
  <img src="docs/assets/presentation/perception-pipeline.jpg" alt="인식 파이프라인: 컬러와 깊이 영상에서 베이스 좌표와 파지 각까지" width="820"><br>
  <sub>인식 파이프라인 (발표 자료). 컬러 영상은 YOLOv8-OBB 와 중복 제거를 거치고, 깊이 영상은 핀홀 역투영을 거쳐 Hand-Eye 변환에서 만난다. 출력은 베이스 좌표와 파지 각이다.</sub>
</p>

| 항목 | 내용 |
|---|---|
| 깊이 | 회전 박스의 폭과 높이를 0.7배로 줄인 안쪽에서 유효 픽셀의 중앙값을 쓴다. 견과류의 크기와 모양이 제각각이라 생기는 깊이 누락과 이상값의 영향을 줄이기 위해서다. 유효 범위는 50 ~ 1500 mm |
| 파지 위치와 각 | 회전 박스의 중심을 목표로 하고, 그리퍼가 짧은 축을 가로질러 잡도록 각을 맞춘다. 폭이 높이 이상이면 θ + 90°, 아니면 θ 를 쓰고 범위는 −90° ~ +90° 로 제한한다 |
| 종류별 파지 보정 | 아몬드 y −1.0 · z −2.5, 캐슈넛 y −0.5 · z −2.0, 피스타치오 y −0.5 · z −2.0, 호두 y −1.0 · z −2.0 (mm, [`pick_offsets.yaml`](cobot_config/config/pick_offsets.yaml)) |
| 같은 종류를 가르는 최소 거리 | 아몬드 · 캐슈넛 · 피스타치오 20 px, 호두 30 px ([`dedup_thresholds.yaml`](cobot_config/config/dedup_thresholds.yaml)) |

**Pick 검증과 보충 (발표 자료)** — 그리퍼의 파지 감지 신호는 집는 순간에 물체가 있었다는 뜻일 뿐이다. 옮기다 떨어뜨리면 컨베이어에 닿지 않았는데도 성공으로 남는다. 그래서 집을 때의 결과와 실제로 옮겨진 결과를 따로 확인한다.

1. 사이클을 시작할 때 작업판 위의 견과류 개수를 센다.
2. 주문 수량만큼 집은 뒤 개수를 다시 센다.
3. 실제 이동량 = 처음 개수 − 나중 개수, 부족분 = 주문 개수 − 실제 이동량.
4. 부족분이 있으면 같은 집기 루프를 다시 돈다.
5. 부족분이 0 이 되거나 다섯 라운드에 이르면 끝낸다.

<p align="center">
  <img src="docs/assets/presentation/verification-flow.jpg" alt="집기 후 재탐지와 개수 비교, 재시도 정책으로 이어지는 순서도" width="820"><br>
  <sub>집은 뒤 전체를 다시 탐지해 목표 종류의 개수가 줄었는지 본다. 줄지 않았으면 재시도 정책으로 넘어간다. (발표 자료)</sub>
</p>

<a name="cluster-push"></a>

**군집 판정과 밀어서 분리 (발표 자료)** — 붙어 있는 견과류는 그리퍼 손가락이 옆 알을 건드려 실패하기 쉽다. 대상 T 와 가장 가까운 이웃 N 의 회전 박스 사이 간격을 구해 군집인지 판정하고, 군집이면 그리퍼를 닫은 채 밀어 떼어 놓는다.

| 단계 | 계산 |
|---|---|
| 중심 거리와 방향 | $`d = \lVert N - T \rVert`$, $`u = (N - T) / d`$ |
| 박스의 투영 반폭 | $`r_i(u) = \tfrac{L_i}{2}\lvert \cos\psi_i\,u_x + \sin\psi_i\,u_y \rvert + \tfrac{S_i}{2}\lvert -\sin\psi_i\,u_x + \cos\psi_i\,u_y \rvert`$ |
| 간격과 판정 | $`gap = d - r_T(u) - r_N(u)`$, $`gap \lt \tau`$ 이면 군집 |
| 진입 후보 | 연결선에 수직인 $`a = (-u_y,\ u_x)`$ 로 $`P_A = T + c\,a`$, $`P_B = T - c\,a`$ |
| 진입점 선택 | 다른 박스 안에 들어가지 않는 후보를 고른다. 둘 다 안전하면 y 가 큰 쪽을 쓰고, 둘 다 막히면 밀기를 포기하고 일반 집기로 넘어간다 |
| 밀기 종료점 | $`E = T - k\,(P^{\ast} - T)`$. 진입점 $`P^{\ast}`$, 대상 $`T`$, 종료점 $`E`$ 는 한 직선 위에 있다 |

L 과 S 는 박스의 긴 변과 짧은 변, ψ 는 박스의 각도다. 운영 값은 τ = 10 mm, c = 25 mm, k = 1.5 다([`task_manager.yaml`](cobot_task_manager/config/task_manager.yaml)). 밀고 나면 홈으로 돌아가 다시 관측하고, 군집이 남아 있으면 같은 절차를 되풀이한다.

<table>
  <tr>
    <td width="50%" align="center"><img src="docs/assets/presentation/cluster-gap.jpg" alt="두 회전 박스 사이의 간격을 구하는 그림"><br><sub>두 회전 박스의 간격. 중심을 잇는 방향으로 각 박스를 투영한 반폭을 중심 거리에서 뺀다. (발표 자료)</sub></td>
    <td width="50%" align="center"><img src="docs/assets/presentation/cluster-entry-point.jpg" alt="이웃 견과류를 피해 진입점을 고르는 그림"><br><sub>진입점. 이웃이 막고 있는 쪽을 피해 연결선에 수직인 방향에서 내려간다. (발표 자료)</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/assets/presentation/cluster-push-path.jpg" alt="진입점에서 대상을 지나 종료점까지 이어지는 직선 밀기 경로" width="300"><br><sub>밀기 경로. 진입점 P* 에서 대상 T 를 지나 종료점 E 까지 직선으로 민다. (발표 자료)</sub></td>
    <td align="center"><img src="docs/assets/presentation/cluster-push-scene.jpg" alt="군집 분산 시연 영상의 한 장면"><br><sub>군집 분산 시연 영상의 한 장면. (발표 자료)</sub></td>
  </tr>
</table>

**음성 대화와 웹 화면 (발표 자료)**

| 항목 | 내용 |
|---|---|
| 맞춤 추천 | gpt-4o 가 직업에 맞는 견과류를 고르고(예: 개발자는 눈 건강, 운동선수는 근육), 대화에서 읽은 포만감으로 양을 정한다. 키워드를 맞춰 보는 대신 발화 전체의 뜻을 분석한다 |
| 예외 처리 | 직업을 끝내 알아듣지 못하면 4종 중 무작위 2종으로, 포만감을 알아듣지 못하면 보통 양으로 진행한다 |
| 상태 공유 | 로봇이 지금 어느 단계에 있는지를 화면에 바로 보여 준다 |
| 적응형 테마 | 지금 집는 견과류 종류에 따라 화면의 색이 바뀐다 |
| 화면과 음성의 역할 | 화면에는 핵심 정보만 짧게 두고, 추천 이유와 자세한 설명은 음성(TTS)으로 전한다 |

<p align="center">
  <img src="docs/assets/presentation/web-ui-idle-and-working.jpg" alt="웹 화면 두 장: 대기 중과 로봇 동작 중" width="820"><br>
  <sub>웹 화면 (발표 자료). 왼쪽은 호출어를 기다리는 대기 화면, 오른쪽은 로봇 동작 중 화면으로 주문 문장과 추천 조합, 지금 집는 견과류가 나온다.</sub>
</p>

<p align="center">
  <img src="docs/assets/presentation/web-ui-nut-themes.jpg" alt="견과류 종류에 따라 색이 바뀌는 웹 화면 네 장" width="720"><br>
  <sub>견과류 종류별 화면 (발표 자료). 지금 집는 종류에 따라 3D 지형과 배경의 색이 바뀐다.</sub>
</p>

**컨베이어 (발표 자료)**

<table>
  <tr>
    <td width="62%" align="center"><img src="docs/assets/presentation/conveyor-wiring.jpg" alt="Arduino UNO, 마이크로스텝 드라이버, 스텝모터, 전원의 배선도"><br><sub>배선도. Arduino UNO 가 마이크로스텝 드라이버를 거쳐 스텝모터를 돌린다. (발표 자료)</sub></td>
    <td width="38%" align="center"><img src="docs/assets/presentation/conveyor-belt.jpg" alt="견과류가 올라간 컨베이어 벨트"><br><sub>견과류를 싣고 가는 컨베이어. (발표 자료)</sub></td>
  </tr>
</table>

## 6. 주요 설계 결정

| 결정 | 버린 대안 | 얻은 것 | 치른 대가 |
|---|---|---|---|
| 인식을 **요청-응답**으로 | 상시 스트림 + 최신 값 사용 | 영상·깊이·자세가 같은 정지 시점 | 요청당 지연, 상시 시각화 없음 |
| 주문은 **DB**, ROS 는 시작 신호만 | 주문을 ROS 메시지로 전달 | 화면과 로봇이 같은 주문을 봄, 중복 방지 | 주문 수신이 클라우드에 의존 |
| 로봇 동작은 **액션 하나** | 동작마다 인터페이스 | 인터페이스 변경 없이 밀기 추가 | 예약어에 따라 필드 뜻이 달라짐 |
| 완료는 **개수 관측**으로 판정 | 그리퍼 신호만 신뢰 | 추가 센서 없이 낙하 보정 | 개수만 비교하는 한계 |
| 컨베이어는 **토픽 에지**로 구동 | 작업 관리자가 직접 호출 | 컨베이어 없이도 전체 동작 | 시간 기반 개루프 |
| 기록 실패는 **동작을 막지 않음** | 실패 시 중단·재시도 | 네트워크 문제로 멈추지 않음 | 누락을 알기 어려움 |
| 검출은 **회전 박스(OBB)** 로 | 축 정렬 박스 + 각도 후처리 | 모델이 파지 방향을 직접 출력, 붙은 물체를 따로 인식 | 라벨링 비용, 일부 증강 불가 |
| 운영 모델은 **nano** | 더 큰 small 모델 | 작은 가중치, 짧은 학습 시간 | 박스 정밀도는 small 보다 조금 낮음 |
| 신뢰도 임계값은 **보수적으로** | 스윕 최적값 사용 | 오검출로 잘못 집는 일을 줄임 | 놓치는 검출이 늘 수 있음 |

아래 세 건은 발표 자료의 모델 선택 과정에서 옮겼다. 열두 건의 결정 기록(맥락·대안·결과)은 [02-architecture.md §8](docs/report/02-architecture.md#8-설계-결정-기록) 에 있다.

## 7. 문제 해결 사례

| 증상 | 근본 원인 | 조치 |
|---|---|---|
| 홈 복귀가 **두 번째 호출부터** 10초 타임아웃 | 로봇 SDK 가 콜백 안에서 실행기를 다시 돌리는 중첩 구조 | 서비스를 별도 실행기의 보조 노드로 이동 |
| 2\~3번째 픽이 **50\~100 mm** 빗나감 | 이동 중 프레임에 정지 후 자세를 곱함 | 픽 사이 대기 → 이후 인식을 요청-응답으로 재설계 |
| 카메라 프레임 **0 Hz** | CycloneDDS 에서 신뢰성 QoS 불일치 + 2.7 MB 메시지 | RELIABLE · KEEP_LAST(1) 로 구독 |
| 자세 조회에 **2초** | polling 하는 핸들러가 실행기 스레드를 모두 점유 | 스레드 2 → 4, 타임아웃을 계층으로 |
| 붙은 **아몬드 두 알이 하나로** 검출 | 크기와 무관한 단일 중복 제거 임계값 | 종류별 임계값을 공유 설정으로 |
| 로봇이 움직이기 전에 화면이 **완료** | 접수 응답을 완료로 해석 | 완료를 별도 신호(DB 실시간)로 분리 |
| 1차 모델이 **캐슈넛을 다른 종류나 배경으로** 혼동 | 캐슈넛이 다른 종류와 섞인 장면이 부족 | 캐슈넛 비중을 높인 혼합 장면을 추가 촬영, 이후 회전 박스 모델로 전환 |

열두 건 전체와 되풀이된 패턴은 [07-troubleshooting.md](docs/report/07-troubleshooting.md) 에 있다.

<p align="center">
  <img src="docs/assets/presentation/detection-overlap-error.jpg" alt="붙어 있는 견과류 주변에 박스가 겹쳐 나온 검출 화면" width="420"><br>
  <sub>발표 자료의 오류 화면. 붙어 있는 견과류 주변에 신뢰도가 낮은 박스가 겹쳐 나온다. 운영에서는 신뢰도 임계값을 0.75 로 두고 종류별 거리로 중복을 정리한다.</sub>
</p>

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

**발표에서 보인 것**

| 항목 | 내용 |
|---|---|
| 종류별 집기 | 4종 모두 Pick & Place 에 성공한 장면을 보였다([4. 동작 흐름](#4-동작-흐름)의 모음 영상) |
| 예외 처리 | 모자란 만큼 다시 집는 보충 이동과, 붙은 견과류를 밀어 떼는 군집 분산을 실기 영상으로 보였다 |
| 안전 영역 | RoboDK 에 로봇과 작업대 CAD 를 올려 안전 영역을 잡았다. 스테이션에는 작업판 중앙과 네 모서리의 Pick & Place 프로그램과 위험 구역이 들어 있다 |
| 최종 시연 | [시연 영상 (YouTube)](https://youtu.be/r4ntO0uRgcE) |

<table>
  <tr>
    <td width="50%" align="center"><img src="docs/assets/presentation/refill-pick.jpg" alt="보충 이동 시연 영상의 한 장면"><br><sub>보충 이동 시연 영상의 한 장면. (발표 자료)</sub></td>
    <td width="50%" align="center"><img src="docs/assets/presentation/robodk-safety-zone.jpg" alt="RoboDK 에 올린 로봇, 작업대, 위험 구역"><br><sub>RoboDK 로 본 안전 영역. 붉은 상자가 위험 구역이다. (발표 자료)</sub></td>
  </tr>
</table>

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

발표 자료의 역할 분담에서 본인이 주도한 영역은 로봇 모션 프로그래밍, 노드 아키텍처, AI 비전 모델링과 학습, STT 엔지니어링, DevOps(Git · Docker 관리)다.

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
│   │   └── presentation/     # 발표 자료에서 가져온 그림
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

### 발표와 시연

| 자료 | 내용 |
|---|---|
| [시연 영상 (YouTube)](https://youtu.be/r4ntO0uRgcE) | 프로젝트 시연 영상 |
| [`docs/assets/presentation/`](docs/assets/presentation/) | 프로젝트 발표 자료에서 가져온 구성도, 화면, 그래프, 시연 장면 |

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
| 발표에서 꼽은 개선점 | 재고 추적을 재고 부족 알림 같은 실제 기능으로 잇기 · 종류별 고정 보정값 대신 종류와 크기에 따라 달라지는 보정 함수 · 웹의 3D 지형에 견과류 좌표와 깊이를 실시간으로 표시 · 노드를 여러 Docker 컨테이너로 나눠 실행 · 더 많은 데이터와 더 큰 모델로 학습 |

알려진 이슈 32건과 단계별 로드맵은 [08-retrospective.md](docs/report/08-retrospective.md) 에 있다.

---

`_archive_cleanup/` 과 `docs/_archive/` 는 이력 보존용이며 빌드·실행 대상이 아니다. 사유는 [cleanup_deletion_proposal.md](docs/cleanup_deletion_proposal.md) 참조.
