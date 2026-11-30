# 06. 시험 보고서

[← 메인 README](../../README.md) · [문서 지도](README.md) · 이전: [05. 데이터 백엔드](05-data-backend.md) · 다음: [07. 문제 해결 기록](07-troubleshooting.md)

이 문서는 세 종류의 근거를 구분해서 적는다.

| 표기 | 뜻 |
|---|---|
| **실측** | 이 보고서를 쓰면서 현재 코드(`35bb7a3`)로 직접 실행해 얻은 결과 (2026-11-30) |
| **기록** | 개발 당시 팀이 문서·커밋에 남긴 실기 확인. 다시 재현하지는 않았다 |
| **미검증** | 자동 시험도 기록도 없는 범위 |

로봇·카메라·컨베이어가 없는 환경에서 작성했으므로 하드웨어가 필요한 항목은 모두 **기록**에 의존한다.

## 1. 시험 전략

```mermaid
flowchart TB
    subgraph L4["4. 시스템 시험 — 실기"]
        e2e["음성 주문 한 사이클<br/>기록"]
    end
    subgraph L3["3. 통합 시험 — mock, 스크립트"]
        mock["mock 인식 + mock 로봇 + mock 주문<br/>기록"]
        scr["pick_one, pick_all 단계 검증<br/>기록"]
    end
    subgraph L2["2. 모델 평가"]
        ml["YOLOv8-OBB 검증, 시험 분할 평가<br/>실험 보고서"]
    end
    subgraph L1["1. 단위 시험 — pytest"]
        ut["순수 로직 68건<br/>실측"]
    end
    L1 --> L2 --> L3 --> L4
```

| 수준 | 대상 | 수단 | 하드웨어 |
|---|---|---|---|
| 단위 | 경로 리졸버, 작업 영역 가드, 주문 공급자, 오프셋 로더, 상태 파싱 | `pytest` | 불필요 |
| 모델 | 검출 정확도, 미경험 촬영 세션 일반화 | Ultralytics `val` | GPU |
| 통합 | 상태 머신, 서비스·액션 연결 | mock 구현 3종, 보조 스크립트 | 불필요 또는 일부 |
| 시스템 | 음성 → 로봇 → 컨베이어 → 화면 | 수동 체크리스트 | 전부 |

## 2. 단위 시험 — 실측

### 2.1 실행 방법

```bash
source /opt/ros/humble/setup.bash
source ~/cobot_ws/install/setup.bash      # cobot_msgs 등 인터페이스 필요

cd ~/cobot_ws/src/cobot2/cobot_object_detection && python3 -m pytest test -q
cd ~/cobot_ws/src/cobot2/cobot_robot_control    && python3 -m pytest test -q
cd ~/cobot_ws/src/cobot2/cobot_task_manager     && python3 -m pytest test -q
cd ~/cobot_ws/src/cobot2/cobot_voice            && python3 -m pytest test_env.py -q   # 파일별 실행
```

`cobot_voice` 의 테스트는 `test/` 가 아니라 패키지 루트에 있다. 한 파일의 임포트 오류가 전체 수집을 멈추므로 파일별로 실행했다.

### 2.2 결과

| 패키지 | 파일 | 건수 | 통과 | 실패 | 비고 |
|---|---|---:|---:|---:|---|
| `cobot_object_detection` | `test/test_model_paths.py` | 3 | 3 | 0 | |
| `cobot_robot_control` | `test/test_motion_sequence_workspace.py` | 3 | 3 | 0 | |
| `cobot_task_manager` | `test/test_order_provider_db.py` | 5 | 5 | 0 | |
| `cobot_task_manager` | `test/test_pick_offsets.py` | 8 | 7 | 1 | F-1 |
| `cobot_voice` | `test_env.py` | 3 | 3 | 0 | |
| `cobot_voice` | `test_firebase_bridge.py` | 5 | 5 | 0 | |
| `cobot_voice` | `test_firebase_status_bridge.py` | 26 | 25 | 1 | F-2 |
| `cobot_voice` | `test_question_flow.py` | 3 | 1 | 2 | F-3 |
| `cobot_voice` | `test_web_voice_bridge_server.py` | 2 | 2 | 0 | |
| `cobot_voice` | `test_nut_recommendation.py` | 10 | — | — | 수집 오류 F-4 |
| **합계** | 10개 파일 | **68** | **54** | **4** | 미실행 10 |

