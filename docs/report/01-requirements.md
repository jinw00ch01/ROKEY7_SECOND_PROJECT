# 01. 요구사항 명세

[← 메인 README](../../README.md) · [문서 지도](README.md) · 다음: [02. 아키텍처](02-architecture.md)

> 리포지토리에 별도의 요구사항 문서가 없어, 구현·설정·팀 문서에서 **역으로 도출**한 명세다.
> 각 항목 끝의 "구현 위치"가 그 근거이며, 원래 기획 의도와 다를 수 있다.

## 1. 문제 정의

### 1.1 배경

견과류를 종류별·개수별로 덜어 담는 일은 사람이 손으로 하면 단순하지만, 로봇에게는 세 가지가 동시에 어렵다.

| 어려움 | 내용 |
|---|---|
| 작고 비슷한 물체 | 아몬드·캐슈넛·피스타치오·호두는 2~4 cm 크기에 색이 비슷하고, 놓인 방향이 제각각이다 |
| 서로 붙어 있음 | 여러 알이 맞닿아 있으면 그리퍼 손가락이 옆 알을 튕겨 내거나 함께 집는다 |
| 실패가 조용함 | 이동 중에 떨어뜨려도 로봇은 "성공"으로 끝날 수 있다. 결과를 따로 확인해야 한다 |

여기에 "무엇을 몇 개 담을지"를 사람이 화면을 누르지 않고 **말로** 정하게 하는 것이 이 프로젝트의 출발점이다.

### 1.2 목표

> 사용자가 호출어로 시스템을 깨우고 두 가지 질문(직업, 포만감)에 말로 답하면,
> 시스템이 견과류 조합을 추천하고 협동로봇이 그 조합을 집어 컨베이어로 내보낸다.
> 그 과정이 화면에 실시간으로 보이고, 집지 못한 만큼은 스스로 보충한다.

### 1.3 범위

| 구분 | 내용 |
|---|---|
| 포함 | 음성 대화, 추천 규칙, 4종 견과류 검출과 3D 위치 추정, Pick & Place, 군집 분산, 컨베이어 이송, 결과 검증과 보정, 상태 표시, 재고·예외 기록 |
| 제외 | 결제, 사용자 식별·계정, 포장, 다중 로봇, 견과류 보충 자동화, 무게 계량 |
| 전제 | 견과류는 카메라 시야 안 평평한 작업면에 한 겹으로 놓여 있다. 인식 중에는 로봇이 정지해 있다 |

## 2. 이해관계자와 사용 시나리오

| 이해관계자 | 관심사 |
|---|---|
| 사용자(주문자) | 말로 주문하고, 지금 무슨 단계인지 화면으로 알고 싶다 |
| 운영자(시연 진행자) | 한 줄 명령으로 기동하고, 하드웨어가 없을 때도 흐름을 점검하고 싶다 |
| 개발자 | 인식·제어·주문을 따로 떼어 시험하고, 실패 원인을 기록에서 찾고 싶다 |

### 2.1 주 시나리오 (UC-01 음성 주문)

```mermaid
flowchart LR
    U(["사용자"]) -->|"호출어"| W["웹 UI"]
    W -->|"직업은 무엇인가요"| U
    U -->|"답변 음성"| W
    W -->|"포만감은 어느 정도인가요"| U
    U -->|"답변 음성"| W
    W -->|"추천 조합 안내"| U
    W -->|"주문 게시"| R["로봇 시스템"]
    R -->|"진행 상태"| W
    R -->|"견과류 이송"| C["컨베이어"]
    W -->|"완료 안내"| U
```

| 단계 | 사용자 | 시스템 |
|---|---|---|
| 1 | 호출어를 말한다 | 세션을 열고 안내 문구를 말한다 |
| 2 | 직업을 말한다 | 5초 녹음 → 전사 → 견과류 1~4종 추천 |
| 3 | 포만감을 말한다 | 5초 녹음 → 전사 → `low`/`normal`/`high` 판정 |
| 4 | — | 추천 조합(종류 × 개수)을 화면과 음성으로 알린다 |
| 5 | — | 주문을 게시하고 로봇 작업을 시작한다 |
| 6 | 진행 상황을 본다 | 검출 → 집기 → 놓기 → 컨베이어 이송을 반복한다 |
| 7 | — | 놓인 개수를 다시 세어 부족분을 보충한다 |
| 8 | 완료 안내를 듣는다 | 5초 뒤 대기 화면으로 돌아간다 |

