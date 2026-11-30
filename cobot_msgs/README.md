# cobot_msgs — 인지·제어·오케스트레이션 사이의 인터페이스 계약

[← 메인 README](../README.md) · [프로덕트 보고서](../docs/report/README.md)

`cobot_msgs` 는 cobot2 의 ROS 2 노드들이 주고받는 **커스텀 인터페이스 6종**(액션 1, 메시지 2, 서비스 3)만을 담는 `ament_cmake` 패키지다. 실행 코드는 없다. 이 패키지가 정하는 것은 "어떤 필드를, 어떤 단위와 좌표계로 주고받는가" 이며, 인지([cobot_perception](../cobot_perception/README.md))·제어([cobot_robot_control](../cobot_robot_control/README.md))·오케스트레이션([cobot_task_manager](../cobot_task_manager/README.md))이 서로의 구현을 모른 채 결합되는 유일한 접점이다.

---

## 1. 한눈에 보기

| 인터페이스 | 종류 | 런타임 이름(기본값) | 서버 / 발행자 | 클라이언트 / 구독자 |
|---|---|---|---|---|
| [`PickAndPlace`](action/PickAndPlace.action) | action | `/robot/pick_and_place` | `robot_control_node` (helper 노드 `robot_action_helper`) | `task_manager_node`, `scripts/pick_one.py`, `scripts/pick_all.py` |
| [`DetectOnce`](srv/DetectOnce.srv) | srv | `/perception/detect_once` | `perception_transform_node` 또는 `mock_perception_node` | `task_manager_node`, `scripts/pick_one.py`, `scripts/pick_all.py` |
| [`GetCurrentPose`](srv/GetCurrentPose.srv) | srv | `/robot/get_current_pose` | `robot_control_node` (helper 노드 `robot_pose_helper`) | `perception_transform_node` |
| [`GetNutOrder`](srv/GetNutOrder.srv) | srv | `/db/get_nut_order` | **이 리포지토리에 서버 구현 없음** | `task_manager_node` 의 `DBOrderProvider` (`order_source:=db` 일 때만) |
| [`DetectedObject`](msg/DetectedObject.msg) | msg | — (`DetectedObjectArray` 의 원소) | — | — |
| [`DetectedObjectArray`](msg/DetectedObjectArray.msg) | msg | `DetectOnce` 응답 본문, `/detection/objects` 토픽 | `perception_transform_node`, 레거시 stream 모드의 `object_detection_node` | `task_manager_node` (서비스 응답으로 수신) |

공통 규약은 세 가지다.

| 항목 | 규약 |
|---|---|
| 길이 단위 | **mm** (Doosan `posx` 관례를 그대로 따른다. SI 단위 m 로 변환하지 않는다) |
| 각도 단위 | 요(yaw)·OBB 회전은 **rad**, 로봇 자세(ZYZ Euler)는 **deg** |
| 좌표계 | `base_xyz`, `grasp_xyz`, `return_xyz`, `xyz_mm` 은 **로봇 베이스 좌표계**. `camera_xyz` 는 카메라 광학 좌표계. `cx/cy/width/height/theta` 는 컬러 이미지 픽셀 평면 |

## 2. 디렉토리 구성

```
cobot_msgs/
├── action/PickAndPlace.action     # 픽앤플레이스 1회 (군집 push 겸용)
├── msg/DetectedObject.msg         # 검출 1건: 픽셀 OBB + 3D 좌표 + grasp yaw + 실측 크기
├── msg/DetectedObjectArray.msg    # header + DetectedObject[]
├── srv/DetectOnce.srv             # 트리거형 인지 1회
├── srv/GetCurrentPose.srv         # 현재 TCP posx 패스스루
├── srv/GetNutOrder.srv            # 클래스별 주문 수량 (서버 미구현)
├── CMakeLists.txt                 # rosidl_generate_interfaces, 의존: std_msgs, geometry_msgs
└── package.xml                    # ament_cmake, rosidl_interface_packages 그룹
```

## 3. 인터페이스 상세

### 3.1 `PickAndPlace.action`

견과류 한 알을 집어 고정된 배출 위치에 내려놓는 1회 동작이다. 정의: [action/PickAndPlace.action](action/PickAndPlace.action).

**Goal**

