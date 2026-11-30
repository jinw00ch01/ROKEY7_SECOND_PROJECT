# scripts — 단계별 통합 검증 도구

[← 메인 README](../README.md) · [프로덕트 보고서](../docs/report/README.md)

> ROS 패키지가 아니라(`COLCON_IGNORE`) 워크스페이스를 source 한 셸에서 직접 실행하는 Python 스크립트 4개다.
> 본 파이프라인(`task_manager_node`)이 완성되기 전에 **인지 → 로봇 제어 구간을 하나씩 끊어서 확인**하려고 만들었고,
> 지금도 캘리브레이션·보정값 튜닝과 장애 분리에 쓴다. 소스(`35bb7a3`)를 읽고 작성했다.

---

## 1. 한눈에 보기

| 스크립트 | 한 줄 요약 | 검증 구간 | 로봇 동작 |
|---|---|---|---|
| [`pick_one.py`](pick_one.py) | 지정한 종류 1알을 검출해 집어 놓는다 | 인지 좌표 + 집기 1회 | 있음 (`--dry-run` 이면 없음) |
| [`pick_all.py`](pick_all.py) | 종류별 수량만큼 반복해서 집는다 | 반복 안정성, 수량 처리 | 있음 |
| [`voice_to_robot.py`](voice_to_robot.py) | 텍스트/음성 → 추천 → `latest_order.json` → `/task/start` | 레거시 음성 플로우 ↔ task manager 연결 | task manager 를 통해 간접 |
| [`yolo_rqt_view.py`](yolo_rqt_view.py) | 카메라 영상에 YOLO 결과를 그려 토픽으로 낸다 | 검출 모델 육안 확인 | 없음 |

```mermaid
flowchart LR
    subgraph T["검증 도구 (이 디렉토리)"]
        Y["yolo_rqt_view"]
        P1["pick_one"]
        PA["pick_all"]
        V["voice_to_robot"]
    end
    CAM["RealSense<br/>color image"] --> Y
    Y -- "/yolo/annotated" --> RQT["rqt_image_view"]
    P1 -- "/perception/detect_once" --> PER["perception_transform_node"]
    PA -- "/perception/detect_once" --> PER
    P1 -- "/robot/pick_and_place" --> RC["robot_control_node"]
    PA -- "/robot/pick_and_place" --> RC
    V -- "latest_order.json + /task/start" --> TM["task_manager_node"]
    TM --> PER
    TM --> RC
```

`pick_one`·`pick_all` 은 **task manager 를 우회**해 인지 서비스와 로봇 액션을 직접 호출한다.
`voice_to_robot` 은 반대로 task manager 를 **거쳐서** 전체 경로를 탄다.

---

## 2. 공통 전제 조건

```bash
source /opt/ros/humble/setup.bash
source ~/cobot_ws/install/setup.bash        # cobot_msgs, cobot_object_detection, cobot_voice import 에 필요
export ROS_DOMAIN_ID=66                     # 실행 중인 노드와 같은 도메인
```

| 스크립트 | 떠 있어야 하는 것 |
|---|---|
| `pick_one`, `pick_all` | `/perception/detect_once` 서비스, `/robot/pick_and_place` 액션 서버. task manager 는 **idle 이어야** 한다(같은 로봇에 goal 이 겹치면 액션 서버가 거부한다) |
| `voice_to_robot` | `task_manager_node` 가 `order_source:=file`, `file_order_path:=<cobot_voice/output/latest_order.json 절대 경로>` 로 기동. `cobot_voice` 의 `.env` 에 `OPENAI_API_KEY` |
| `yolo_rqt_view` | RealSense 색상 토픽 `/camera/camera/color/image_raw`, `ultralytics`·`cv_bridge` |

---

## 3. `pick_one.py`

`/perception/detect_once` 를 한 번 부르고, 지정한 종류 중 `transform_valid` 인 검출에서 **물리 면적(단축×장축 mm)이 가장 큰 것**을
골라 `/robot/pick_and_place` goal 을 보낸다(동률이면 신뢰도). 액션 feedback 의 `stage` 를 줄마다 출력한다.

