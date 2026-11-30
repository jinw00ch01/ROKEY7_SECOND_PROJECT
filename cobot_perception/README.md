# cobot_perception — 트리거 기반 3D 인식 파이프라인

[← 메인 README](../README.md) · [프로덕트 보고서](../docs/report/README.md)

> "지금 작업대에 무엇이, 로봇 좌표계의 어디에, 어느 방향으로 놓여 있는가"에 답하는 패키지다.
> 서비스 한 번 호출(`/perception/detect_once`)에 컬러 프레임 캡처 → YOLOv8-OBB 추론 → 다중 프레임 융합 → 깊이 조회 → 카메라→로봇 베이스 좌표 변환 → 파지 각도 계산까지 한 노드 안에서 끝낸다.

---

## 1. 한눈에 보기

| 항목 | 내용 |
|---|---|
| 역할 | 2D 검출 결과를 로봇이 바로 쓸 수 있는 3D 파지 후보(`base_xyz`, `grasp_yaw`, 실측 크기 mm)로 변환 |
| 호출 방식 | **요청-응답(서비스)**. 호출되지 않으면 추론하지 않는다 |
| 입력 | RealSense 컬러 / 정렬된 깊이 / 카메라 내부 파라미터, 로봇 TCP 자세, hand-eye 행렬(`T_gripper2camera.npy`) |
| 출력 | `cobot_msgs/DetectedObjectArray` (서비스 응답) |
| 호출자 | [cobot_task_manager](../cobot_task_manager/README.md) (운영), [scripts/pick_one.py · pick_all.py](../scripts/README.md) (수동 시험) |
| 책임 경계 | **하지 않는 일**: 작업 영역 필터링, 대상 선택, 클래스별 파지 오프셋 → 모두 task manager 책임. 로봇 이동 → [cobot_robot_control](../cobot_robot_control/README.md) |
| 실행 파일 | `perception_transform_node`(실기), `mock_perception_node`(하드웨어 없는 시험) |

```mermaid
flowchart LR
    RS["RealSense<br/>color 1280x720<br/>depth 848x480 정렬"] -->|"Image, CameraInfo"| PT
    RC["robot_control_node"] -->|"/robot/get_current_pose"| PT
    NPY["T_gripper2camera.npy<br/>hand-eye 4x4"] --> PT
    OD["cobot_object_detection<br/>추론 및 융합 라이브러리"] -->|import| PT
    PT["perception_transform_node"] -->|"/perception/detect_once 응답<br/>DetectedObjectArray"| TM["task_manager_node"]
```

---

## 2. 디렉토리 구성

| 경로 | 줄 수 | 역할 |
|---|---:|---|
| [cobot_perception/perception_transform_node.py](cobot_perception/perception_transform_node.py) | 466 | 서비스 서버. 캡처·추론·변환 전 과정을 조율 |
| [cobot_perception/depth_filter.py](cobot_perception/depth_filter.py) | 128 | OBB 내부 깊이 중앙값(`median_inside_obb`), 단일 픽셀 조회(`depth_at_pixel`, 현재 미사용) |
| [cobot_perception/handeye_transform.py](cobot_perception/handeye_transform.py) | 53 | TCP → 4×4 행렬, 변환 체인 합성, 점 변환 |
| [cobot_perception/grasp_pose_generator.py](cobot_perception/grasp_pose_generator.py) | 29 | OBB 각도 → 그리퍼 yaw |
| [cobot_perception/mock_perception_node.py](cobot_perception/mock_perception_node.py) | 150 | 고정된 8개 견과류 장면을 돌려주는 가짜 인식 노드 |
| [config/perception.yaml](config/perception.yaml) | 52 | 운영 파라미터 |
| [launch/perception.launch.py](launch/perception.launch.py) | 30 | 노드 단독 launch (RealSense 미포함) |
| [resource/T_gripper2camera.npy](resource/T_gripper2camera.npy) | — | hand-eye 캘리브레이션 결과(4×4, mm) |

RealSense 까지 함께 띄우는 launch 는 [cobot_bringup/launch/perception.launch.py](../cobot_bringup/launch/perception.launch.py) 다 → [cobot_bringup README](../cobot_bringup/README.md).

