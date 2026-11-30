# cobot_config — 패키지 간 공유 설정

[← 메인 README](../README.md) · [프로덕트 보고서](../docs/report/README.md)

> 코드가 없는 **설정 전용 패키지**다(`ament_cmake`, `config/` 를 `share/cobot_config/config/` 로 설치).
> YAML 7개가 들어 있지만 **런타임이 실제로 읽는 것은 2개**다. 어느 파일이 살아 있고 어느 파일이 초기 골격의 잔재인지를
> 소스(`35bb7a3`)에서 다시 확인해 정리했다.

---

## 1. 한눈에 보기 — 누가 읽는가

| 파일 | 실제 로드 | 읽는 코드 | 소비 노드 | 내용 |
|---|---|---|---|---|
| [`dedup_thresholds.yaml`](config/dedup_thresholds.yaml) | **사용** | `cobot_object_detection/dedup_thresholds.py` | `perception_transform_node`, `object_detection_node` | 다중 프레임 검출 병합용 클래스별 픽셀 거리 임계값 |
| [`pick_offsets.yaml`](config/pick_offsets.yaml) | **사용** | `cobot_task_manager/pick_offsets.py` | `task_manager_node` | 집기 좌표에 더하는 클래스별 x/y/z 보정(mm) |
| [`handeye.yaml`](config/handeye.yaml) | 미사용 | — | — | 핸드아이 행렬 파일명·깊이 보정 |
| [`object_aliases.yaml`](config/object_aliases.yaml) | 미사용 | — | — | 견과류 한/영 별칭 |
| [`policy_config.yaml`](config/policy_config.yaml) | 미사용 | — | — | 6칸 배치 정책(과일 이름) |
| [`slot_poses.yaml`](config/slot_poses.yaml) | 미사용 | — | — | 6칸 놓기 좌표 |
| [`workspace.yaml`](config/workspace.yaml) | 미사용 | — | — | 작업 영역 경계 |

"미사용" 판정 근거: 런타임 패키지(`cobot_*`, `conveyor_controller`, `scripts`, Docker 파일) 전체에서 파일명 문자열을 검색했을 때
참조가 0건이다. 다섯 파일 모두 2026-04-30 최초 골격 커밋에서 만들어졌고, `object_aliases.yaml` 만 2026-05-03 까지
수정되었을 뿐 나머지 넷은 이후 변경이 없다(§5).

`cobot_config` 를 `exec_depend` 로 선언한 패키지는 `cobot_object_detection`, `cobot_perception`, `cobot_task_manager` 셋이다.

---

## 2. 사용되는 설정

### 2.1 `dedup_thresholds.yaml`

```yaml
per_class_distance_threshold_px:
  almond: 20.0
  cashew: 20.0
  pistachio: 20.0
  walnut: 30.0
```

- **의미** — 5프레임을 연속 추론한 뒤 같은 클래스의 OBB 중심이 이 거리(px)보다 가까우면 같은 물체로 보고 병합한다.
  값이 작을수록 붙어 있는 견과류를 따로 세고, 클수록 프레임 간 흔들림에 관대해진다.
- **왜 클래스별인가** — 단일 임계값(30 px)에서는 나란히 놓인 아몬드 두 알이 하나로 합쳐졌다.
  작고 길쭉한 종류는 좁게, 크고 둥근 호두는 넓게 잡도록 분리했다(2026-05-12, `297106b`).
