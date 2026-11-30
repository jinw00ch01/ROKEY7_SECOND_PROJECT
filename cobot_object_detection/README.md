# cobot_object_detection — YOLOv8-OBB 견과류 검출 라이브러리 및 스트림 노드

[← 메인 README](../README.md) · [프로덕트 보고서](../docs/report/README.md)

> 견과류 4종(almond, cashew, pistachio, walnut)을 **회전 사각형(OBB)** 으로 검출하는 패키지다.
> 현재 운영 그래프에서 이 패키지는 "노드"가 아니라 **`cobot_perception` 이 import 해서 쓰는 라이브러리**로 동작한다.
> 자체 노드(`object_detection_node`)는 디버깅용과 Docker OD 이미지용으로만 남아 있다.

---

## 1. 한눈에 보기

| 항목 | 내용 |
|---|---|
| 역할 | BGR 컬러 프레임 → 클래스·신뢰도·OBB(cx, cy, w, h, θ) 목록. 다중 프레임 융합(중복 제거)까지 담당 |
| 입력 | `numpy.ndarray` BGR 프레임 (라이브러리 사용 시) 또는 `sensor_msgs/Image` (스트림 노드) |
| 출력 | `ObbDetection` 리스트 (라이브러리) 또는 `cobot_msgs/DetectedObjectArray` (스트림 노드, `transform_valid=false`) |
| 책임 범위 | 2D 이미지 평면까지. **깊이 조회, 좌표 변환, 파지 각도 계산은 하지 않는다** → [cobot_perception](../cobot_perception/README.md) |
| 모델 | YOLOv8n-OBB, `experiments/cobot_OD_obb_nano/train_phase2_20260504_173049/weights/best.pt` → [experiments](../experiments/README.md) |
| 빌드 타입 | `ament_python`, 실행 파일 1개(`object_detection_node`) |
| 의존 | `rclpy`, `sensor_msgs`, `cv_bridge`, `cobot_msgs`, `cobot_config`(실행 시), `ultralytics`(pip, `package.xml` 미기재) |

<p align="center">
  <img src="../docs/assets/obb-detection-result.png" alt="견과류 영상에 회전 사각형과 클래스, 신뢰도가 표시된 검출 결과 화면" width="480"><br>
  <sub>출력의 모습 — 견과류마다 클래스·신뢰도와 회전 사각형 하나. 사각형의 기울기(θ)가 이후 파지 각도의 재료가 된다.</sub>
</p>

### 운영 그래프에서의 지위

```mermaid
flowchart LR
    subgraph LIB["cobot_object_detection 라이브러리 모듈"]
        YD["yolo_detector.py<br/>YoloObbDetector"]
        AG["detection_postprocess.py<br/>DetectionAggregator"]
        DT["dedup_thresholds.py<br/>load_dedup_thresholds"]
        MP["model_paths.py<br/>resolve_model_path"]
    end
    PT["perception_transform_node<br/>운영 경로"] -->|import| LIB
    ODN["object_detection_node<br/>디버그 및 Docker 전용"] -->|import| LIB
    RQT["scripts/yolo_rqt_view.py<br/>시각화 도구"] -->|import| MP
    ODN -.->|"/detection/objects<br/>현재 구독자 없음"| X(("미사용"))
```