---

## 3. 외부 인터페이스

### 3.1 서비스

| 이름 | 타입 | 방향 | 설명 |
|---|---|---|---|
| `/perception/detect_once` | `cobot_msgs/srv/DetectOnce` | 서버 | 요청 필드 없음. 응답 `objects`, `success`, `message` |
| `/robot/get_current_pose` | `cobot_msgs/srv/GetCurrentPose` | 클라이언트 | `tcp_source: service` 일 때 현재 TCP(mm, ZYZ deg) 조회 |

응답 `message` 로 실패 원인을 구분할 수 있다.

| `success` | `message` | 의미 |
|---|---|---|
| `false` | `no camera_info received yet` | 카메라 내부 파라미터 미수신 |
| `false` | `no fresh color frames within capture_timeout_sec` | 트리거 이후 새 프레임을 1장도 못 받음 |
| `false` | `no depth frame received yet` | 깊이 프레임 미수신 |
| `false` | `tcp source error: ...` | TCP 서비스 미가용·타임아웃·실패 응답 |
| `true` | `transformed K/N detections` | 융합된 N개 중 K개가 3D 변환 성공 |

검출이 0건이어도 `success=true` 다(`transformed 0/0 detections`). 깊이를 얻지 못한 객체는 버리지 않고 `transform_valid=false` 로 응답에 포함한다([perception_transform_node.py#L412-L415](cobot_perception/perception_transform_node.py#L412-L415)). 호출자는 반드시 `transform_valid` 를 확인해야 한다.

### 3.2 구독 토픽

| 토픽 | 타입 | QoS | 용도 |
|---|---|---|---|
| `/camera/camera/color/image_raw` | `sensor_msgs/Image` | RELIABLE, KEEP_LAST 1 | 추론 입력. 최신 1장을 원본 메시지째 보관 |
| `/camera/camera/aligned_depth_to_color/image_raw` | `sensor_msgs/Image` | RELIABLE, KEEP_LAST 1 | 컬러에 정렬된 깊이(uint16, mm) |
| `/camera/camera/color/camera_info` | `sensor_msgs/CameraInfo` | 기본(depth 10) | fx, fy, ppx, ppy |

### 3.3 응답 메시지에서 이 노드가 채우는 필드

| 필드 | 단위 | 산출 방법 |
|---|---|---|
| `class_name`, `confidence`, `cx`, `cy`, `width`, `height`, `theta` | px, rad | YOLO-OBB 융합 결과 |
| `camera_xyz` | mm | 핀홀 역투영 |
| `base_xyz` | mm | hand-eye 변환 + z 보정 |
| `grasp_yaw` | rad, `[-π/2, π/2)` | OBB 긴 축에 수직 |
| `short_axis_mm`, `long_axis_mm` | mm | 픽셀 크기 × 깊이 ÷ 평균 초점거리 |
| `transform_valid` | bool | 깊이 유효 여부 |

메시지 정의는 [cobot_msgs README](../cobot_msgs/README.md) 참조.

### 3.4 파라미터

| 파라미터 | 코드 기본값 | YAML 값 | 설명 |
|---|---|---|---|
| `gripper2camera_npy` | `""` | 소스 트리의 `resource/T_gripper2camera.npy` | **필수**. 비어 있으면 기동 시 `RuntimeError` |
| `min_depth_camera_mm` / `max_depth_camera_mm` | 50 / 1500 | 50 / 1500 | 유효 깊이 범위 |
| `depth_offset_mm` | −5.0 | **−35.0** | 베이스 z 에 더하는 보정값 |
| `min_depth_base_mm` | 2.0 | 2.0 | 베이스 z 하한(테이블 아래로 내려가지 않게) |
| `tcp_source` | `fixed` | **`service`** | `fixed` 또는 `service` |
| `fixed_tcp_xyz_mm` / `fixed_tcp_zyz_deg` | `[400,0,400]` / `[0,180,0]` | 동일 | `fixed` 모드용 고정 TCP |
| `tcp_service_name` | `/robot/get_current_pose` | 동일 | |
| `tcp_service_timeout_sec` | 5.0 | 5.0 | 서비스 대기 + 응답 대기 각각의 한도 |
| `model_path` | `""` | `""` | 빈 값이면 리졸버 자동 탐색 |
| `class_names` | 4종 | 4종 | |
| `imgsz` | 800 | 800 | |
| `conf_threshold` | 0.40 | **0.75** | |
| `iou_threshold` | 0.50 | 0.50 | |
| `device` | `""` | **`cuda:0`** | |
| `multi_frame_window_sec` | 0.5 | 0.5 | 융합 버퍼 시간 폭 |
| `dedup_thresholds_path` | `""` | `""` | 클래스별 중복 판정 임계값 YAML 재정의 |
| `cluster_distance_threshold_px` | 30.0 | 30.0 | YAML 에 없는 클래스용 fallback |
| `num_capture_frames` | 5 | 5 | 트리거 후 수집할 프레임 수 |
| `capture_timeout_sec` | 2.0 | 2.0 | 수집 한도 |
| `color_topic` / `depth_topic` / `camera_info_topic` | §3.2 | 동일 | |
| `service_name` | `/perception/detect_once` | 동일 | |

굵게 표시한 네 항목은 **코드 기본값과 운영값이 다르다.** 파라미터 파일 없이 `ros2 run` 으로 띄우면 다른 동작을 한다(§9-3).

---

## 4. 동작 원리

### 4.1 전체 시퀀스

```mermaid
sequenceDiagram
    participant TM as task_manager
    participant PT as perception_transform_node
    participant CAM as RealSense
    participant RC as robot_control_node

    TM->>PT: detect_once 요청
    Note over PT: 1. 트리거 시각 기록
    loop 새 프레임 5장 또는 2초
        CAM-->>PT: color 프레임
        Note over PT: 2. stamp가 트리거보다 뒤인 프레임만 채택
        Note over PT: 3. YOLO-OBB 추론 후 버퍼에 적재
    end
    Note over PT: 4. 다중 프레임 융합
    CAM-->>PT: 최신 정렬 깊이
    PT->>RC: get_current_pose
    RC-->>PT: TCP xyz mm, zyz deg
    Note over PT: 5. OBB 내부 깊이 중앙값
    Note over PT: 6. 핀홀 역투영 → camera_xyz
    Note over PT: 7. hand-eye 변환 → base_xyz
    Note over PT: 8. z 보정, 파지 yaw, 실측 크기
    PT-->>TM: DetectedObjectArray
```

### 4.2 단계 1–4: 트리거 캡처와 융합

([perception_transform_node.py#L280-L332](cobot_perception/perception_transform_node.py#L280-L332))

핵심은 한 줄의 가드다.

```python
if stamp <= trigger_tuple:   # 트리거 시점보다 오래된 프레임은 버린다
    continue
```

- **트리거 시각**은 노드 시계(`self.get_clock().now()`)로 찍는다. 컬러 프레임의 `header.stamp` 를 (초, 나노초) 튜플로 비교해 트리거보다 **엄격히 뒤**인 프레임만 채택한다.
- 같은 프레임을 두 번 추론하지 않도록 직전에 처리한 stamp 와 같으면 건너뛴다.
- 프레임마다 `YoloObbDetector.infer()` 를 호출해 호출마다 **새로 만든** `DetectionAggregator` 에 넣는다. 이전 호출의 검출이 섞일 여지가 없다.
- `num_capture_frames`(5)장을 채우거나 `capture_timeout_sec`(2.0 s)가 지나면 종료한다. 1장도 못 모으면 실패를 반환하고, 1~4장만 모였으면 그만큼만으로 융합한다.

융합 규칙(중심·크기는 중앙값, θ 는 주기 π 원형 평균, 신뢰도는 최댓값)과 클래스별 중복 판정 임계값은 [cobot_object_detection README](../cobot_object_detection/README.md) §4.2–4.3 에 정리되어 있다.

### 4.3 단계 5: OBB 내부 깊이 중앙값

([depth_filter.py#L72-L108](cobot_perception/depth_filter.py#L72-L108))

견과류는 작고 둥글어서 중심 한 픽셀의 깊이는 믿기 어렵다(구멍, 가장자리 혼합 픽셀). 그래서 다음 절차를 쓴다.

1. OBB 를 중심 기준 **0.7배로 축소**(`inset_factor`)한다 — 가장자리의 깊이 누락·배경 혼입을 피한다.
2. 축소한 회전 사각형의 외접 박스만 잘라내 마스크 계산 범위를 줄인다.
3. 각 변에 대한 외적 부호가 모두 같은 픽셀을 내부로 판정한다(볼록 다각형 내부 판정). 꼭짓점 순서가 반대여서 내부가 비면 부호를 뒤집어 다시 시도한다([depth_filter.py#L46-L69](cobot_perception/depth_filter.py#L46-L69)).
4. 내부이면서 `50 mm ≤ depth ≤ 1500 mm` 인 픽셀의 **중앙값**을 취한다.
5. 유효 픽셀이 하나도 없으면 `NaN` 을 반환하고, 호출 측은 해당 객체를 `transform_valid=false` 로 표시한다.

정렬된 깊이(`aligned_depth_to_color`)를 쓰므로 컬러 픽셀 좌표를 그대로 깊이 이미지에 적용한다.

### 4.4 단계 6: 핀홀 역투영

([perception_transform_node.py#L417-L422](cobot_perception/perception_transform_node.py#L417-L422))

```
X = (cx − ppx) · Z / fx
Y = (cy − ppy) · Z / fy
Z = 깊이 중앙값 (mm)
```

fx, fy, ppx, ppy 는 `camera_info` 의 K 행렬에서 읽는다. 왜곡 보정은 하지 않는다.

### 4.5 단계 7: hand-eye 변환

([handeye_transform.py](cobot_perception/handeye_transform.py), [perception_transform_node.py#L371-L373](cobot_perception/perception_transform_node.py#L371-L373))

카메라가 그리퍼에 달려 있는 eye-in-hand 구성이다. 카메라 좌표의 점을 베이스 좌표로 옮기려면 두 변환을 이어 붙인다.

```
P_base = T_base←gripper · T_gripper←camera · P_camera
         └─ 현재 TCP ─┘   └─ 캘리브레이션 ─┘
```

| 행렬 | 출처 | 구성 |
|---|---|---|
| `T_base←gripper` | TCP 자세(매 호출마다 조회) | 회전 = `Rotation.from_euler("ZYZ", [rz1, ry, rz2], degrees=True)`, 이동 = TCP xyz(mm). Doosan `posx` 규약 그대로 |
| `T_gripper←camera` | `T_gripper2camera.npy`(기동 시 1회 로드) | 4×4 가 아니면 `ValueError` |

리포지토리에 들어 있는 캘리브레이션 행렬은 회전이 거의 `diag(−1, −1, 1)`(툴 z 축 기준 약 180° 회전), 이동이 약 `[33, 76, −234]` mm 다(파일을 직접 읽어 확인).

TCP 는 컬러 캡처가 끝난 **직후 1회** 조회한다. 서비스 핸들러 안에서 다른 서비스를 호출하므로 `call_async` 후 5 ms 간격으로 future 를 폴링한다([perception_transform_node.py#L257-L276](cobot_perception/perception_transform_node.py#L257-L276)). 핸들러가 블로킹하는 동안 응답 콜백이 처리될 수 있도록 노드는 `ReentrantCallbackGroup` + `MultiThreadedExecutor` 로 실행된다([perception_transform_node.py#L449-L466](cobot_perception/perception_transform_node.py#L449-L466)).

### 4.6 단계 8: z 보정과 하한

```python
bz = max(bz + depth_offset_mm, min_depth_base_mm)     # 운영값: max(bz − 35.0, 2.0)
```

- `depth_offset_mm`: 측정된 윗면 높이에서 실제 파지 높이로 내리는 고정 보정.
- `min_depth_base_mm`: 계산 결과가 테이블 아래로 내려가는 것을 막는 하한.
- 이 값 위에 task manager 가 **클래스별 z 오프셋**(`pick_offsets.yaml`, −2.0 ~ −2.5 mm)을 추가로 더한다. 즉 최종 파지 높이는 두 단계 보정의 합이다 → [cobot_task_manager README](../cobot_task_manager/README.md), [cobot_config README](../cobot_config/README.md).

### 4.7 단계 8: 파지 각도

([grasp_pose_generator.py#L18-L29](cobot_perception/grasp_pose_generator.py#L18-L29))

두 손가락 그리퍼는 물체의 **짧은 축을 가로질러** 닫혀야 안정적으로 잡힌다.

```
width ≥ height  →  yaw = θ + π/2     (긴 축이 width 방향이므로 90° 돌린다)
width <  height  →  yaw = θ
yaw = ((yaw + π/2) mod π) − π/2       →  [−π/2, π/2)
```

정규화 구간이 반 바퀴인 이유는 평행 그리퍼가 180° 대칭이기 때문이다. 손목을 불필요하게 크게 돌리지 않는다. 이 각도가 로봇 툴 회전으로 적용되는 방식은 [cobot_robot_control README](../cobot_robot_control/README.md) 에서 다룬다.

### 4.8 단계 8: 실측 크기

([perception_transform_node.py#L433-L437](cobot_perception/perception_transform_node.py#L433-L437))

```
mm_per_px     = Z / ((fx + fy) / 2)
short_axis_mm = min(width, height) · mm_per_px
long_axis_mm  = max(width, height) · mm_per_px
```

task manager 가 `short_axis_mm` 로 그리퍼 사전 개방 폭을 정하고, 두 값으로 인접 견과류와의 간격(군집 판정)을 계산한다.

### 4.9 mock perception

([mock_perception_node.py](cobot_perception/mock_perception_node.py))

카메라·로봇·GPU 없이 task manager 루프 전체를 돌려 보기 위한 대역(test double)이다.

| 항목 | 값 |
|---|---|
| 장면 | 4종 × 2개 = 8개, 호출마다 **항상 같은 8개**를 반환(집어도 줄지 않는다) |
| 위치 | x 350/400/450/500 mm(클래스별), y ±50 mm, z 63 mm |
| OBB 크기 | 클래스마다 두 개의 면적이 다르다 → 면적 우선 선택 로직 검증용 |
| 고정값 | `cx=320, cy=240, theta=0, short_axis_mm=12, long_axis_mm=18, transform_valid=true` |
| 로그 | `mock cycle #N: 8 objects` — 로그로 인식 호출 횟수를 셀 수 있다 |

z=63 mm 는 task manager 의 작업 영역 z 게이트(40–80 mm)에 맞춘 값이다. 게이트를 바꾸면 mock z 도 함께 바꿔야 모든 후보가 걸러지는 일이 없다([mock_perception_node.py#L68-L84](cobot_perception/mock_perception_node.py#L68-L84)).

---

## 5. 설계 결정과 근거

| # | 결정 | 대안 | 채택 근거 | 대가 |
|---|---|---|---|---|
| D1 | **트리거 기반**: 호출 시점 이후 프레임만 사용 | 상시 스트림 추론 + 최신 결과 캐시(초기 구현) | 캐시된 검출은 로봇이 움직이던 중의 프레임일 수 있는데 변환에는 현재(정지) TCP 를 쓰게 되어 좌표가 틀어진다. 타임스탬프 가드 하나로 "프레임·깊이·TCP 가 같은 정지 구간의 것"을 구조적으로 보장한다 | 호출마다 캡처 + 추론 N회만큼 지연. 실시간 OBB 스트림 소실 |
| D2 | 추론을 perception 노드 안으로 통합 | 검출 노드와 변환 노드 분리 유지 | 두 노드 사이에 큰 이미지 토픽 구독이 하나 줄고, 동기화할 비동기 스트림 수가 줄어든다 | 노드가 GPU·모델 로딩까지 떠안아 기동이 무거워진다 |
| D3 | N=5 프레임 융합 | 단일 프레임 | 한 프레임의 누락·박스 흔들림 완화. 중앙값이라 1~2장의 이상치에 강하다 | 지연 증가(YAML 주석 기준 30 Hz 에서 캡처만 약 165 ms) |
| D4 | OBB 축소 영역의 깊이 **중앙값** | 중심 1픽셀, 평균 | 작은 물체의 가장자리 누락·배경 혼입에 강건 | 볼록한 물체의 "가장 높은 점"이 아닌 대표 높이를 얻는다 → 고정 오프셋으로 보정 |
| D5 | TCP 를 **서비스로 조회** | TF 조회, 토픽 구독 | DSR 드라이버 접근을 `robot_control_node` 한 곳으로 모은다. 호출 시점의 값을 명시적으로 얻는다 | 서비스 왕복 지연. 타임아웃 관리 필요(2 s → 5 s 로 상향) |
| D6 | hand-eye 누락 시 **기동 실패** | 단위 행렬로 대체 | 잘못된 변환으로 로봇이 엉뚱한 곳으로 가는 것보다 뜨지 않는 편이 안전하다 | 캘리브레이션 파일 없이는 실기 노드를 띄울 수 없다(mock 사용) |
| D7 | 깊이 실패 객체를 버리지 않고 `transform_valid=false` 로 반환 | 응답에서 제외 | 호출자가 "검출은 됐지만 3D 를 못 구했다"를 구분할 수 있다(개수 검증에 유용) | 호출자가 플래그 확인을 빠뜨리면 (0,0,0) 좌표를 쓰게 된다 |
| D8 | 구독 QoS RELIABLE | BEST_EFFORT | CycloneDDS 에서 BEST_EFFORT 구독자가 대용량 컬러 프레임을 받지 못했다 | 재전송 지연 가능 |

D1·D2 의 상세한 배경과 증상(두 번째 픽부터 좌표가 한쪽으로 쏠리는 현상)은 팀 보고서 [docs/06_perception_trigger_redesign.md](../docs/06_perception_trigger_redesign.md) 와 [07-troubleshooting.md](../docs/report/07-troubleshooting.md) 에 있다.

---

## 6. 설정값과 튜닝 이력

`git log -- cobot_perception` 으로 확인되는 변경이다.

| 날짜 | 커밋 | 변경 |
|---|---|---|
| 2026-04-30 | `7e0efe4` | 패키지 골격 |
| 2026-05-06 | `a828956` | 최초 구현(스트림 검출 구독 + 변환). `depth_offset_mm: -35.0`, `conf_threshold: 0.75`, `tcp_service_timeout_sec: 2.0` |
| 2026-05-07 | `b6cecd8` | `tcp_source: service` 경로 문서화(음성→로봇 E2E 연결 작업의 일부) |
| 2026-05-07 | `2323b74` | 하드코딩 모델 경로 제거, 리졸버 사용 |
| 2026-05-07 | `2c74e27` | mock 장면 z 180 → 63 mm (task manager z 게이트 축소에 맞춤) |
| 2026-05-08 | `e1eb65a` | `T_gripper2camera.npy` 를 리포지토리에 추가하고 YAML 에 경로 연결 |
| 2026-05-08 | `46691ff` | npy 경로를 실제 워크스페이스 위치로 수정, `device: cuda:0` 고정 |
| 2026-05-09 | `a3d2a8e` | **트리거 기반 재설계**. `num_capture_frames`, `capture_timeout_sec` 추가, TCP 타임아웃 2.0 → 5.0 s |
| 2026-05-12 | `297106b` | 클래스별 중복 판정 임계값 도입 |

관련 조치로, task manager 는 픽 완료 후 다음 인식 전에 `inter_pick_delay_sec`(기본 0.5 s)만큼 기다린다(`9133df1`). 트리거 가드와 목적이 같다 — 로봇이 완전히 멈춘 뒤의 장면만 본다.

---

## 7. 실행·단독 검증 방법

```bash
colcon build --packages-select cobot_msgs cobot_config cobot_object_detection cobot_perception
source install/setup.bash

# (A) 하드웨어 없이 — mock
ros2 run cobot_perception mock_perception_node
ros2 service call /perception/detect_once cobot_msgs/srv/DetectOnce {}

# (B) 카메라만 — 로봇 없이 고정 TCP 로 변환 확인
ros2 launch cobot_bringup perception.launch.py        # RealSense + perception
# 이하 다른 터미널에서
ros2 param set /perception_transform_node tcp_source fixed
ros2 service call /perception/detect_once cobot_msgs/srv/DetectOnce {}

# (C) 실기 — robot_control_node 가 /robot/get_current_pose 를 제공해야 한다
ros2 launch cobot_bringup perception.launch.py
ros2 service call /perception/detect_once cobot_msgs/srv/DetectOnce {}
```

`tcp_source` 는 호출마다 파라미터를 다시 읽으므로 실행 중에 바꿀 수 있다([perception_transform_node.py#L247-L255](cobot_perception/perception_transform_node.py#L247-L255)).

확인 순서:

1. 기동 로그 `Loaded gripper2camera from ...`, `Loading YOLO-OBB model: ... conf=0.75`, `Dedup thresholds (px): {...}`, `Service /perception/detect_once ready (trigger-based)`
2. 응답 `message` 가 `transformed K/N detections` 인지, 실패면 §3.1 표로 원인 분류
3. 같은 장면에서 여러 번 호출해 `base_xyz` 가 흔들리지 않는지
4. 작업대 위 알려진 위치에 물체를 두고 `base_xyz` 를 티치 펜던트 좌표와 비교

OBB 를 눈으로 보려면 [scripts/yolo_rqt_view.py](../scripts/README.md) 를 쓴다(운영 노드와 독립).

---

## 8. 테스트

**이 패키지에는 단위 테스트가 없다.** `test/` 디렉토리가 존재하지 않는다(`setup.py` 에 `tests_require=['pytest']` 선언만 있음).

검증은 다음에 의존한다.

| 수단 | 범위 |
|---|---|
| `mock_perception_node` + mock 로봇 | task manager 루프(대상 선택, 재시도, 검증 라운드)의 통합 동작 |
| 실기 서비스 호출 | 변환 정확도, 지연 |
| [docs/06](../docs/06_perception_trigger_redesign.md) §6 의 팀 기록 | 같은 장면 10회 호출 시 좌표 안정성, 지연(기록 당시 환경 기준 — 본 문서에서 재측정하지 않았다) |

순수 함수라 ROS 없이 바로 테스트를 붙일 수 있는 대상: `median_inside_obb`(합성 깊이 배열), `yaw_from_obb`(경계 각도), `tcp_to_base2gripper` / `transform_camera_to_base`(알려진 자세). 전체 시험 현황은 [06-testing.md](../docs/report/06-testing.md) 참조.

---

## 9. 알려진 한계와 개선 방향

| # | 한계 | 근거 | 개선 방향 |
|---|---|---|---|
| 1 | **깊이는 타임스탬프로 고르지 않는다.** 컬러는 트리거 이후 프레임만 쓰지만 깊이는 "수집 종료 시점의 최신 프레임"이다 | [perception_transform_node.py#L349-L355](cobot_perception/perception_transform_node.py#L349-L355) | 깊이도 stamp 가드 적용, 또는 `message_filters` 로 컬러·깊이 동기화 |
| 2 | 트리거 가드는 **카메라 stamp 와 노드 시계가 같은 시간축**이라는 가정에 의존한다. 어긋나면(예: `use_sim_time`, 하드웨어 타임스탬프) 모든 프레임이 거부되어 타임아웃된다 | [perception_transform_node.py#L288-L314](cobot_perception/perception_transform_node.py#L288-L314) | stamp 대신 수신 순번(트리거 이후 도착한 n번째)으로 판정 |
| 3 | **코드 기본값과 운영 YAML 이 다르다**(`depth_offset_mm` −5 대 −35, `conf_threshold` 0.40 대 0.75, `tcp_source` fixed 대 service). 팀 문서 docs/06 §5 는 `depth_offset_mm` 를 −5.0 으로 적고 있으나 실제 적용값은 −35.0 이다 | [perception_transform_node.py#L73](cobot_perception/perception_transform_node.py#L73), [perception.yaml#L12](config/perception.yaml#L12) | 코드 기본값을 운영값에 맞추고 문서 정정 |
| 4 | hand-eye 경로가 `~/cobot_ws/src/cobot2/...` 로 **소스 트리 절대 위치에 고정**되어 있고, npy 는 `setup.py` 설치 대상이 아니다. 워크스페이스 위치가 다르면 기동 실패 | [perception.yaml#L5](config/perception.yaml#L5), [setup.py](setup.py) | npy 를 `share/` 로 설치하고 모델 경로처럼 리졸버 적용 |
| 5 | 융합 윈도우(0.5 s)가 추론 시각 기준이다. 5회 추론이 0.5 s 를 넘기면(CPU 추론 등) 앞선 프레임이 조용히 버려진다 | [perception_transform_node.py#L326-L327](cobot_perception/perception_transform_node.py#L326-L327) | 트리거 캡처에서는 윈도우 제거(전부 융합) |
| 6 | 캡처 구간 동안 **로봇이 정지**해 있어야 한다. TCP 는 1회만 읽는다 | §4.5 | 프레임별 TCP 기록 |
| 7 | 동시 호출 보호가 없다. 재진입 콜백 그룹이라 두 호출이 겹치면 추론이 동시에 돈다 | [perception_transform_node.py#L174](cobot_perception/perception_transform_node.py#L174) | 락 또는 busy 응답 |
| 8 | 인터페이스 주석이 구현과 다르다. `DetectOnce.srv` 는 "모든 항목이 `transform_valid=true`", "workspace 필터"라고 적혀 있으나 실제로는 false 항목을 포함하고 작업 영역 필터는 없다. `DetectedObject.msg` 는 크기 환산식을 `z / fx` 로 적었으나 구현은 `(fx+fy)/2` 다 | [DetectOnce.srv](../cobot_msgs/srv/DetectOnce.srv), [DetectedObject.msg](../cobot_msgs/msg/DetectedObject.msg) | 주석 정정 |
| 9 | 렌즈 왜곡 미보정, 카메라가 작업면에 수직이 아닐 때의 크기 환산 오차 미고려 | §4.4, §4.8 | `camera_info.d` 활용 |
| 10 | mock 장면이 줄지 않아 "집으면 사라진다"는 상황(개수 검증의 정상 종료)을 재현하지 못한다 | §4.9 | 호출 간 상태를 갖는 mock |
| 11 | 단위 테스트 부재 | §8 | 순수 함수 3종부터 추가 |
| 12 | `cobot_bringup/launch/perception.launch.py` 의 docstring 과 `config_object_detection` 인자가 재설계 이전 구조를 가리킨다 | [perception.launch.py#L1-L16](../cobot_bringup/launch/perception.launch.py#L1-L16) | docstring 정리 |

---

## 10. 관련 문서

- [cobot_object_detection README](../cobot_object_detection/README.md) — 추론·융합 라이브러리
- [experiments README](../experiments/README.md) — 모델 학습과 평가
- [nuts_data_recording README](../nuts_data_recording/README.md) — TCP 좌표가 붙은 이미지 수집 도구
- [cobot_task_manager README](../cobot_task_manager/README.md) — 응답을 받아 대상 선택·군집 판정·검증에 쓰는 쪽
- [cobot_robot_control README](../cobot_robot_control/README.md) — TCP 서비스 제공, 파지 실행
- [cobot_msgs README](../cobot_msgs/README.md) · [cobot_config README](../cobot_config/README.md) · [cobot_bringup README](../cobot_bringup/README.md)
- [docs/06_perception_trigger_redesign.md](../docs/06_perception_trigger_redesign.md) — 트리거 재설계 보고서(팀 작성)
- [02-architecture.md](../docs/report/02-architecture.md) · [03-workflow.md](../docs/report/03-workflow.md) · [07-troubleshooting.md](../docs/report/07-troubleshooting.md) · [08-retrospective.md](../docs/report/08-retrospective.md)