### 2.3 실패 분석

네 건 모두 **코드가 바뀐 뒤 테스트가 따라가지 못한 경우**다. 그중 F-2 는 실제 기능 누락을 가리킨다.

| ID | 테스트 | 증상 | 원인 | 성격 |
|---|---|---|---|---|
| F-1 | `test_missing_file_falls_back_to_defaults` | `assert -1.0 == 0.0` | 없는 경로를 주면 로더가 다음 후보(리포지토리의 실제 `pick_offsets.yaml`)를 읽는다. 테스트는 내장 기본값을 기대한다 | 테스트의 가정 오류. 로더는 설계대로 동작 |
| F-2 | `test_status_map_covers_every_taskstate_except_idle` | 매핑에 `cluster_push`, `verify` 없음 | 두 상태가 나중에 추가됐으나 브리지 매핑은 갱신되지 않았다 | **기능 누락을 정확히 잡아낸 실패** (KI-01) |
| F-3 | `test_load_question_flow`, `test_get_message` | `ask_state` 키 없음 | 질문이 "상태"에서 "직업·포만감"으로 바뀌며 키가 `ask_job`/`ask_satiety` 가 됐다 | 테스트 미갱신 |
| F-4 | `test_nut_recommendation.py` 전체 | `ImportError: recommend_nuts` | 추천 함수가 제거되고 `build_combo` 만 남았다 | 테스트 미갱신 (레거시 모듈) |

F-2 는 주목할 만하다. 이 테스트는 "작업 관리자의 모든 상태가 화면 상태로 옮겨지는가"를 **열거형에서 직접 읽어** 검사한다. 그래서 새 상태를 추가한 사람이 브리지를 잊어도 테스트가 알려 준다. 다만 테스트가 정기적으로 실행되지 않아 경고가 묻혔다.

### 2.4 단위 시험이 보장하는 것

| 대상 | 보장 내용 |
|---|---|
| 작업 영역 가드 | 파지 좌표가 영역 밖이면 **어떤 모션 명령도 나가기 전에** `failure_code=5` 로 끝난다. 계산된 경유점(접근 높이 등)이 밖이어도 같다. 가드를 끄면 통과한다 |
| 모델 경로 | 빈 경로 → 리포지토리의 가중치, 절대 경로 → 그대로, 상대 경로 → 현재 디렉토리 기준 |
| DB 주문 공급자 | 개수 수신, 서비스 없음·실패 응답 거부, **노드를 spin 하지 않고** 타임아웃, 정지 신호로 대기 중단 |
| 오프셋 로더 | 명시 경로 > 환경 변수, 일부 키만 있으면 나머지는 기본값, 숫자가 아닌 값은 그 키만 기본값, 리포지토리의 실제 YAML 이 읽힌다 |
| 상태 파싱 | `"<state> <info>"` 문자열의 분해(매개변수화된 여러 입력), 모르는 상태는 오류로 처리, 화면 상태 열을 건드리지 않음 |

### 2.5 단위 시험이 없는 곳