| 필드 | 타입 | 단위·좌표계 | 의미 |
|---|---|---|---|
| `target_class` | `string` | — | 집을 대상의 클래스명(`almond`/`cashew`/`pistachio`/`walnut`). 서버는 로깅 외에 사용하지 않는다. 단, 값이 `__cluster_push__` 이면 **군집 분산 push** 로 재해석된다(§3.1.1) |
| `grasp_xyz` | `geometry_msgs/Point` | mm, 베이스 | 파지 위치(TCP 목표). 클라이언트가 클래스별 오프셋을 이미 더한 값 |
| `grasp_yaw` | `float32` | rad | top-down 자세(rx=0, ry=180) 위에서의 그리퍼 yaw. 서버가 deg 로 바꿔 `posx` 의 rz 로 쓴다 |
| `pre_grasp_width_mm` | `float32` | mm | 접근 전에 그리퍼를 이 폭으로 미리 벌린다. `<= 0` 이면 이 단계를 건너뛴다 |
| `return_xyz` | `geometry_msgs/Point` | mm, 베이스 | 내려놓는(그리퍼를 여는) 위치 |
| `return_zyz_deg` | `float64[3]` | deg | 내려놓는 순간의 ZYZ Euler `[rx, ry, rz]` 전체 |

**Result**

| 필드 | 타입 | 의미 |
|---|---|---|
| `success` | `bool` | 전체 시퀀스 성공 여부 |
| `failure_code` | `uint8` | 아래 표 |
| `message` | `string` | 사람이 읽는 사유(위반한 waypoint 이름, 예외 문자열 등) |

| `failure_code` | 이름 | 실제 발생 조건(코드 기준) | task manager 의 대응 |
|---|---|---|---|
| 0 | ok | 정상 완료 | 주문 1개 차감 |
| 1 | approach_fail | **현재 어떤 경로에서도 반환되지 않는다**(정의만 존재) | ABORT 로 분류돼 있음 |
| 2 | grasp_not_detected | 그리퍼를 닫았으나 RG2 status 의 grip_detected 비트가 0 | 재시도, 한도 초과 시 해당 클래스 skip |
| 3 | motion_fail | 모션/그리퍼 예외, 그리퍼 settle 타임아웃, 동시 goal 경합(`robot busy`) | ABORT |
| 4 | safety_stop | goal cancel 요청 또는 `/robot/stop` 호출 후 stage 경계에서 감지 | ABORT |
| 5 | workspace_violation | 파지·접근·배출 waypoint 중 하나가 workspace 밖 (모션 시작 전에 판정) | ABORT |

**Feedback**

| 필드 | 타입 | 의미 |
|---|---|---|
| `stage` | `string` | 현재 단계 이름. 일반 pick: `pre_grasp_width → approach → grasp → verify_grip → lift → transit → place → retreat → home`. 군집 push: `close_gripper → approach → descend → push → retreat → home` |

#### 3.1.1 sentinel 에 의한 필드 재해석

군집 분산 push 는 별도 액션을 추가하지 않고 같은 메시지를 재사용한다. `target_class == "__cluster_push__"` 일 때 필드 의미가 다음과 같이 바뀐다.

| 필드 | 일반 pick | 군집 push |
|---|---|---|
| `grasp_xyz` | 파지 위치 | push **진입점** |
| `return_xyz` | 배출 위치 | push **종점** |
| `grasp_yaw` | 파지 yaw | 진입점→종점 방향각 (`atan2`) |
| `pre_grasp_width_mm` | 사전 개방 폭 | 0 (사용 안 함) |
| `return_zyz_deg` | 배출 자세 | 채워 보내지만 서버가 읽지 않는다 |

