# 프로덕트 보고서 — 문서 지도

[← 메인 README](../../README.md)

이 디렉토리는 음성 주문 견과류 Pick & Place 시스템(cobot2)을 **소프트웨어공학 산출물 순서**(요구사항 → 설계 → 구현 → 검증 → 회고)로 다시 정리한 보고서 세트다.
팀이 개발 중에 작성한 운영·설계 문서(`docs/01`~`09`)는 그대로 두고, 이 세트는 그 위에 "왜 이렇게 만들었고, 어디까지 검증됐으며, 무엇이 남았는가"를 코드 근거와 함께 덧붙인다.

## 1. 읽는 순서

| 순서 | 문서 | 답하는 질문 | 분량 기준 |
|---|---|---|---|
| 1 | [01-requirements.md](01-requirements.md) | 무엇을 만들어야 했는가. 기능·비기능 요구사항과 구현 추적표 | 요구사항 명세 |
| 2 | [02-architecture.md](02-architecture.md) | 어떤 구조로 만들었는가. 계층·배치·인터페이스·설계 결정(ADR) | 아키텍처 설계서 |
| 3 | [03-workflow.md](03-workflow.md) | 한 번의 주문이 어떻게 흘러가는가. 시퀀스·상태 머신·실패 경로 | 동작 명세 |
| 4 | [04-voice-web-pipeline.md](04-voice-web-pipeline.md) | 브라우저에서 음성이 주문이 되기까지 | 상세 설계 |
| 5 | [05-data-backend.md](05-data-backend.md) | Supabase 스키마·권한·실시간 동기화와 ROS 연동 | 상세 설계 |
| 6 | [06-testing.md](06-testing.md) | 무엇을 어떻게 검증했고 실제 결과는 어땠는가 | 시험 보고서 |
| 7 | [07-troubleshooting.md](07-troubleshooting.md) | 개발 중 만난 문제와 해결 과정 | 문제 해결 기록 |
| 8 | [08-retrospective.md](08-retrospective.md) | 결과, 알려진 이슈, 개선 로드맵, 기여 | 회고 |

## 2. 패키지별 기술 보고서

각 패키지 디렉토리의 `README.md` 가 해당 기술 영역의 상세 보고서다.

| 영역 | 문서 | 핵심 내용 |
|---|---|---|
| 인터페이스 | [cobot_msgs](../../cobot_msgs/README.md) | 액션 1 · 메시지 2 · 서비스 3 의 필드 정의와 좌표계·단위 |
| 객체 검출 | [cobot_object_detection](../../cobot_object_detection/README.md) | YOLOv8-OBB 추론, 다중 프레임 융합, 모델·임계값 리졸버 |
| 3D 인식 | [cobot_perception](../../cobot_perception/README.md) | 트리거 기반 `detect_once`, 깊이 중앙값, Hand-Eye 변환, 파지 각 |
| 로봇 제어 | [cobot_robot_control](../../cobot_robot_control/README.md) | PickAndPlace 액션 서버, 모션 시퀀스, RG2 Modbus, 작업 영역 가드 |
| 작업 관리 | [cobot_task_manager](../../cobot_task_manager/README.md) | 상태 머신, 타깃 선택, 군집 분산, 재시도·검증 라운드 |
| 음성·브리지 | [cobot_voice](../../cobot_voice/README.md) | Supabase 상태 브리지, 레거시 Python 음성 플로우 |
| 기동 | [cobot_bringup](../../cobot_bringup/README.md) | launch 구성과 인자, mock ↔ real 전환 |
| 설정 | [cobot_config](../../cobot_config/README.md) | 공유 YAML 과 탐색 순서, 실제 로드 여부 |
| 모델 학습 | [experiments](../../experiments/README.md) | 데이터셋, nano/small 비교 실험, 운영 모델 선정 |
| 데이터 수집 | [nuts_data_recording](../../nuts_data_recording/README.md) | TCP 좌표가 붙은 이미지 수집 도구 |
| 보조 도구 | [scripts](../../scripts/README.md) | 단계별 통합 검증용 스크립트 |
| 데이터베이스 | [cobot_db](../../cobot_db/README.md) *(팀 작성)* | Supabase 래퍼 API 와 스키마 적용 |
| 컨베이어 | [conveyor_controller](../../conveyor_controller/README.md) *(팀 작성)* | Arduino 시리얼 프로토콜과 트리거 규칙 |
| 웹 UI | [web_stt_supabase_v2](../../web_stt_supabase_v2/README.md) *(팀 작성)* | 브라우저 음성 UI 실행 방법 |

## 3. 팀 작성 문서와의 관계