| 대상 | 위험 | 비고 |
|---|---|---|
| `cluster_policy.py` | 간격·진입점·밀기 종점의 기하 계산 | 순수 함수라 시험하기 쉬운데 없다 |
| `target_selector.py` | 선별·정렬 규칙 | 순수 함수 |
| `retry_policy.py` | 실패 코드별 분기 | 순수 함수 |
| `_remaining_from_verification` | 부족분 공식 | 순수 계산 |
| `detection_postprocess.py` | 다중 프레임 융합, 원형 평균 | 순수 계산 |
| `depth_filter.py`, `handeye_transform.py`, `grasp_pose_generator.py` | 좌표 변환 | 순수 계산 |
| `SupabaseOrderProvider` | 주문 검증·중복 방지 | DB 객체만 대체하면 시험 가능 |
| `conveyor_serial_node.py` | 에지 검출, 명령 검증 | 직렬 포트 대체 필요 |
| `web_stt_supabase_v2` | 전부 | 시험 프레임워크 자체가 없다 |

## 3. 웹 정적 검사 — 실측

리포지토리에 `node_modules` 가 없어, 추적 파일만 임시 디렉토리로 복사한 뒤 `npm ci` 로 설치해 실행했다. 리포지토리는 건드리지 않았다.

| 검사 | 명령 | 결과 |
|---|---|---|
| 린트 | `npm run lint` | **오류 1건** — `src/lib/voice/llm.ts:178` `no-irregular-whitespace` |
| 타입 검사 + 빌드 | `npm run build` (`tsc -b && vite build`) | 통과. 703 모듈, 단일 청크 740.87 kB (gzip 201.34 kB) |

린트 오류의 위치는 낱말 분리 정규식 안의 전각 공백 문자다. 한국어 입력에서 전각 공백을 구분자로 쓰려는 **의도된 문자**이므로, 코드가 틀린 것이 아니라 규칙에 예외 주석이 빠진 것이다. 빌드 경고(청크 500 kB 초과)는 Three.js 가 한 덩어리로 묶인 탓이다.

## 4. 모델 평가 — 실험 보고서

출처: [`experiments/cobot_OD_obb_nano/experiment_03.md`](../../experiments/cobot_OD_obb_nano/experiment_03.md), [`experiments/cobot_OD_obb_small/experiment_04.md`](../../experiments/cobot_OD_obb_small/experiment_04.md). 학습 PC(RTX 5060 Laptop)에서의 결과이며 이 보고서에서 다시 돌리지는 않았다.

| 지표 | 목표 | nano (운영) | small | 판정 |
|---|---|---:|---:|---|
| test mAP@0.5 | ≥ 0.97 | 0.992 | 0.991 | 충족 |
| test mAP@0.5:0.95 | ≥ 0.78 | 0.872 | 0.894 | 충족 |
| 캐슈넛 재현율 | ≥ 0.95 | 0.980 | 0.992 | 충족 |
| 미경험 세션 mAP@0.5 | ≥ 0.90 | (분리 측정 없음) | 0.995 | small 만 확인 |
| 호두 mAP@0.5:0.95 | ≥ 0.85 | 0.816 | 0.839 | **미달** |
| 추론 시간 (imgsz 800) | — | 약 15 ms/장 | 10~16 ms/장 | — |

주의할 점 두 가지.

1. 운영 모델(nano)은 미경험 세션을 따로 떼어 평가한 적이 없다. small 의 결과로 미루어 짐작할 뿐이다.
2. 시험 분할은 학습과 **같은 촬영 환경**에서 나왔다. 조명·배경·카메라 높이가 달라졌을 때의 성능은 측정되지 않았다. 운영에서는 신뢰도 임계값을 0.75 로 높여 이 불확실성을 줄였다.

<p align="center">
  <img src="../assets/obb-detection-result.png" alt="견과류 영상에 회전 사각형과 클래스, 신뢰도가 표시된 검출 결과 화면" width="480"><br>
  <sub>검출 결과 예 — 떨어져 있는 견과류는 신뢰도 0.9 이상으로 잡히고, 화면 아래 가장자리에 몰려 있는 무리에서는 0.37~0.43 까지 떨어지는 상자가 섞인다. 운영 임계값 0.75 는 이런 상자를 버린다.</sub>
</p>