| 인자 | 기본값 | 설명 |
|---|---|---|
| `target_class` (위치 인자) | 필수 | `cashew` / `almond` / `pistachio` / `walnut` |
| `--z-override <mm>` | 없음 | 인지가 준 z 대신 이 값을 집기 높이로 사용 |
| `--pre-grasp-width <mm>` | `short_axis + 15` | 접근 전 그리퍼 벌림 폭 |
| `--dry-run` | 꺼짐 | 목표만 출력하고 액션을 보내지 않음 |
| `--detect-timeout <s>` | 5.0 | 서비스 대기·응답 제한 |
| `--action-timeout <s>` | 120.0 | 액션 결과 대기 제한 |

```bash
./pick_one.py cashew --dry-run              # 좌표·yaw·폭만 확인 (로봇 정지)
./pick_one.py cashew                        # 실제 집기
./pick_one.py walnut --z-override 62        # 집기 높이를 바꿔 가며 z 보정값 탐색
./pick_one.py almond --pre-grasp-width 35   # 벌림 폭 고정
```

종료 코드: `0` 성공 또는 dry-run · `1` 액션 결과 실패 · `2` 검출 실패 · `3` 해당 종류 없음 · `4` 서비스/액션 오류·중단.

`--dry-run` 은 가장 값싼 캘리브레이션 점검이다. 출력된 `base_xyz` 를 티치 펜던트의 TCP 좌표와 비교하면
핸드아이 행렬·깊이 보정이 맞는지 로봇을 움직이지 않고 볼 수 있다.

---

## 4. `pick_all.py`