### 2.2 대안·예외 흐름

| ID | 상황 | 시스템 반응 |
|---|---|---|
| UC-01a | 직업을 알아듣지 못함 | 1회 재질문, 그래도 실패하면 무작위 2종으로 진행 |
| UC-01b | 포만감을 알아듣지 못함 | 1회 재질문, 그래도 실패하면 `normal` |
| UC-01c | 집을 대상이 붙어 있음 | 그리퍼를 닫은 채 밀어 떼어 놓고 다시 인식 |
| UC-01d | 집기 실패(파지 미감지) | 같은 종류로 재시도, 한도 초과 시 그 종류는 건너뜀 |
| UC-01e | 이동 중 떨어뜨림 | 검증 라운드에서 부족분을 계산해 다시 집음 |
| UC-01f | 로봇 응답 없음 | 웹은 180초 뒤 오류 표시, 작업 관리자는 타임아웃으로 중단 |
| UC-02 | 하드웨어 없이 점검 | mock 인식·mock 로봇·mock 주문으로 전체 상태 머신 구동 |

## 3. 기능 요구사항

우선순위: **M** 필수 · **S** 중요 · **C** 선택.

| ID | 요구사항 | 우선 | 구현 위치 | 상태 |
|---|---|---|---|---|
| FR-01 | 호출어를 감지해 주문 세션을 시작한다 | M | `web_stt_supabase_v2/src/lib/voice/wakeWord.ts` | 구현 |
| FR-02 | 질문을 음성으로 말하고 5초간 답을 녹음해 텍스트로 바꾼다 | M | `tts.ts`, `recorder.ts`, `whisper.ts` | 구현 |
| FR-03 | 직업 답변에서 견과류 1~4종을, 포만감 답변에서 3단계 중 하나를 결정한다 | M | `llm.ts` (`analyzeJob`, `analyzeSatiety`) | 구현 |
| FR-04 | 네트워크 분석 없이 번호·키워드로 답하는 메뉴 모드를 제공한다 | S | `llm.ts` (`matchMenuJob`, `matchMenuSatiety`) | 구현 |
| FR-05 | 포만감이 낮을수록 종류당 개수를 늘린다(3/2/1) | M | `recommendation.ts`, `public/config/nut_combo_rules.json` | 구현 |
| FR-06 | 분석 실패 시 재질문하고, 끝내 실패하면 기본값으로 진행한다 | S | `orchestrator.ts` | 구현 |
| FR-07 | 주문을 고유 ID 와 함께 게시하고 로봇 작업을 시작시킨다 | M | `session.ts`, `rosbridge.ts` (`/task/start`) | 구현 |
| FR-08 | 같은 주문을 두 번 수행하지 않는다 | M | `cobot_task_manager/order_provider.py` (`SupabaseOrderProvider`) | 구현 |
| FR-09 | 4종 견과류를 회전 사각형으로 검출한다 | M | `cobot_object_detection/yolo_detector.py` | 구현 |
| FR-10 | 검출 결과를 로봇 베이스 좌표와 파지 각으로 변환한다 | M | `cobot_perception/perception_transform_node.py` | 구현 |
| FR-11 | 주문된 종류 중 집을 대상을 규칙에 따라 고른다 | M | `cobot_task_manager/target_selector.py` | 구현 |
| FR-12 | 접근 → 파지 → 파지 확인 → 들어올림 → 이송 → 놓기 → 복귀를 수행한다 | M | `cobot_robot_control/motion_sequence.py` | 구현 |
| FR-13 | 붙어 있는 견과류를 밀어 분산시킨 뒤 집는다 | S | `cluster_policy.py`, `execute_closed_gripper_push` | 구현 |
| FR-14 | 놓기가 끝나면 컨베이어를 일정 시간 구동한다 | M | `conveyor_controller/conveyor_serial_node.py` | 구현 |
| FR-15 | 작업 전후 개수를 비교해 부족분을 다시 집는다 | S | `task_manager_node.py` (`_remaining_from_verification`) | 구현 |
| FR-16 | 로봇 진행 상태를 화면에 실시간으로 반영한다 | M | `cobot_voice/supabase_status_bridge.py`, `useRobotSession.ts` | 부분 구현 ¹ |
| FR-17 | 집기 성공마다 재고를 차감하고 변동 이력을 남긴다 | S | `cobot_db` (`update_inventory_atomic`) | 구현 |
| FR-18 | 군집 분산 실패·개수 불일치를 예외 로그로 남긴다 | S | `task_manager_node.py` (`_db_log_exception`) | 구현 |
| FR-19 | 하드웨어 없이 전체 흐름을 구동할 수 있다 | S | `mock_perception_node.py`, `MockMotionClient`, `MockOrderProvider` | 부분 구현 ² |
| FR-20 | 진행 중인 동작을 멈출 수 있다 | M | `/robot/stop`, 액션 취소 | 부분 구현 ³ |