상세: [experiments README](../../experiments/README.md). OBB 로 넘어가기 전의 축 정렬(AABB) 실험 곡선은 같은 문서의 [부록 A](../../experiments/README.md#부록-a-obb-이전-단계--축-정렬aabb-실험-기록)에 있다.

## 5. 통합·시스템 시험 — 기록

팀이 남긴 확인 기록을 요구사항에 대응시킨다. 이 보고서에서 재현하지 않았다.

| 항목 | 내용 | 출처 |
|---|---|---|
| mock 전체 흐름 | mock 인식·로봇·주문으로 상태가 `done` 까지 진행 | [03_run_manual.md](../03_run_manual.md) §5 |
| 단일 픽 | `pick_one.py` 로 종류별 집기 확인, z 오프셋 조정 | [scripts README](../../scripts/README.md), 커밋 `a828956` |
| 연속 픽 | `pick_all.py` 로 종류별 할당량 집기 | 커밋 `09475b5` |
| 인식 재설계 | 연속 픽에서 2~4번째 좌표 쏠림이 사라짐 | [06_perception_trigger_redesign.md](../06_perception_trigger_redesign.md) §6 |
| TCP 조회 지연 | 약 2 s → 정상화 | [changelog 2026-05-09](../changelog/2026-05-09_130418.md) §3 |
| 군집 분산 | 밀기 후 재관측·집기, 임계값 실기 조정 | [08_cluster_handling_implementation.md](../08_cluster_handling_implementation.md) §7~8 |
| 검증 라운드 | 낙하 1개 시 보정 픽 | [07_verification_and_correction_loop.md](../07_verification_and_correction_loop.md) §4 |
| 웹 → 로봇 한 사이클 | 음성 주문부터 완료 표시까지 | [changelog 2026-05-10](../changelog/2026-05-10_161649.md), [2026-05-11](../changelog/2026-05-11_154712.md) |
| 수동 점검 절차 | 정적·그래프·음성·작업 관리자·컨베이어 항목 | [04_validation_checklist.md](../04_validation_checklist.md) |

성공률·소요 시간 같은 **정량 수치는 리포지토리에 남아 있지 않다.** 몇 번 시도해 몇 번 성공했는지, 주문 한 건이 평균 몇 초 걸리는지는 기록되지 않았다.

## 6. 미검증 범위

| 범위 | 이유 |
|---|---|
| 집기 성공률, 사이클 시간 | 측정 기록 없음 |
| 5 라운드 검증 한도 도달 시의 동작 | 기록 없음. 코드상 화면이 완료로 표시될 수 있다(KI-19) |
| 클라우드 단절 중의 동작 | 예외 처리는 코드로 확인, 실제 단절 시험 기록 없음 |
| 동시 주문 | 단일 행 구조상 고려되지 않음 |
| `/robot/stop` 과 액션 취소 | 코드 확인만 |
| 조명·배경 변화에 대한 검출 강건성 | 평가 데이터 없음 |
| 12개(최대) 주문의 180초 한도 | 기록 없음(KI-20) |
| Docker 이미지 | 빌드·실행하지 않았다 |

## 7. 개선 제안

우선순위 순.

1. **실패 4건 정리** — F-2 는 브리지 매핑에 두 상태를 추가해 해결하고, F-1·F-3·F-4 는 테스트를 현재 코드에 맞춘다.
2. **순수 함수부터 시험 추가** — `cluster_policy`, `target_selector`, `retry_policy`, 부족분 공식, 융합·변환 함수. 하드웨어 없이 가능하고 실기 사고와 직결되는 부분이다.
3. **자동 실행** — 지금은 테스트를 돌리는 장치가 없다. `colcon test` 또는 저장소 CI 에서 pytest 와 `npm run lint && npm run build` 를 실행한다.
4. **실기 측정 기록** — 종류별 집기 시도·성공 횟수, 사이클 시간. `exception_logs` 와 `inventory_logs` 에서 일부 뽑을 수 있다.
5. **nano 의 미경험 세션 평가** — small 과 같은 분할로 한 번 돌리면 된다.