sentinel 문자열은 [robot_control_node.py](../cobot_robot_control/cobot_robot_control/robot_control_node.py#L51) 와 [task_manager_node.py](../cobot_task_manager/cobot_task_manager/task_manager_node.py#L64) 양쪽에 상수로 중복 정의돼 있어, 바꿀 때는 두 곳을 함께 고쳐야 한다.

### 3.2 `DetectedObject.msg` / `DetectedObjectArray.msg`

검출 1건을 "픽셀 → 카메라 → 베이스" 세 단계 표현으로 모두 담는다. 정의: [msg/DetectedObject.msg](msg/DetectedObject.msg).

| 필드 | 타입 | 단위·좌표계 | 의미 |
|---|---|---|---|
| `class_name` | `string` | — | `almond` / `cashew` / `pistachio` / `walnut` |
| `confidence` | `float32` | [0, 1] | YOLO 점수(다중 프레임 융합 시 최댓값) |
| `cx`, `cy` | `float32` | px | OBB 중심 |
| `width`, `height` | `float32` | px | OBB 두 변의 길이 |
| `theta` | `float32` | rad, [-π/2, π/2] | OBB 회전각(+x 축 기준 반시계) |
| `camera_xyz` | `geometry_msgs/Point` | mm, 카메라 | 핀홀 역투영 결과 |
| `base_xyz` | `geometry_msgs/Point` | mm, 베이스 | hand-eye 변환 결과. z 에는 인지 측 깊이 보정이 이미 반영돼 있다 |
| `grasp_yaw` | `float32` | rad, [-π/2, π/2] | 그리퍼가 OBB 긴 축에 수직으로 닫히도록 정한 yaw |
| `short_axis_mm`, `long_axis_mm` | `float32` | mm | 픽셀 크기와 깊이로 환산한 실제 짧은/긴 변 |
| `transform_valid` | `bool` | — | `base_xyz`·`grasp_yaw`·`*_mm` 가 채워졌으면 true |

소비자별 사용 필드는 다음과 같다.

| 소비자 | 사용 필드 | 용도 |
|---|---|---|
| `target_selector.choose_target` | `class_name`, `transform_valid`, `confidence`, `base_xyz`, `width`, `height` | 필터 후 OBB 픽셀 면적 내림차순 정렬 |
| `task_manager_node._send_pick_goal` | `base_xyz`, `grasp_yaw`, `short_axis_mm` | goal 좌표와 pre-grasp 폭 계산 |
| `cluster_policy.choose_cluster_plan` | `base_xyz`, `grasp_yaw`, `short_axis_mm`, `long_axis_mm`, `confidence`, `transform_valid` | 베이스 평면에서의 OBB 간격(gap)·점 포함 판정 |

`DetectedObjectArray` 는 `std_msgs/Header header` 와 `DetectedObject[] objects` 로 구성된다. `header` 에는 추론에 쓰인 마지막 컬러 프레임의 헤더가 들어간다.

### 3.3 `DetectOnce.srv`

요청 본문이 없는 트리거형 서비스다. 정의: [srv/DetectOnce.srv](srv/DetectOnce.srv).

| 응답 필드 | 타입 | 의미 |
|---|---|---|
| `objects` | `DetectedObjectArray` | 이번 트리거로 캡처·추론·변환한 결과 |
| `success` | `bool` | 캡처·TCP 조회·변환 체인이 모두 성립했는가 |
| `message` | `string` | 실패 사유 또는 `transformed k/n detections` 요약 |

### 3.4 `GetCurrentPose.srv`

Doosan 의 `get_current_pose`(task space) 를 한 번 감싼 패스스루다. 인지 노드가 "캡처 시점의 TCP" 를 얻어 hand-eye 체인을 구성하는 데 쓴다. 정의: [srv/GetCurrentPose.srv](srv/GetCurrentPose.srv).

| 응답 필드 | 타입 | 단위 | 의미 |
|---|---|---|---|
| `xyz_mm` | `geometry_msgs/Point` | mm, 베이스 | TCP 위치 |
| `zyz_deg` | `float64[3]` | deg | TCP 자세 `[rx, ry, rz]` (ZYZ Euler) |
| `success` | `bool` | — | Doosan 서비스 응답 수신·검증 성공 |
| `message` | `string` | — | 실패 사유(`not ready`, `timed out` 등) |

### 3.5 `GetNutOrder.srv`

클래스별 주문 수량(`int32 almond / cashew / pistachio / walnut`)과 `success`, `message` 를 돌려주는 읽기 전용 서비스다. 초기 설계에서 "협업자가 관리하는 DB 서버" 를 가정해 정의했으나 서버는 구현되지 않았고, 실제 주문 경로는 Supabase(`order_source:=supabase`)로 대체됐다([데이터 백엔드 보고서](../docs/report/05-data-backend.md)). 클라이언트 측 `DBOrderProvider` 와 그 단위 테스트만 남아 있다.

## 4. 호출 관계

```mermaid
flowchart LR
    TM["task_manager_node"]
    PT["perception_transform_node"]
    RC["robot_control_node"]
    DSR["dsr_bringup2"]
    DB["외부 주문 서버<br/>(미구현)"]

    TM -- "DetectOnce (srv)" --> PT
    PT -- "GetCurrentPose (srv)" --> RC
    RC -- "dsr_msgs2 GetCurrentPose" --> DSR
    TM -- "PickAndPlace (action)" --> RC
    TM -. "GetNutOrder (srv)" .-> DB
```

## 5. 설계 결정과 근거

| 결정 | 대안 | 근거 | 대가 |
|---|---|---|---|
| 모든 길이를 mm, 자세를 ZYZ deg 로 유지 | SI(m, quaternion)로 통일 | Doosan `posx` 와 1:1 대응해 변환 코드와 단위 실수를 없앤다 | `geometry_msgs/Point` 의 관례(m)와 어긋나 RViz 등 표준 도구에 그대로 넣을 수 없다 |
| 검출 메시지 하나에 픽셀·카메라·베이스 표현을 모두 포함 | 단계별 메시지 분리 | 디버깅 시 한 메시지로 변환 체인 전체를 추적할 수 있고, 소비자가 필요한 표현만 골라 쓴다 | 단계마다 일부 필드가 비어 있을 수 있어 `transform_valid` 확인이 필수 |
| `short_axis_mm`/`long_axis_mm` 를 인지 측에서 계산해 전달 | 소비자가 픽셀·깊이로 직접 환산 | pre-grasp 폭과 군집 판정이 카메라 내부 파라미터를 몰라도 된다 | 메시지 크기 증가(무시 가능) |
| 군집 push 를 `target_class` sentinel 로 표현 | 전용 액션(`ClusterPush.action`) 추가 | 인터페이스 패키지 변경은 의존 패키지 전체 재빌드와 Docker 이미지 재생성을 요구한다. 일정 막바지에 이를 피했다 | 필드 의미가 값에 따라 달라지는 암묵 계약. 타입 시스템이 보호하지 못한다 |
| 실패를 `failure_code` 숫자로 분류 | `message` 문자열 파싱 | 재시도/skip/중단 분기를 문자열에 의존하지 않고 결정할 수 있다 | 코드 의미가 `.action` 주석·`motion_sequence.py`·`retry_policy.py` 세 곳에 흩어져 있다 |

## 6. 변경 이력

`git log -- cobot_msgs/` 기준 커밋은 두 개뿐이다.

| 날짜 | 커밋 | 내용 |
|---|---|---|
| 2026-04-30 | `7e0efe4` | 프로젝트 스켈레톤과 함께 패키지 생성 |
| 2026-05-06 | `a828956` | 너트 픽앤플레이스 데모에 맞춰 현재의 6종 인터페이스로 재정의(초기 스켈레톤의 `ObjectPose`, `Policy`, `RobotCommand` 등 제거) |

이후 군집 push·검증 라운드·Supabase 연동이 추가되는 동안 인터페이스 정의는 한 번도 바뀌지 않았다. 군집 push 를 sentinel 로 처리한 결정(§5)의 직접적인 결과다.

## 7. 빌드와 변경 시 재빌드 범위

```bash
cd ~/cobot_ws
colcon build --packages-select cobot_msgs
source install/setup.bash
ros2 interface show cobot_msgs/action/PickAndPlace
ros2 interface show cobot_msgs/msg/DetectedObject
```

`.msg/.srv/.action` 을 수정하면 생성 코드가 바뀌므로 아래 범위를 다시 빌드·재시작해야 한다.

| 대상 | 이유 |
|---|---|
| `cobot_msgs` | 인터페이스 코드 재생성 |
| `cobot_object_detection`, `cobot_perception`, `cobot_robot_control`, `cobot_task_manager`, `cobot_voice`, `cobot_bringup` | `package.xml` 에서 `cobot_msgs` 에 의존. Python 패키지라 재컴파일은 없지만, 실행 중인 노드는 반드시 재시작해야 새 타입 해시로 통신한다 |
| `scripts/pick_one.py`, `scripts/pick_all.py` | `cobot_msgs` 를 직접 import 하는 독립 스크립트 |
| OD 전용 Docker 이미지 | [Dockerfile](../Dockerfile) 이 `cobot_msgs` 소스를 이미지에 복사해 빌드하므로 이미지 재생성 필요 |

실무 순서는 `colcon build --packages-select cobot_msgs` 후 `colcon build --packages-up-to cobot_bringup` 이다. 일부 노드만 재시작하면 타입 불일치로 토픽·서비스가 조용히 연결되지 않으므로, 인터페이스 변경 후에는 전체 스택을 내렸다 올리는 것을 원칙으로 한다.

## 8. 테스트

인터페이스 정의만 있는 패키지라 자체 테스트는 없다. 정의의 유효성은 `colcon build` 성공과 `ros2 interface show` 로 확인하고, 필드의 의미적 사용은 소비자 패키지의 테스트가 간접 검증한다(`cobot_robot_control` 의 workspace guard 테스트가 `failure_code=5`, `cobot_task_manager` 의 `DBOrderProvider` 테스트가 `GetNutOrder` 응답 형태를 다룬다). 전체 결과는 [테스트 보고서](../docs/report/06-testing.md) 참조.

## 9. 알려진 한계와 개선 방향

정의 파일의 주석이 이후의 구현 변화를 따라가지 못한 부분이 있다. 필드 자체는 문제없이 동작하지만, 주석만 읽고 구현하면 오해할 수 있다.

| # | 위치 | 주석의 서술 | 실제 구현 |
|---|---|---|---|
| 1 | [PickAndPlace.action#L18](action/PickAndPlace.action#L18) | `4 = safety_stop (preempted by /safety/stop)` | `/safety/stop` 은 존재하지 않는다. 실제 경로는 goal cancel 또는 `/robot/stop` 서비스 |
| 2 | [PickAndPlace.action#L15](action/PickAndPlace.action#L15) | `1 = approach_fail` | 서버가 이 코드를 반환하는 경로가 없다. approach 실패는 3(motion_fail)으로 보고된다 |
| 3 | [PickAndPlace.action#L23](action/PickAndPlace.action#L23) | stage 목록이 `approach` 부터 시작 | `pre_grasp_width` 단계와 군집 push 전용 stage(`close_gripper`, `descend`, `push`)가 빠져 있다 |
| 4 | [DetectedObject.msg#L12](msg/DetectedObject.msg#L12) | `camera_xyz` 는 `object_detection_node` 가 채운다 | 트리거 재설계 이후 `perception_transform_node` 가 픽셀부터 베이스까지 전부 채운다 |
| 5 | [DetectedObject.msg#L24-L25](msg/DetectedObject.msg#L24-L25) | `* z / fx` | 실제 환산은 `z / ((fx + fy) / 2)` |
| 6 | [DetectOnce.srv#L6](srv/DetectOnce.srv#L6) | 반환되는 모든 원소가 `transform_valid == true` | OBB 내부 깊이를 얻지 못한 검출도 `transform_valid=false` 로 응답에 포함된다. 소비자가 직접 걸러야 하며, 현재 소비자는 모두 걸러 쓴다 |
| 7 | [DetectOnce.srv#L2-L3](srv/DetectOnce.srv#L2-L3) | "최신 YOLO 검출을 집계" | 호출 시점 이후 프레임을 새로 캡처해 추론하는 트리거 방식([인지 README](../cobot_perception/README.md)) |

개선 방향은 다음과 같다.

- 주석을 구현에 맞게 정정한다(정의 변경이 아니라 재빌드 영향이 없다).
- 군집 push 를 전용 액션으로 분리하거나, 최소한 `uint8 mode` 필드를 추가해 sentinel 문자열 의존을 없앤다.
- `failure_code` 를 메시지 상수(`uint8 OK=0` …)로 선언해 서버·클라이언트가 숫자 리터럴 대신 이름을 쓰게 한다.
- 사용하지 않는 `failure_code=1` 과 서버 없는 `GetNutOrder` 는 제거하거나 용도를 확정한다.
- 좌표계가 필드 이름에만 암시돼 있으므로, `geometry_msgs/PointStamped` 로 frame 을 명시하는 방안을 검토한다.

## 10. 관련 문서

- [cobot_robot_control](../cobot_robot_control/README.md) — `PickAndPlace` 서버, `GetCurrentPose` 서버
- [cobot_task_manager](../cobot_task_manager/README.md) — `PickAndPlace`·`DetectOnce` 클라이언트, `failure_code` 대응 정책
- [cobot_perception](../cobot_perception/README.md) — `DetectOnce` 서버, `DetectedObject` 필드 산출 방법
- [아키텍처 보고서](../docs/report/02-architecture.md) · [워크플로 보고서](../docs/report/03-workflow.md)
- [ROS 2 노드 아키텍처(팀 문서)](../docs/02_ros_node_architecture.md)