¹ 브리지의 상태 매핑에 `cluster_push`·`verify` 가 없어 그 구간에서는 화면이 직전 상태에 머문다(KI-01).
² mock 모드에서도 `robot_control_node` 가 `dsr_msgs2` 를 임포트하므로 Doosan 패키지가 빌드돼 있어야 한다(KI-02). mock 인식은 항상 같은 장면을 돌려주므로 검증 라운드가 주문 전량을 다시 집는다(KI-32).
³ `/robot/stop` 은 진행 중인 모션을 즉시 끊지 않고 다음 확인 지점에서 중단시킨다. 작업 관리자를 밖에서 멈추는 `/task/stop` 서비스는 없다(KI-16).

## 4. 비기능 요구사항

| ID | 분류 | 요구사항 | 달성 수단 | 확인 방법 |
|---|---|---|---|---|
| NFR-01 | 안전 | 로봇은 정해진 작업 영역 밖으로 움직이지 않는다 | 동작 전 모든 경유점 검사(`WorkspaceBounds`), 위반 시 `failure_code=5` | 단위 테스트 3건 통과 |
| NFR-02 | 안전 | 동시에 두 개의 동작 명령을 수행하지 않는다 | `_busy_lock` 으로 중복 goal 거부 | 코드 확인 |
| NFR-03 | 신뢰성 | 인식 결과는 "지금"의 장면이어야 한다 | 트리거 이후 타임스탬프의 프레임만 사용, 픽 사이 0.5 s 안정화 대기 | 팀 기록(실기) |
| NFR-04 | 신뢰성 | 단일 프레임 오검출에 흔들리지 않는다 | 5 프레임 융합(중앙값, 원형 평균), 신뢰도 0.75 이상 | 코드 확인 |
| NFR-05 | 가용성 | 클라우드 장애가 로봇 동작을 막지 않는다 | DB 호출 예외를 모두 삼키고 경고만 남김 | 코드 확인 |
| NFR-06 | 가용성 | 음성 합성 서비스가 막히면 대체 수단으로 말한다 | ElevenLabs 401/402/403/429 → 브라우저 TTS 로 전환 | 코드 확인 |
| NFR-07 | 일관성 | 재고 차감과 이력 기록은 함께 성공하거나 함께 실패한다 | 단일 RPC 트랜잭션, `CHECK (current_stock >= 0)` | SQL 확인 |
| NFR-08 | 시험 용이성 | 인식·제어·주문을 독립적으로 대체할 수 있다 | 서비스/액션 경계, mock 구현 3종, 주문 공급자 5종 | 단위 테스트 |
| NFR-09 | 운영성 | 한 명령으로 로봇 측 전체를 기동한다 | `bringup_supabase.launch.py` | 실행 매뉴얼 |
| NFR-10 | 유지보수성 | 현장 튜닝 값은 코드가 아니라 설정 파일에서 바꾼다 | `pick_offsets.yaml`, `dedup_thresholds.yaml`, 노드별 YAML | 튜닝 커밋 이력 |
| NFR-11 | 성능 | 검출 모델은 실시간 추론이 가능해야 한다 | YOLOv8n-OBB, 학습 PC 기준 약 15 ms/장 | 실험 보고서 |
| NFR-12 | 정확도 | 검출 정확도 목표 mAP@0.5 ≥ 0.97 | 실측 0.992 (test) | 실험 보고서 |
| NFR-13 | 보안 | 비밀값은 리포지토리에 올리지 않는다 | `.gitignore`, `.env.example` 분리 | **미흡** ⁴ |

