# nuts_data_recording — TCP 좌표가 붙은 이미지 수집 도구

[← 메인 README](../README.md) · [프로덕트 보고서](../docs/report/README.md)

> 로봇 손목 카메라의 화면을 보면서 키 한 번으로 **현재 프레임과 그 순간의 로봇 TCP 자세를 함께 저장**하는 개발용 도구다.
> 운영 파이프라인(launch, 서비스, 액션)에는 포함되지 않는다. 프로젝트 초기(2026-04-30 ~ 05-03)에 데이터 수집을 위해 만들어졌다.

---

## 1. 한눈에 보기

| 항목 | 내용 |
|---|---|
| 역할 | 카메라 프레임 + TCP 자세(`posx`) 쌍을 디스크에 기록 |
| 입력 | V4L2 카메라 장치(`cv2.VideoCapture`), Doosan `get_current_posx()` |
| 출력 | `data/<타임스탬프>_<x>_<y>_<z>.jpg`, `data/calibrate_data.json` |
| 로봇 동작 | **없음.** 자세를 읽기만 한다. 로봇은 사용자가 직접(티치 펜던트·핸드 가이딩) 움직인다 |
| 실행 파일 | `data_recording` (`ros2 run nuts_data_recording data_recording`) |
| 전제 | Doosan 드라이버(`dsr_bringup2`)가 `dsr01` 네임스페이스로 실행 중 |
| 구현 | 단일 파일 109줄 — [nuts_data_recording/data_recording.py](nuts_data_recording/data_recording.py) |

## 2. 디렉토리 구성

| 경로 | 역할 |
|---|---|
| [nuts_data_recording/data_recording.py](nuts_data_recording/data_recording.py) | 미리보기 루프, 캡처, JSON 기록 |
| [data/calibrate_data.json](data/calibrate_data.json) | 커밋된 예시 기록 1건(자세 1개) |
| [setup.py](setup.py), [package.xml](package.xml) | `ament_python` 패키지 정의. 실행 의존성(`rclpy`, OpenCV, Doosan `DSR_ROBOT2`)은 선언되어 있지 않다 |

## 3. 동작 원리

```mermaid
flowchart TD
    A["rclpy 초기화<br/>노드 nuts_data_recording_node, 네임스페이스 dsr01"] --> B["DR_init 에 로봇 ID, 모델, 노드 바인딩"]
    B --> C["set_tool, set_tcp 호출"]
    C --> D["cv2.VideoCapture 로 카메라 열기"]
    D --> E["프레임 읽기 + 저장 장수 오버레이 표시"]
    E --> F{"q 키 입력"}
    F -->|아니오| E
    F -->|예| G["get_current_posx 로 TCP 6값 조회"]
    G --> H["프레임을 JPG 로 저장<br/>파일명에 시각과 x, y, z 포함"]
    H --> I["calibrate_data.json 전체를 다시 기록"]
    I --> E
```