- **소비 지점** — [perception_transform_node.py#L154-L158](../cobot_perception/cobot_perception/perception_transform_node.py#L154-L158),
  [object_detection_node.py#L75-L79](../cobot_object_detection/cobot_object_detection/object_detection_node.py#L75-L79).
- **빠진 클래스의 대체값** — 각 노드의 ROS 파라미터 `cluster_distance_threshold_px`(기본 30.0).

### 2.2 `pick_offsets.yaml`

```yaml
per_class_x_offset_mm: { almond: 0.0,  cashew: 0.0,  pistachio: 0.0,  walnut: 0.0 }
per_class_y_offset_mm: { almond: -1.0, cashew: -0.5, pistachio: -0.5, walnut: -1 }
per_class_z_offset_mm: { almond: -2.5, cashew: -2.0, pistachio: -2.0, walnut: -2.0 }
```

(실제 파일은 블록 형식이다. 위는 값만 줄여 적은 것.)

- **의미** — 인지가 준 베이스 좌표에 **집는 순간에만** 더하는 보정이다. 놓기 좌표에는 적용하지 않는다.
  z 가 음수면 더 깊이 내려가 잡는다(미끄러짐 대응).
- **소비 지점** — 노드 시작 시 로드([task_manager_node.py#L268-L274](../cobot_task_manager/cobot_task_manager/task_manager_node.py#L268-L274)),
  목표 좌표 계산 시 적용([#L558-L560](../cobot_task_manager/cobot_task_manager/task_manager_node.py#L558-L560)).
- **빠진 키의 대체값** — 로더 내장 기본값 `DEFAULT_OFFSETS_MM`: x·y 는 전부 0.0, z 는 호두만 -1.0 이고 나머지 0.0.

---

## 3. 리졸버 — 파일을 찾는 순서

두 로더는 같은 4단계 탐색을 쓴다
([dedup_thresholds.py#L41-L70](../cobot_object_detection/cobot_object_detection/dedup_thresholds.py#L41-L70),
[pick_offsets.py#L54-L84](../cobot_task_manager/cobot_task_manager/pick_offsets.py#L54-L84)).

```mermaid
flowchart TD
    A["1. 명시 경로<br/>ROS 파라미터"] -->|"없거나 파일 아님"| B["2. 환경 변수"]
    B -->|"없거나 파일 아님"| C["3. ament share<br/>install 된 cobot_config"]
    C -->|"없거나 파일 아님"| D["4. 소스 트리<br/>로더 파일 기준 상위의 cobot_config"]
    D -->|"없음"| E["내장 기본값 + 경고 로그"]
    A -->|"파일 있음"| OK["그 파일 사용"]
    B -->|"파일 있음"| OK
    C -->|"파일 있음"| OK
    D -->|"파일 있음"| OK
```

| 단계 | `dedup_thresholds.yaml` | `pick_offsets.yaml` |
|---|---|---|
| 1. ROS 파라미터 | `dedup_thresholds_path` (기본 `""`) | `pick_offsets_path` (기본 `""`) |
| 2. 환경 변수 | `COBOT_DEDUP_THRESHOLDS_PATH` | `COBOT_PICK_OFFSETS_PATH` |
| 3. ament share | `share/cobot_config/config/dedup_thresholds.yaml` | `share/cobot_config/config/pick_offsets.yaml` |
| 4. 소스 트리 | `<repo>/cobot_config/config/…` | 같음 |
| 최종 대체 | 모든 클래스 = `cluster_distance_threshold_px` | `DEFAULT_OFFSETS_MM` |

동작상 주의할 점:

- **"먼저 발견된 파일 하나"만 쓴다.** 여러 파일을 겹쳐 병합하지 않는다.
- **명시 경로가 틀려도 실패하지 않는다.** 조용히 다음 후보로 넘어가므로, 오타가 있으면 의도와 다른 파일이 로드된다.
  기동 로그의 `Loaded ... from <경로>` 줄로 실제 적용 파일을 확인해야 한다.
- 파일은 있는데 최상위 키가 없거나 값이 숫자가 아니면 해당 항목만 대체값으로 채우고 경고를 남긴다. 노드는 멈추지 않는다.
- 값은 **노드 시작 시 한 번** 읽는다. 실행 중 변경은 반영되지 않는다.

---

## 4. 값을 바꾼 뒤 적용하는 방법

```bash
# 1) 값 수정
$EDITOR ~/cobot_ws/src/cobot2/cobot_config/config/pick_offsets.yaml

# 2) share 반영
#    - colcon build --symlink-install 로 빌드했다면 share 의 파일이 소스의 심볼릭 링크라 재빌드가 필요 없다.
#    - 그렇지 않다면:
cd ~/cobot_ws && colcon build --packages-select cobot_config && source install/setup.bash

# 3) 소비 노드 재시작 (launch 재기동)
#    pick_offsets      → task_manager_node
#    dedup_thresholds  → perception_transform_node

# 4) 기동 로그로 확인
#    task_manager_node : "Per-class z offsets (mm): almond=-2.50, cashew=-2.00, ..."
```

재빌드 없이 한 번만 다른 값으로 시험하려면 환경 변수를 쓴다.

```bash
COBOT_PICK_OFFSETS_PATH=/tmp/try_offsets.yaml ros2 launch cobot_bringup bringup_supabase.launch.py ...
```

---

## 5. 변경 이력

`git log -- cobot_config/config/<파일>` 로 확인한 내용이다.

| 날짜 | 커밋 | 파일 | 변경 |
|---|---|---|---|
| 2026-04-30 | `7e0efe4` | 7개 중 5개 | 최초 골격. `handeye`·`policy_config`·`slot_poses`·`workspace` 는 이후 변경 없음 |
| 2026-05-07 | `9402030` | `pick_offsets` | `task_manager.yaml` 의 `per_class_z_offset_*_mm` 파라미터 4개를 대체하는 공용 파일로 신설 (호두 -1.0, 나머지 0.0) |
| 2026-05-09 | `e3bd8f0` | `pick_offsets` | 캐슈넛 z → -2.0 |
| 2026-05-11 | `75d496d` | `pick_offsets` | x·y 축 추가(y: -1.0/-0.5/-0.5/-0.5), z 전 종 -2.0 |
| 2026-05-11 | `6f930e2` | `pick_offsets` | 호두 y → -1, 아몬드 z → -2.5 |
| 2026-05-12 | `297106b` | `dedup_thresholds` | 신설 (아몬드 20 / 캐슈넛 25 / 피스타치오 20 / 호두 30) |
| 2026-05-13 | `35bb7a3` | `dedup_thresholds` | 캐슈넛 25 → 20 |

보정값이 실기 시연 직전 닷새 동안 여러 번 바뀐 것은, 이 값들이 계산이 아니라 **반복 집기 시험으로 맞춘 경험값**이기 때문이다.

---

## 6. 설계 결정과 근거

| 결정 | 대안 | 근거 | 대가 |
|---|---|---|---|
| 여러 패키지가 쓰는 값은 공용 YAML 한 곳에 둔다 | 각 노드 YAML 에 중복 기재 | 2026-05-07 이전에는 z 보정이 `task_manager.yaml` 파라미터 4개와 `scripts/pick_all.py`·`pick_one.py` 의 상수로 나뉘어 있었고, "서로 맞춰 둘 것"이라는 주석으로만 동기화했다(`9402030` 커밋 메시지) | 패키지 간 의존(`exec_depend cobot_config`)이 생긴다 |
| ROS 파라미터가 아니라 별도 로더로 읽는다 | 각 노드 `--params-file` | 스크립트·테스트 등 노드 밖에서도 같은 값을 읽을 수 있다 | 로더 코드가 두 벌(구조 동일) |
| 4단계 탐색 + 내장 기본값 | 파일 없으면 예외 | install 전 개발 환경, Docker, 테스트에서도 노드가 뜬다. 시연 중 설정 문제로 로봇이 멈추지 않는다 | 잘못된 경로가 조용히 무시된다(§3) |

---

## 7. 알려진 한계와 개선 방향

| # | 한계 | 근거 | 개선 방향 |
|---|---|---|---|
| 1 | 7개 중 5개가 죽은 설정이고, 일부는 실제 값과 다르다 | 아래 표 | 삭제하거나 실제 소비 코드에 연결. 팀의 [정리 삭제 제안서](../docs/cleanup_deletion_proposal.md) Tier B 에 올라 있음 |
| 2 | `pick_offsets.yaml` 주석이 `pick_one.py --xyz-override` 를 언급하지만 그 옵션은 없다(`--z-override` 만 존재) | [pick_offsets.yaml#L6-L8](config/pick_offsets.yaml#L6-L8), [scripts README](../scripts/README.md) | 주석 정정 |
| 3 | 같은 주석이 "빠진 키는 0.0" 이라 하지만 로더 기본값은 호두 z 가 -1.0 이다 | [pick_offsets.py#L36-L45](../cobot_task_manager/cobot_task_manager/pick_offsets.py#L36-L45) | 기본값을 0.0 으로 통일하거나 주석 정정 |
| 4 | `scripts/pick_one.py`·`pick_all.py` 는 이 파일을 읽지 않고 자체 상수를 쓴다 | [scripts README](../scripts/README.md) | 스크립트가 `load_pick_offsets()` 를 쓰도록 변경 |
| 5 | Docker(OD 전용) 이미지에는 `cobot_config` 가 들어가지 않는다 | [.dockerignore](../.dockerignore), [Dockerfile](../Dockerfile) | 컨테이너에서는 클래스별 임계값 대신 대체값(30 px)이 전 종에 적용됨을 문서화하거나 이미지에 포함 |
| 6 | 작업 영역 경계가 공용 설정이 아니라 두 노드 YAML 에 따로 있다 | `robot_control*.yaml`, `task_manager.yaml` | `workspace.yaml` 을 실제 단일 출처로 승격 |

**미사용 파일과 실제 값의 차이**

| 미사용 파일의 값 | 실제로 쓰이는 값과 위치 |
|---|---|
| `handeye.yaml` `depth_offset: -5.0` | `-35.0` — `cobot_perception/config/perception.yaml` 의 `depth_offset_mm` |
| `handeye.yaml` `matrix_file: T_gripper2camera.npy` | 같은 파일명이지만 경로는 `perception.yaml` 의 `gripper2camera_npy` 로 지정 |
| `workspace.yaml` x 200–600, y ±350, z 0–400 | x 200–700, y ±300, z 0–500(로봇 제어) / z 40–80(목표 선택) — 각 노드 YAML |
| `slot_poses.yaml` 6칸 좌표 | 놓기 지점은 하나 — `task_manager.yaml` 의 `return_xyz_mm` |
| `object_aliases.yaml` 별칭 표 | 같은 내용이 `cobot_voice/object_aliases.py` 에 하드코딩 |
| `policy_config.yaml` 과일 6칸 정책 | 대응 기능 없음 (과일 분류 예제 골격의 잔재) |

---

## 8. 관련 문서

- [아키텍처 보고서](../docs/report/02-architecture.md) · [테스트 보고서](../docs/report/06-testing.md) · [트러블슈팅](../docs/report/07-troubleshooting.md) · [회고](../docs/report/08-retrospective.md)
- 소비 패키지: [cobot_perception](../cobot_perception/README.md) · [cobot_object_detection](../cobot_object_detection/README.md) · [cobot_task_manager](../cobot_task_manager/README.md)
- 팀 문서: [ROS 노드 아키텍처 §7.5](../docs/02_ros_node_architecture.md) · [2026-05-12 changelog](../docs/changelog/2026-05-12_122118.md)