⁴ 두 개의 `.env.example` 에 실제 값으로 보이는 프로젝트 URL 과 공개(publishable) 키가 들어 있고, 브라우저 번들에 외부 API 키가 포함되는 구조다(KI-09, KI-10).

## 5. 제약 조건

| 분류 | 제약 |
|---|---|
| 하드웨어 | Doosan M0609 · OnRobot RG2(Modbus TCP) · Intel RealSense(그리퍼 장착, eye-in-hand) · Arduino UNO 스텝모터 컨베이어 |
| 플랫폼 | Ubuntu 22.04 · ROS 2 Humble · CycloneDDS · `ROS_DOMAIN_ID=66` |
| 로봇 SDK | `DSR_ROBOT2` 는 프로세스 전역 노드 하나에 묶이고 내부에서 스스로 spin 한다 → 실행기 구조에 제약 |
| 브라우저 | 호출어 인식은 Web Speech API(Chrome/Edge) 의존, 마이크 권한 필요 |
| 외부 서비스 | OpenAI(Whisper, gpt-4o), ElevenLabs(선택), Supabase |
| 일정 | 2026-04-30 ~ 2026-05-13, 2주 |

## 6. 요구사항 추적표

요구사항 → 설계 문서 → 검증 근거를 한 줄로 잇는다. 검증 수준: **T** 자동 테스트 · **R** 팀 기록의 실기 확인 · **C** 코드 검토만.

| 요구사항 | 설계·구현 문서 | 검증 | 수준 |
|---|---|---|---|
| FR-01~07 | [04-voice-web-pipeline.md](04-voice-web-pipeline.md) | 팀 changelog 2026-05-10, 05-11 | R |
| FR-08 | [cobot_task_manager](../../cobot_task_manager/README.md) | `test_order_provider_db.py` (DB 공급자 경로), Supabase 경로는 코드 검토 | T / C |
| FR-09 | [cobot_object_detection](../../cobot_object_detection/README.md), [experiments](../../experiments/README.md) | test mAP@0.5 0.992, `test_model_paths.py` | T |
| FR-10 | [cobot_perception](../../cobot_perception/README.md) | 팀 문서 06 의 정성·정량 확인 | R |
| FR-11 | [cobot_task_manager](../../cobot_task_manager/README.md) | 코드 검토 | C |
| FR-12 | [cobot_robot_control](../../cobot_robot_control/README.md) | `test_motion_sequence_workspace.py`, 실기 | T / R |
| FR-13 | [cobot_task_manager](../../cobot_task_manager/README.md), 팀 문서 08 | 팀 문서 08 §7~8 | R |
| FR-14 | [conveyor_controller](../../conveyor_controller/README.md) | 수동 토픽 발행 절차 | R |
| FR-15 | [03-workflow.md](03-workflow.md), 팀 문서 07 | 팀 문서 07 §4 시나리오 | R |
| FR-16 | [05-data-backend.md](05-data-backend.md) | `test_firebase_status_bridge.py` 25 통과 / 1 실패 | T |
| FR-17~18 | [05-data-backend.md](05-data-backend.md) | SQL 검토 | C |
| FR-19 | [cobot_bringup](../../cobot_bringup/README.md) | 실행 매뉴얼 §5 | R |
| FR-20 | [cobot_robot_control](../../cobot_robot_control/README.md) | 코드 검토 | C |
| NFR-01 | [cobot_robot_control](../../cobot_robot_control/README.md) | 3 passed | T |
| NFR-12 | [experiments](../../experiments/README.md) | 실험 03, 04 | T |

검증 결과의 상세와 미검증 범위는 [06-testing.md](06-testing.md), 미충족 항목은 [08-retrospective.md](08-retrospective.md) 에 있다.