| 팀 문서 | 성격 | 이 세트에서 보완한 점 |
|---|---|---|
| [01_system_architecture.md](../01_system_architecture.md) | 시스템 구조 설명 | 설계 결정의 대안·대가(ADR), 요구사항 추적 → [02](02-architecture.md), [01](01-requirements.md) |
| [02_ros_node_architecture.md](../02_ros_node_architecture.md) | 노드·토픽·파라미터 레퍼런스 | 패키지별 README 에서 코드 줄 단위 근거와 알고리즘 설명 |
| [03_run_manual.md](../03_run_manual.md) | 실행·운영 절차 | 메인 README 의 빠른 시작으로 요약, 상세는 원문 링크 |
| [04_validation_checklist.md](../04_validation_checklist.md) | 수동 점검 체크리스트 | 자동 테스트 실측 결과와 미검증 범위 → [06](06-testing.md) |
| [05](../05_clustered_nuts_handling.md) · [08](../08_cluster_handling_implementation.md) | 군집 처리 설계·구현 | [cobot_task_manager](../../cobot_task_manager/README.md) 에서 기하 계산 정리 |
| [06_perception_trigger_redesign.md](../06_perception_trigger_redesign.md) | 인식 재설계 보고 | [cobot_perception](../../cobot_perception/README.md) 에서 전체 변환 체인 정리 |
| [07_verification_and_correction_loop.md](../07_verification_and_correction_loop.md) | 검증 라운드 보고 | [03](03-workflow.md) 의 실패 경로와 연결 |
| [09_supabase_migration.md](../09_supabase_migration.md) | 백엔드 이전 보고 | 권한 모델 분석과 보안 관점 → [05](05-data-backend.md) |
| [changelog/](../changelog/) | 일자별 작업 기록 | 문제–원인–해결 형태로 재구성 → [07](07-troubleshooting.md) |

팀 문서 중 일부 서술은 이후 코드 변경을 반영하지 못했다. 확인된 차이는 [08-retrospective.md](08-retrospective.md) 의 알려진 이슈 표(KI-13)에 모아 두었다. 두 문서가 다르면 **코드와 이 보고서 세트가 기준**이다.

## 4. 시연 자료 (`docs/assets/`)

팀원이 정리한 [기술 문서(Notion)](https://capable-moss-bbd.notion.site/Vision-Nut-Picking-Cobot-Technical-Deep-Dive-3e046f508ab38093bb56ea6585d3b72a)의 영상과 그림을 가져와 관련 문서에 넣었다. 손글씨 메모 사진 한 장은 제외했다.

| 파일 | 내용 | 쓰인 곳 |
|---|---|---|
| `demo-end-to-end.gif` | 웹 화면과 로봇 동작을 나란히 담은 최종 시연 | [메인 README](../../README.md), [03](03-workflow.md) |
| `demo-gripper-pick.gif` | 여러 각도에서 촬영한 집기·이송 장면 | [메인 README](../../README.md), [03](03-workflow.md), [cobot_robot_control](../../cobot_robot_control/README.md) |
| `system-setup.jpg` | 로봇·작업판·컨베이어 실제 구성 | [메인 README](../../README.md), [02](02-architecture.md) |
| `architecture-overview.svg` | 네 영역으로 나눈 구성도(팀원 작성) | [02](02-architecture.md) |
| `web-ui-robot-working.jpg` | "로봇 동작 중" 단계의 웹 화면 | [04](04-voice-web-pipeline.md) |
| `supabase-inventory.png`, `supabase-inventory-logs.png` | 재고 테이블과 변경 이력 | [05](05-data-backend.md) |
| `obb-detection-result.png` | 회전 사각형 검출 결과 화면 | [메인 README](../../README.md), [06](06-testing.md), [cobot_object_detection](../../cobot_object_detection/README.md), [experiments](../../experiments/README.md) |
| `dataset-roboflow-annotated.png`, `dataset-polygon-annotation.png` | Roboflow 라벨링 화면 | [experiments](../../experiments/README.md) |
| `aabb-baseline-training.png`, `aabb-baseline-confusion-matrix.png`, `aabb-v2-training.png`, `aabb-v3-training.png` | OBB 이전 축 정렬 실험의 학습 곡선·혼동 행렬 | [experiments 부록 A](../../experiments/README.md#부록-a-obb-이전-단계--축-정렬aabb-실험-기록) |
| `demo-video-thumbnail.jpg` | [시연 영상 (YouTube)](https://youtu.be/r4ntO0uRgcE) 링크에 쓰는 그림. 발표 자료에 실린 시연 영상의 한 장면이다 | [메인 README](../../README.md) |
| `presentation/` | 프로젝트 발표 자료에서 가져온 구성도, 웹 화면, 모델 비교 그래프, 알고리즘 그림, 시연 장면 | [메인 README](../../README.md) |

`presentation/` 의 그림은 프로젝트 발표 자료(A그룹 2조)에서 가져왔다. 얼굴이 알아볼 만하게 나온 사진과 다른 곳에서 가져온 그림은 넣지 않았다.

## 5. 작성 기준

- **근거**: 모든 수치·이름은 2026-05-13 기준 `main`(`35bb7a3`) 의 소스와 설정 파일에서 확인한 값이다. 코드 기본값과 YAML 값이 다르면 둘 다 적었다.
- **검증 수준 표기**: 단위 테스트로 재현한 것, 팀 기록에 실기 확인이 남아 있는 것, 코드상으로만 확인한 것을 구분한다([06-testing.md](06-testing.md)).
- **요구사항의 출처**: 별도의 요구사항 문서가 리포지토리에 없으므로, 구현·설정·팀 문서에서 역으로 도출했다. 원래 기획 의도와 다를 수 있다.
- **비밀값**: API 키, 프로젝트 URL, 서비스 계정 파일명은 어떤 문서에도 옮겨 적지 않았다. 변수 이름만 적는다.