검출 → 목표 선택 → 집기를 반복한다. 종류 선택은 **라운드 로빈**이다. 아직 목표 수량에 못 미친 종류 중
지금까지 집은 수가 가장 적은 종류를 고르고(동률이면 `--order` 순), 그 안에서는 면적이 가장 큰 것을 집는다
([pick_all.py#L211-L246](pick_all.py#L211-L246)).

| 인자 | 기본값 | 설명 |
|---|---|---|
| `--per-class <N>` | 없음 | `--order` 에 있는 모든 종류를 N 개씩 |
| `--counts cls=N,...` | `""` | 종류별 수량. 나열한 종류는 `--per-class` 보다 우선 |
| `--order a,b,...` | `cashew,almond,pistachio,walnut` | 대상 종류와 동률 시 우선순위 |
| `--order-file <path>` | 없음 | `latest_order.json` 의 `combo` 에서 수량을 읽음. `success=false` 나 빈 combo 는 거부. `--counts` 와 함께 쓸 수 없음 |
| `--max-picks <N>` | 12 | 총 시도 횟수 상한(안전장치) |
| `--max-failures <N>` | 3 | **연속** 실패가 이 수에 이르면 중단 |
| `--inter-pick-delay <s>` | 0.5 | 라운드 사이 대기 |
| `--z-override`, `--pre-grasp-width`, `--detect-timeout`, `--action-timeout` | `pick_one` 과 같음 | 모든 집기에 동일 적용 |

`--per-class` 와 `--counts` 를 모두 생략하면 수량 제한 없이 "보이는 것을 전부"(단, `--max-picks` 까지) 집는다.

```bash
./pick_all.py --per-class 2                          # 4종 × 2알
./pick_all.py --counts cashew=2,almond=1             # 지정 수량만
./pick_all.py --per-class 2 --counts walnut=0        # 호두 제외
./pick_all.py --order-file ~/cobot_ws/src/cobot2/cobot_voice/output/latest_order.json
```

종료 코드: `0` 1알 이상 성공하고 연속 실패 한도 미만 · `1` 그 외 · `2` Ctrl-C · `4` 인자 오류.

---

## 5. `voice_to_robot.py`

[`cobot_voice`](../cobot_voice/README.md) 의 레거시 Python 음성 플로우에 `task_manager_dispatcher` 를 dispatch 훅으로 꽂아
로봇까지 잇는 진입점이다. 브라우저 판(`web_stt_supabase_v2`)이 생기기 전의 E2E 경로이며, 팀 문서의 `voice-alias` 가 이 스크립트다.

| 인자 | 설명 |
|---|---|
| `--text "<문장>"` | 마이크·호출어 없이 문장 하나를 직업·포만감 분석기에 넣어 주문 생성 |
| `--debug` | 터미널 입력으로 대화 진행(Enter = 호출어) |
| (둘 다 생략) | 마이크 + openwakeword 호출어 + Whisper |
| `--no-dispatch` | `latest_order.json` 만 쓰고 `/task/start` 는 부르지 않음 |

`--text` 와 `--debug` 는 함께 쓸 수 없다.

```bash
./voice_to_robot.py --text "개발자이고 배가 많이 고파요" --no-dispatch   # 주문 JSON 만 확인
./voice_to_robot.py --text "교사입니다. 조금 출출해요"                    # 로봇까지
./voice_to_robot.py --debug                                               # 질문-응답을 키보드로
```

`--text` 모드는 dispatch 가 실패해도 종료 코드가 `0` 이다. 성공 여부는 출력의 `success`, `dispatched` 줄로 판단한다.
`--debug`·마이크 모드는 주문 성공 시 `0`, 아니면 `1` 이다.

---

## 6. `yolo_rqt_view.py`

RealSense 색상 영상을 구독해 YOLO-OBB 추론 결과를 그린 영상을 `/yolo/annotated` 로 낸다. `rqt_image_view` 로 본다.
운영 파이프라인은 요청 시점에만 추론하는 트리거 방식이라 **연속 영상으로 검출 상태를 볼 수단이 없는데**, 그 빈자리를 메운다.

| 항목 | 값 |
|---|---|
| 입력 / 출력 토픽 | `/camera/camera/color/image_raw` → `/yolo/annotated` |
| 구독 QoS | RELIABLE, KEEP_LAST 2 |
| 임계값 | conf 0.40, IoU 0.50 (코드 상수) |
| `--weights <path>` | 생략 시 환경 변수 `YOLO_WEIGHTS`, 그것도 없으면 `cobot_object_detection.model_paths.resolve_model_path` 의 기본 가중치 |
| 과부하 처리 | 추론 중 들어온 프레임은 버림 |

```bash
./yolo_rqt_view.py &
ros2 run rqt_image_view rqt_image_view /yolo/annotated
```

QoS 가 RELIABLE 인 이유: CycloneDDS 환경에서 BEST_EFFORT 구독으로는 RealSense 의 RELIABLE 퍼블리셔로부터 프레임을 받지 못했다
(2026-05-12 `297106b` 에서 수정, [changelog](../docs/changelog/2026-05-12_122118.md)).

---

## 7. 본 파이프라인과의 관계

스크립트는 `task_manager_node` 의 **축소판**이다. 같은 인터페이스를 쓰지만 정책은 일부만 구현한다.
스크립트로 재현되는 문제는 인지·제어 쪽, 스크립트에서는 정상인데 전체 실행에서만 나는 문제는 task manager 쪽이라는 식으로 장애를 가를 수 있다.

| 항목 | `pick_one` / `pick_all` | `task_manager_node` |
|---|---|---|
| 주문 출처 | 명령줄 인자, `--order-file` | mock / file / Supabase 등 |
| 후보 필터 | `transform_valid` 만 | + 신뢰도 ≥ 0.40, 작업 영역(z 40–80 mm 포함) |
| 목표 선택 | 면적 최대 → 신뢰도 | 면적 최대 → 신뢰도 (같은 기준) |
| 종류 순서 | 라운드 로빈 (`pick_all`) | `class_priority` 순서대로 |
| 벌림 폭 | `short_axis + 15`, 범위 제한 없음 | `short_axis + 12`, 15–80 mm 로 제한 |
| 클래스별 보정 | 스크립트 내 상수, z 만 (`pick_one` 전 종 0.0 / `pick_all` 호두 -1.0) | `cobot_config/pick_offsets.yaml` 의 x·y·z |
| 놓기 좌표 | (367, **-150**, 90) | (367, **-125**, 90) |
| 군집 푸시 | 없음 | 있음 |
| 검증 라운드 | 없음 | 있음 |
| 실패 처리 | 연속 실패 횟수로 중단 | 실패 코드별 재시도/건너뜀/중단 |
| `/task/status`·DB 기록 | 없음 (웹 화면에 진행이 보이지 않음) | 있음 |

이 구도가 실제로 버그를 드러낸 사례가 있다. 음성 경로에서는 두세 번째 집기가 실제 위치에서 y 방향으로 50–100 mm 어긋났는데
`pick_all.py` 에서는 재현되지 않았다. 차이는 `--inter-pick-delay 0.5` 하나였고, 이를 근거로 task manager 에 같은 대기
(`inter_pick_delay_sec`)를 넣어 해결했다(2026-05-07 `9133df1`, 상세는 [트러블슈팅](../docs/report/07-troubleshooting.md)).

### 변경 이력

| 날짜 | 커밋 | 내용 |
|---|---|---|
| 2026-05-06 | `a828956` | `pick_one.py` — 인지·제어 첫 통합과 함께 추가 |
| 2026-05-06 | `09475b5` | `pick_all.py` 추가, 목표 선택을 신뢰도 → **면적 기준**으로 변경 |
| 2026-05-07 | `b6cecd8` | `voice_to_robot.py`, `yolo_rqt_view.py` 추가, `pick_all --order-file` |
| 2026-05-07 | `9133df1` | 놓기 높이 70 → 90 mm (task manager 설정과 동기화) |
| 2026-05-12 | `297106b` | `yolo_rqt_view` QoS BEST_EFFORT → RELIABLE |

---

## 8. 알려진 한계와 개선 방향

| # | 한계 | 근거 | 개선 방향 |
|---|---|---|---|
| 1 | 보정값·놓기 좌표·벌림 여유가 task manager 설정과 따로 관리되어 이미 어긋나 있다(§7 표) | [pick_one.py#L32-L44](pick_one.py#L32-L44), [pick_all.py#L46-L58](pick_all.py#L46-L58) | `cobot_task_manager.pick_offsets.load_pick_offsets()` 와 노드 YAML 을 읽도록 변경 |
| 2 | `cobot_config/pick_offsets.yaml` 주석이 안내하는 `pick_one.py --xyz-override` 옵션이 없다 | `--z-override` 만 존재 | 옵션 추가 또는 주석 정정 |
| 3 | `pick_all.py` 의 docstring 은 "종류 안에서 신뢰도 최고"라 적지만 코드는 면적 최대를 고른다 | [pick_all.py#L217-L246](pick_all.py#L217-L246) | docstring 정정 |
| 4 | `voice_to_robot.py --text` 가 실패해도 `0` 을 반환한다 | [voice_to_robot.py#L60-L69](voice_to_robot.py#L60-L69) | 종료 코드에 `success`·`dispatched` 반영 |
| 5 | `voice_to_robot.py` docstring 의 예문("피곤하고 집중이 안 돼요 많이")은 예전 "상태 기반" 추천 시절 문장이다. 현재 분석기는 직업·포만감을 묻는다 | [voice_to_robot.py#L8-L11](voice_to_robot.py#L8-L11) | 예문 교체 |
| 6 | `yolo_rqt_view` 의 임계값(0.40)이 운영 값(0.75)과 달라, 화면에 보이는 박스가 실제 집기 후보와 일치하지 않는다 | [yolo_rqt_view.py#L25-L26](yolo_rqt_view.py#L25-L26), `perception.yaml` | `--conf` 인자 추가 |
| 7 | 작업 영역 검사를 스크립트가 하지 않는다 | 로봇 제어 노드의 workspace guard 에만 의존 | 스크립트에도 동일 필터 적용 |
| 8 | 자동 테스트가 없다 | — | 목표 선택·수량 계산 함수는 순수 함수라 단위 테스트 가능 |

---

## 9. 관련 문서

- [E2E 워크플로](../docs/report/03-workflow.md) · [테스트 보고서](../docs/report/06-testing.md) · [트러블슈팅](../docs/report/07-troubleshooting.md)
- 호출 대상: [cobot_perception](../cobot_perception/README.md) · [cobot_robot_control](../cobot_robot_control/README.md) · [cobot_task_manager](../cobot_task_manager/README.md) · [cobot_msgs](../cobot_msgs/README.md) · [cobot_voice](../cobot_voice/README.md)
- 팀 문서: [실행 매뉴얼 §6·§8](../docs/03_run_manual.md) · [검증 체크리스트](../docs/04_validation_checklist.md)