| 단계 | 내용 | 코드 |
|---|---|---|
| 초기화 | `DR_init.__dsr__id/model/node` 설정 후 `DSR_ROBOT2` import | [L9-L32](nuts_data_recording/data_recording.py#L9-L32) |
| 툴 설정 | `set_tool("Tool Weight_2FG")`, `set_tcp("2FG_TCP")` — 컨트롤러에 같은 이름으로 등록되어 있어야 한다 | [L35-L36](nuts_data_recording/data_recording.py#L35-L36) |
| 카메라 | `DEVICE_NUMBER = 4` 로 V4L2 장치를 직접 연다. ROS 토픽(RealSense 드라이버)을 쓰지 않는다 | [L12](nuts_data_recording/data_recording.py#L12), [L46](nuts_data_recording/data_recording.py#L46) |
| 캡처 | 미리보기 창에서 `q` → `get_current_posx()[0]`(x, y, z, rx, ry, rz) 조회 → JPG 저장 | [L84-L90](nuts_data_recording/data_recording.py#L84-L90) |
| 기록 | `{"poses": [[6값], ...], "file_name": ["...jpg", ...]}` 를 캡처마다 통째로 덮어쓴다 | [L92-L98](nuts_data_recording/data_recording.py#L92-L98) |
| 종료 | `Ctrl+C` | [L100](nuts_data_recording/data_recording.py#L100) |

저장 위치는 실행 중인 모듈 파일 기준 `../data` 다. 소스 트리에서 직접 실행하거나 `--symlink-install` 로 빌드했을 때만 이 패키지의 `data/` 에 저장된다.

## 4. 다른 구성요소와의 관계

코드로 확인되는 범위만 적는다.

| 대상 | 관계 | 근거 |
|---|---|---|
| YOLO 학습 데이터 | 학습 이미지 파일명이 이 도구의 저장 규칙(`<YYYYMMDD_HHMMSS>_<x>_<y>_<z>`)과 같은 형태다. 학습 이미지 해상도(640×480)도 장치를 기본 설정으로 연 경우와 맞는다 | [experiments/cobot_OD_obb_nano/dataset_stats.json](../experiments/cobot_OD_obb_nano/dataset_stats.json) 의 파일명 목록 → [experiments README](../experiments/README.md) |
| hand-eye 캘리브레이션 | 출력 파일명이 `calibrate_data.json` 이고 패키지 설명이 "Data recording package for nuts calibration" 이다. 이미지와 TCP 자세를 짝지어 기록하는 형식은 eye-in-hand 캘리브레이션의 입력 형태와 같다 | [package.xml](package.xml) |
| `T_gripper2camera.npy` | 운영에 쓰는 hand-eye 행렬. **이 JSON 을 읽어 행렬을 계산하는 코드는 리포지토리에 없다.** 행렬이 어떤 데이터로 계산됐는지도 기록되어 있지 않다 | 리포지토리 전체에서 `calibrate_data` 를 참조하는 곳은 이 도구뿐 → [cobot_perception README](../cobot_perception/README.md) |

## 5. 실행 방법

```bash
# 1) Doosan 드라이버 기동 (실기)
ros2 launch dsr_bringup2 dsr_bringup2_rviz.launch.py mode:=real host:=<로봇 IP> model:=m0609

# 2) 카메라 장치 번호 확인 후 DEVICE_NUMBER 수정
v4l2-ctl --list-devices

# 3) 실행
colcon build --packages-select nuts_data_recording --symlink-install
source install/setup.bash
ros2 run nuts_data_recording data_recording
```

미리보기 창에 포커스를 둔 상태에서 `q` 로 캡처한다. RealSense ROS 드라이버가 같은 카메라를 점유하고 있으면 장치를 열 수 없으므로 동시에 띄우지 않는다.

## 6. 테스트

단위 테스트 없음. 하드웨어(로봇 드라이버 + 카메라)가 있어야만 실행된다.

## 7. 알려진 한계와 개선 방향

| # | 한계 | 근거 | 개선 방향 |
|---|---|---|---|
| 1 | **재실행하면 `calibrate_data.json` 이 초기화된다.** 기록 목록이 빈 상태로 시작해 첫 캡처에서 파일을 덮어쓴다. 이전 세션의 이미지는 남지만 자세 기록은 사라진다 | [L53-L55](nuts_data_recording/data_recording.py#L53-L55), [L97-L98](nuts_data_recording/data_recording.py#L97-L98) | 기존 JSON 을 읽어 이어 쓰기 |
| 2 | 카메라 장치 번호가 소스에 하드코딩되어 PC 마다 고쳐야 한다 | [L12](nuts_data_recording/data_recording.py#L12) | 실행 인자 또는 ROS 파라미터 |
| 3 | 캡처 키가 `q` 다(관례상 종료 키). 종료는 `Ctrl+C` 뿐이다 | [L84](nuts_data_recording/data_recording.py#L84) | 캡처 `s` / 종료 `q` |
| 4 | 운영 인식 경로와 카메라 입력이 다르다. 이 도구는 V4L2 기본 해상도, 운영은 RealSense 드라이버의 1280×720 컬러다 | [cobot_bringup/launch/perception.launch.py](../cobot_bringup/launch/perception.launch.py) | RealSense 토픽을 구독해 운영과 같은 프레임 수집 |
| 5 | 파일명에는 x, y, z 만 들어간다. 회전(rx, ry, rz)은 JSON 에만 있다 | [L87](nuts_data_recording/data_recording.py#L87) | — |
| 6 | 커밋된 `calibrate_data.json` 이 가리키는 이미지는 리포지토리에 없다(`d531c6e` 에서 삭제). 파일명 형식도 현재 코드(타임스탬프 접두)와 다르다 | [data/calibrate_data.json](data/calibrate_data.json) | 예시 데이터 갱신 또는 제거 |
| 7 | `VELOCITY`, `ACC` 상수가 선언만 되고 쓰이지 않는다. `package.xml` 에 실행 의존성이 없다 | [L11](nuts_data_recording/data_recording.py#L11) | 정리 |
| 8 | 팀 문서 [docs/03_run_manual.md](../docs/03_run_manual.md) 는 이 패키지에 `COLCON_IGNORE` 가 있다고 적고 있으나 실제로는 없다. `colcon build` 대상에 포함된다 | 디렉토리 목록 | 문서 정정 |

## 8. 이력과 관련 문서

| 날짜 | 커밋 | 변경 |
|---|---|---|
| 2026-04-30 | `7e0efe4` | 프로젝트 골격과 함께 추가 |
| 2026-05-03 | `d531c6e` | 파일명에 타임스탬프 접두 추가, 예시 이미지 삭제 |
| 2026-05-07 | `da39a73` | `setup.py`, `package.xml` 메타데이터 정리 |

- [experiments README](../experiments/README.md) — 수집한 이미지로 학습한 모델
- [cobot_perception README](../cobot_perception/README.md) — hand-eye 행렬을 사용하는 변환 파이프라인
- [docs/cleanup_deletion_proposal.md](../docs/cleanup_deletion_proposal.md) — 이 패키지의 유지/제거 판단(팀 작성, Tier C)
- [02-architecture.md](../docs/report/02-architecture.md) · [08-retrospective.md](../docs/report/08-retrospective.md)