2026-05-09 재설계(`a3d2a8e`) 이후 `cobot_bringup/launch/perception.launch.py` 는 `object_detection_node` 를 띄우지 않는다([perception.launch.py#L81-L85](../cobot_bringup/launch/perception.launch.py#L81-L85)). 배경은 [docs/06_perception_trigger_redesign.md](../docs/06_perception_trigger_redesign.md) 와 [cobot_perception README](../cobot_perception/README.md) 에 정리되어 있다.

---

## 2. 디렉토리 구성

| 경로 | 줄 수 | 역할 |
|---|---:|---|
| [cobot_object_detection/yolo_detector.py](cobot_object_detection/yolo_detector.py) | 93 | Ultralytics 래퍼. `YoloObbDetector.infer()` 가 `ObbDetection` 리스트를 반환 |
| [cobot_object_detection/detection_postprocess.py](cobot_object_detection/detection_postprocess.py) | 132 | `DetectionAggregator` — 시간 윈도우 버퍼 + 클래스별 중심 거리 클러스터링 융합 |
| [cobot_object_detection/dedup_thresholds.py](cobot_object_detection/dedup_thresholds.py) | 131 | 클래스별 중복 판정 임계값(px) YAML 로더. 4단계 경로 탐색 |
| [cobot_object_detection/model_paths.py](cobot_object_detection/model_paths.py) | 63 | 모델 가중치 경로 리졸버 |
| [cobot_object_detection/object_detection_node.py](cobot_object_detection/object_detection_node.py) | 194 | 스트림 방식 ROS 2 노드 (운영 launch 에서 제외됨) |
| [config/object_detection.yaml](config/object_detection.yaml) | 22 | 스트림 노드 파라미터 |
| [launch/object_detection.launch.py](launch/object_detection.launch.py) | 30 | 스트림 노드 단독 실행용 launch |
| [test/test_model_paths.py](test/test_model_paths.py) | 31 | 모델 경로 리졸버 단위 테스트 3건 |
| [setup.py](setup.py) | 41 | `best.pt` 를 `share/cobot_object_detection/models/` 로 설치 |

---

## 3. 외부 인터페이스

### 3.1 Python API (운영 경로에서 실제로 쓰이는 인터페이스)

| 심볼 | 시그니처 | 설명 |
|---|---|---|
| `YoloObbDetector` | `(model_path, class_names, imgsz=800, conf_threshold=0.40, iou_threshold=0.50, device=None)` | 생성 시 모델 로드. `ultralytics` import 는 생성자 안으로 지연([yolo_detector.py#L47](cobot_object_detection/yolo_detector.py#L47)) |
| `YoloObbDetector.infer` | `(frame_bgr) -> List[ObbDetection]` | 한 프레임 추론. 클래스 인덱스가 `class_names` 범위를 벗어나면 버린다 |
| `ObbDetection` | dataclass: `class_idx, class_name, confidence, cx, cy, width, height, theta` | 픽셀 단위 OBB. `theta` 는 라디안, `[-π/2, π/2)` 로 정규화 |
| `DetectionAggregator` | `(window_sec=0.5, cluster_distance_px=30.0 또는 {class: px})` | `add(detections, stamp)` → `fuse()` |
| `load_dedup_thresholds` | `(explicit_path=None, fallback_px=30.0, class_names=None) -> Dict[str, float]` | 클래스별 임계값 dict. 파일이 없어도 예외 없이 fallback 값으로 채워 반환 |
| `resolve_model_path` | `(model_path: str) -> str` | 빈 문자열이면 설치본 → 소스 트리 순으로 `best.pt` 탐색. 못 찾으면 `FileNotFoundError` |

### 3.2 ROS 인터페이스 (`object_detection_node` 단독 실행 시)

| 종류 | 이름 | 타입 | 방향 | QoS |
|---|---|---|---|---|
| 토픽 | `/camera/camera/color/image_raw` | `sensor_msgs/Image` | 구독 | RELIABLE, KEEP_LAST 1 |
| 토픽 | `/detection/objects` | `cobot_msgs/DetectedObjectArray` | 발행 | 기본(depth 10) |

`/detection/objects` 는 이 리포지토리의 다른 노드가 구독하지 않는다(재설계 이전에는 `perception_transform_node` 가 구독했다). 발행되는 각 항목은 `camera_xyz`, `base_xyz`, `grasp_yaw` 가 0 이고 `transform_valid=false` 다([object_detection_node.py#L159-L171](cobot_object_detection/object_detection_node.py#L159-L171)).

### 3.3 파라미터 (`object_detection_node`)

| 파라미터 | 코드 기본값 | YAML 값 | 설명 |
|---|---|---|---|
| `model_path` | `""` | `""` | 빈 값이면 리졸버가 자동 탐색 |
| `class_names` | 4종 | 4종 | 모델 클래스 인덱스 순서와 일치해야 한다 |
| `imgsz` | 800 | 800 | 추론 해상도. Phase 2 학습 해상도와 동일 |
| `conf_threshold` | 0.40 | **0.75** | 신뢰도 하한 |
| `iou_threshold` | 0.50 | 0.50 | NMS IoU |
| `device` | `""`(자동) | `"cuda:0"` | 추론 장치 |
| `multi_frame_window_sec` | 0.5 | 0.5 | 융합 버퍼 시간 폭 |
| `dedup_thresholds_path` | `""` | `""` | 임계값 YAML 경로 재정의 |
| `cluster_distance_threshold_px` | 30.0 | 30.0 | YAML 에 없는 클래스에 쓰는 단일 fallback |
| `color_topic` | `/camera/camera/color/image_raw` | 동일 | 입력 토픽 |
| `output_topic` | `/detection/objects` | 동일 | 출력 토픽 |
| `publish_when_empty` | `true` | `true` | 검출 0건일 때도 빈 배열 발행 |

같은 추론 파라미터(`model_path`~`cluster_distance_threshold_px`)가 `cobot_perception/config/perception.yaml` 에도 **복제**되어 있다. 운영 경로에서 실제로 적용되는 값은 perception 쪽이다.

### 3.4 환경 변수

| 변수 | 효과 |
|---|---|
| `COBOT_DEDUP_THRESHOLDS_PATH` | 임계값 YAML 경로 재정의 (명시 인자 다음 우선순위) |

---

## 4. 동작 원리

### 4.1 추론과 θ 정규화

`YoloObbDetector.infer` 는 Ultralytics 결과의 `obb.xywhr`(N×5, 픽셀 cx·cy·w·h + 라디안 θ)을 그대로 읽는다([yolo_detector.py#L56-L93](cobot_object_detection/yolo_detector.py#L56-L93)).

사각형은 180° 회전해도 같은 모양이므로 θ 는 주기 π 를 갖는다. 서로 다른 프레임의 θ 를 비교·평균하려면 대표 구간이 하나여야 하므로 다음으로 정규화한다([yolo_detector.py#L20-L22](cobot_object_detection/yolo_detector.py#L20-L22)).

```
θ' = ((θ + π/2) mod π) − π/2        →  θ' ∈ [−π/2, π/2)
```

### 4.2 다중 프레임 융합 (`DetectionAggregator`)

한 프레임의 검출은 박스가 수 픽셀씩 흔들리고 간헐적으로 누락된다. 여러 프레임을 모아 "같은 물체"를 하나로 합치는 것이 이 클래스의 목적이다([detection_postprocess.py#L73-L126](cobot_object_detection/detection_postprocess.py#L73-L126)).

```mermaid
flowchart TD
    A["add: 프레임별 검출을 시각과 함께 버퍼에 적재"] --> B["prune: 최신 시각 - window_sec 보다 오래된 프레임 제거"]
    B --> C["fuse: 버퍼 전체를 평탄화"]
    C --> D["클래스별로 분리"]
    D --> E{"기존 클러스터 중심과의<br/>거리 ≤ 클래스 임계값"}
    E -->|예| F["해당 클러스터에 편입"]
    E -->|아니오| G["새 클러스터 생성"]
    F --> H["클러스터 1개 = 물체 1개"]
    G --> H
    H --> I["cx, cy, w, h = 중앙값<br/>θ = 주기 π 원형 평균<br/>confidence = 최댓값"]
```

| 융합 대상 | 규칙 | 근거 |
|---|---|---|
| 중심·크기 | 중앙값 | 한두 프레임의 튀는 값에 끌려가지 않는다 |
| θ | `arg(Σ exp(2jθ)) / 2` | −π/2 근처와 +π/2 근처는 실제로는 같은 방향이다. 산술 평균을 쓰면 0 근처(수직으로 틀린 값)가 나온다 |
| confidence | 최댓값 | 평균을 쓰면 호출 측이 건 신뢰도 게이트의 의미가 달라진다(코드 주석의 설계 의도) |
| 클래스 | 클러스터링 전에 분리 | 서로 다른 클래스는 절대 병합하지 않는다 |

클러스터 배정은 **선착순(first-fit)** 이다. 클러스터 중심은 구성원의 산술 평균으로 매번 다시 계산하고, 임계값 이내인 첫 클러스터에 넣는다. 가장 가까운 클러스터를 찾는 방식이 아니므로 임계값이 물체 간 간격보다 크면 인접한 두 물체가 하나로 합쳐질 수 있다. 이것이 클래스별 임계값을 도입한 이유다(§6).

### 4.3 클래스별 중복 판정 임계값

정본은 [cobot_config/config/dedup_thresholds.yaml](../cobot_config/config/dedup_thresholds.yaml) 이다.

| 클래스 | 임계값(px) |
|---|---:|
| almond | 20.0 |
| cashew | 20.0 |
| pistachio | 20.0 |
| walnut | 30.0 |

경로 탐색 순서([dedup_thresholds.py#L41-L70](cobot_object_detection/dedup_thresholds.py#L41-L70)):

1. 호출자가 넘긴 `explicit_path` (ROS 파라미터 `dedup_thresholds_path`)
2. 환경 변수 `COBOT_DEDUP_THRESHOLDS_PATH`
3. 설치된 `share/cobot_config/config/dedup_thresholds.yaml`
4. 소스 트리의 `cobot_config/config/dedup_thresholds.yaml`

실패 시 동작은 "멈추지 않는다"로 일관되어 있다. 파일이 없거나 키가 깨져 있으면 경고 로그를 남기고 `fallback_px` 로 채운다. 숫자가 아닌 값은 해당 클래스만 fallback 한다([dedup_thresholds.py#L73-L131](cobot_object_detection/dedup_thresholds.py#L73-L131)).

### 4.4 모델 경로 리졸버

([model_paths.py#L14-L63](cobot_object_detection/model_paths.py#L14-L63))

| 입력 | 탐색 순서 |
|---|---|
| 절대 경로 | 그대로 반환 (존재 여부 검사 없음) |
| 상대 경로 | 현재 작업 디렉토리 → `share/cobot_object_detection/` → 입력값 그대로 |
| 빈 문자열 | `share/cobot_object_detection/models/best.pt` → 소스 트리 `experiments/cobot_OD_obb_nano/train_phase2_20260504_173049/weights/best.pt` → `FileNotFoundError` |

`setup.py` 는 빌드 시점에 소스 트리의 `best.pt` 가 있으면 `share/.../models/` 로 복사한다. 파일이 없어도 빌드는 성공하고, 그 경우 실행 시점에 소스 트리 fallback 으로 넘어간다([setup.py#L6-L15](setup.py#L6-L15)).

### 4.5 스트림 노드의 backpressure

`object_detection_node` 는 컬러 프레임 콜백에서 바로 추론한다. 추론이 프레임 주기보다 느릴 때 콜백이 쌓이지 않도록 `_processing` 플래그로 진행 중인 동안 들어온 프레임을 버린다([object_detection_node.py#L131-L178](cobot_object_detection/object_detection_node.py#L131-L178)). 구독 QoS 가 KEEP_LAST 1 이므로 큐에도 최신 1장만 남는다.

---

## 5. 설계 결정과 근거

| 결정 | 대안 | 채택 근거 | 대가 |
|---|---|---|---|
| OBB(회전 사각형) 검출 | 축 정렬 박스 | 견과류는 길쭉하고 놓인 방향이 제각각이다. 그리퍼가 짧은 축을 가로질러 잡으려면 방향 각이 필요하다 | 라벨링 비용 증가(꼭짓점 4개), `copy_paste` 증강 미지원 |
| 추론 로직을 노드에서 분리해 라이브러리화 | 노드 안에 인라인 | 스트림 노드와 트리거 노드(perception)가 같은 추론·융합 코드를 공유한다. 재설계 때 추론 코드를 고치지 않고 호출 위치만 옮길 수 있었다 | `cobot_perception` 이 이 패키지에 빌드 의존 |
| 스트림 노드를 운영 launch 에서 제외 | 스트림 유지 + 타임스탬프 동기화 | 검출 시점과 TCP 시점이 어긋나 좌표가 틀어지는 문제를 구조적으로 없애기 위함([docs/06](../docs/06_perception_trigger_redesign.md)) | 실시간 OBB 스트림이 사라져 별도 뷰어([scripts/yolo_rqt_view.py](../scripts/README.md))가 필요 |
| 구독 QoS 를 RELIABLE 로 고정 | 센서 관례인 BEST_EFFORT | CycloneDDS 환경에서 BEST_EFFORT 구독자가 RealSense 컬러 프레임을 받지 못했다(`4ba9cbf`) | 네트워크가 나쁘면 재전송으로 지연 가능. KEEP_LAST 1 로 적체는 방지 |
| 임계값·모델 경로를 4단계 리졸버로 | 절대 경로 하드코딩 | 하드코딩 경로는 작성자 PC 밖에서 동작하지 않는다(`2323b74` 에서 제거). 설치본과 소스 트리 양쪽에서 동작해야 한다 | 어느 파일이 로드됐는지 로그로 확인해야 한다 |
| 설정 오류 시 fallback 후 계속 동작 | 즉시 예외 | 데모 중 YAML 오타로 로봇이 멈추는 것을 피한다 | 오타가 조용히 묻힐 수 있다 — 기동 로그의 `Dedup thresholds (px): {...}` 확인 필요 |

---

## 6. 설정값과 튜닝 이력

`git log` 로 확인되는 변경만 기록한다.

| 날짜 | 커밋 | 변경 | 비고 |
|---|---|---|---|
| 2026-05-06 | `a828956` | 패키지 최초 추가. `conf_threshold: 0.75`, `device: ""` | 코드 기본값 0.40 과 YAML 0.75 가 처음부터 다르다 |
| 2026-05-07 | `2323b74` | 하드코딩 모델 경로 제거, `model_paths.py` 리졸버 도입 | |
| 2026-05-07 | `492c2de` | 학습 산출물을 `experiments/` 아래로 이동 | 리졸버·`setup.py` 의 경로가 이에 맞춰짐 |
| 2026-05-08 | `46691ff` | `device: ""` → `"cuda:0"` | 자동 선택 대신 GPU 고정 |
| 2026-05-09 | `4ba9cbf` | 구독 QoS 를 RELIABLE 로 변경 | CycloneDDS 수신 불가 대응 |
| 2026-05-09 | `a3d2a8e` | 운영 launch 에서 스트림 노드 제외 | 추론은 perception 이 직접 호출 |
| 2026-05-12 | `297106b` | 단일 임계값 30 px → 클래스별 임계값(almond 20, cashew 25, pistachio 20, walnut 30) | 인접한 작은 견과류가 하나로 합쳐지는 문제 대응 |
| 2026-05-13 | `35bb7a3` | cashew 25 → 20 | 현장 보정 |

---

## 7. 실행·단독 검증 방법

```bash
# 빌드 (cobot_msgs, cobot_config 선행)
colcon build --packages-select cobot_msgs cobot_config cobot_object_detection
source install/setup.bash

# 스트림 노드 단독 실행 — RealSense 컬러 토픽이 발행 중이어야 한다
ros2 launch cobot_object_detection object_detection.launch.py
# 또는
ros2 run cobot_object_detection object_detection_node \
  --ros-args --params-file $(ros2 pkg prefix cobot_object_detection)/share/cobot_object_detection/config/object_detection.yaml

# 결과 확인
ros2 topic echo /detection/objects --once
ros2 topic hz /detection/objects
```

기동 로그에서 확인할 것:

- `Loading YOLO-OBB model: <경로> (imgsz=800, conf=0.75, iou=0.5)` — 의도한 가중치와 임계값인지
- `Dedup thresholds (px): {...}` — 클래스별 값이 YAML 과 같은지(전부 30.0 이면 YAML 을 못 찾은 것)

Docker 로 이 노드만 띄우는 방법은 [README_DOCKER.md](../README_DOCKER.md) 를 따른다. 컨테이너 안의 동작은 호스트 실행과 두 가지가 다르다.

- `docker-compose.yml` 의 실행 명령은 `ros2 run cobot_object_detection object_detection_node` 이고 파라미터 파일을 넘기지 않는다. 따라서 **코드 기본값(conf 0.40, device 자동)** 으로 동작한다.
- `Dockerfile` 은 `cobot_object_detection`, `cobot_msgs`, `best.pt` 만 복사하고 `cobot_config` 는 복사하지 않는다. 임계값 YAML 을 찾지 못하므로 **모든 클래스가 fallback 30 px** 로 동작한다.

---

## 8. 테스트

| 파일 | 케이스 | 검증 내용 |
|---|---|---|
| [test/test_model_paths.py](test/test_model_paths.py) | `test_empty_model_path_resolves_to_workspace_weight` | 빈 경로 → nano `best.pt` 로 해석되고 실제 파일이 존재 |
| | `test_absolute_model_path_is_preserved` | 절대 경로는 그대로 반환 |
| | `test_existing_relative_model_path_resolves_from_cwd` | 상대 경로를 작업 디렉토리 기준으로 해석 |

실측(2026-11-30, ROS 2 Humble, `python3 -m pytest test -q`): **3 passed**.

테스트가 없는 영역: `DetectionAggregator`(융합 규칙), `load_dedup_thresholds`(fallback 분기), θ 정규화. 세 가지 모두 ROS·GPU 없이 순수 Python 으로 검증 가능한 로직이라 단위 테스트 추가 비용이 낮다. 전체 시험 현황은 [06-testing.md](../docs/report/06-testing.md) 참조.

---

## 9. 알려진 한계와 개선 방향

| # | 한계 | 근거 | 개선 방향 |
|---|---|---|---|
| 1 | `/detection/objects` 를 구독하는 노드가 없다. Docker OD 이미지는 결과가 소비되지 않는 노드를 띄우며, 운영 설정(conf 0.75, 클래스별 임계값)도 적용되지 않는다(§7) | `perception_transform_node` 는 color/depth/camera_info 만 구독. [Dockerfile](../Dockerfile), [docker-compose.yml](../docker-compose.yml) | Docker 이미지가 `perception_transform_node` 를 띄우도록 바꾸거나, 스트림 노드를 시각화 전용으로 명시하고 `cobot_config` 와 파라미터 파일을 이미지에 포함 |
| 2 | 추론 파라미터가 `object_detection.yaml` 과 `perception.yaml` 에 이중 정의 | 두 YAML 비교 | 공통 YAML 하나를 두 노드가 함께 읽도록 통합 |
| 3 | 코드 기본값(conf 0.40)과 YAML 값(0.75)이 다르다. YAML 없이 실행하면 낮은 임계값으로 동작 | [object_detection_node.py#L47](cobot_object_detection/object_detection_node.py#L47), [object_detection.yaml](config/object_detection.yaml) | 코드 기본값을 운영값에 맞춤 |
| 4 | dict 모드에서 미등록 클래스의 fallback 이 "dict 의 첫 번째 값"이다. 주석은 "평균 (혹은 첫 값)"이라고 적혀 있다 | [detection_postprocess.py#L50-L55](cobot_object_detection/detection_postprocess.py#L50-L55) | 호출자의 `fallback_px` 를 명시적으로 전달 |
| 5 | 융합이 first-fit 이라 입력 순서에 따라 결과가 달라질 수 있다 | [detection_postprocess.py#L89-L100](cobot_object_detection/detection_postprocess.py#L89-L100) | 최근접 클러스터 배정 또는 IoU 기반 매칭 |
| 6 | 버퍼 시각이 프레임 헤더가 아니라 호출 시점의 `time.time()` 이다 | [object_detection_node.py#L148-L149](cobot_object_detection/object_detection_node.py#L148-L149) | 헤더 stamp 기준으로 통일 |
| 7 | `ultralytics`, `numpy`, `torch` 가 `package.xml` 에 선언되어 있지 않다 | [package.xml](package.xml) | `requirements.txt` 또는 rosdep 키 추가 |
| 8 | 융합·임계값 로더에 단위 테스트가 없다 | §8 | 순수 Python 테스트 추가 |

---

## 10. 관련 문서

- [cobot_perception README](../cobot_perception/README.md) — 이 라이브러리를 호출하는 운영 파이프라인
- [experiments README](../experiments/README.md) — 모델 학습과 평가
- [cobot_msgs README](../cobot_msgs/README.md) — `DetectedObject(Array)` 정의
- [cobot_config README](../cobot_config/README.md) — `dedup_thresholds.yaml`
- [scripts README](../scripts/README.md) — `yolo_rqt_view.py` 시각화 도구
- [docs/06_perception_trigger_redesign.md](../docs/06_perception_trigger_redesign.md) — 스트림 → 트리거 전환 보고서(팀 작성)
- [02-architecture.md](../docs/report/02-architecture.md) · [07-troubleshooting.md](../docs/report/07-troubleshooting.md) · [08-retrospective.md](../docs/report/08-retrospective.md)
