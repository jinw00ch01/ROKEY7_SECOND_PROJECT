# cobot_voice — 로봇 진행 상태 브리지와 레거시 Python 음성 플로우

[← 메인 README](../README.md) · [프로덕트 보고서](../docs/report/README.md)

> 이 문서는 `cobot_voice` 패키지의 소스(2026-05-13 `35bb7a3` 기준)를 직접 읽고 작성한 기술 보고서다.
> 패키지 이름은 "voice" 이지만, **현재 운영 경로에서 이 패키지가 실제로 맡는 일은 음성 처리가 아니라
> ROS 진행 상태를 Supabase 로 미러링하는 브리지**다. 음성 대화 자체는 브라우저
> ([`web_stt_supabase_v2`](../web_stt_supabase_v2/README.md))로 옮겨 갔고, 이 패키지의 Python 음성 코드는
> 레거시(대체 실행 경로·검증 도구)로 남아 있다. 아래에서 **현행**과 **레거시**를 구분해 기술한다.

---

## 1. 한눈에 보기

| 구분 | 모듈 | 역할 | 운영 경로 사용 |
|---|---|---|---|
| **현행** | `supabase_status_bridge` | `/task/status`·`/task/result`·`/conveyor/place_ready` → Supabase `robot_session.current.robot_state` | 사용 (`bringup_supabase` 기본) |
| 레거시(롤백용) | `firebase_status_bridge` + `firebase_bridge` | 같은 토픽 → Firestore `/robot_session/current` | `enable_firebase_status_bridge:=true` 일 때만 |
| 레거시 | `voice_order_flow` 외 음성 모듈 | wake word → 질문(TTS) → STT → LLM 분석 → 콤보 → `latest_order.json` → `/task/start` | `scripts/voice_to_robot.py` 로만 진입 |
| 레거시 | `web_voice_bridge_server` + `voice_web_demo` | v1 웹(`web_stt_firebase`)이 호출하던 로컬 HTTP 브리지 | 미사용 |
| 레거시 | `voice_processing_node` | wake word + STT 결과를 `/voice/text` 로 발행 | 미사용 (구독자 없음) |

패키지 형태는 `ament_python` 이고 ROS 의존성은 `rclpy`, `std_msgs`, `cobot_msgs`, 실행 의존성은
`python3-dotenv`, `cobot_db` 다([package.xml](package.xml)).

---

## 2. 디렉토리 구성

```
cobot_voice/
├── cobot_voice/
│   ├── supabase_status_bridge.py   # [현행] ROS → Supabase robot_state 미러
│   ├── firebase_status_bridge.py   # [레거시] ROS → Firestore robot_state 미러
│   ├── firebase_bridge.py          # [레거시] Firestore 세션 문서 writer (큐 + 워커 스레드)
│   ├── env.py                      # .env 로딩 규칙 (COBOT_VOICE_ENV_PATH)
│   ├── voice_order_flow.py         # [레거시] 음성 주문 플로우 본체 + TTS
│   ├── keyword_extractor.py        # [레거시] gpt-4o 분석기, latest_order.json 스키마
│   ├── nut_recommendation.py       # [레거시] 콤보 계산 (포만감 → 개수)
│   ├── question_flow.py            # [레거시] 질문/안내 문구 로더
│   ├── wakeup_word.py              # [레거시] openwakeword "hello_rokey"
│   ├── mic_controller.py           # [레거시] PyAudio 마이크 스트림
│   ├── stt.py                      # [레거시] sounddevice 녹음 + Whisper
│   ├── task_manager_dispatcher.py  # [레거시] `ros2 service call /task/start`
│   ├── object_aliases.py           # [레거시] 견과류 한/영 별칭 사전
│   ├── voice_web_demo.py           # [레거시] ROS 없이 도는 데모 러너
│   ├── web_voice_bridge_server.py  # [레거시] 로컬 HTTP 브리지 (127.0.0.1:8765)
│   └── voice_processing_node.py    # [레거시] /voice/text 발행 노드
├── config/
│   ├── question_flow.json          # 질문·재질문·확인 문구
│   └── nut_combo_rules.json        # 포만감별 개수 규칙
├── resource/
│   ├── hello_rokey_8332_32.tflite  # wake word 모델
│   └── .env.example                # 환경 변수 견본 (값은 비워 둔 채 복사해 사용)
├── test_*.py                       # 단위 테스트 6개 (패키지 루트에 위치)
├── keyword_extraction.py           # 얇은 CLI 래퍼
├── voice_order_flow.py             # 얇은 CLI 래퍼
└── setup.py
```

### console_scripts ([setup.py](setup.py#L25-L33))

| 실행 이름 | 진입점 | 구분 | 기동 방법 |
|---|---|---|---|
| `supabase_status_bridge` | `supabase_status_bridge:main` | 현행 | `host_system.launch.py` 가 조건부 기동 |
| `firebase_status_bridge` | `firebase_status_bridge:main` | 레거시 | 같은 launch, 기본 꺼짐 |
| `voice_processing` | `voice_processing_node:main` | 레거시 | `ros2 run` 수동 |
| `voice_web_demo` | `voice_web_demo:main` | 레거시 | `ros2 run` 수동 |
| `web_voice_bridge_server` | `web_voice_bridge_server:main` | 레거시 | `ros2 run` 수동 |

`voice_order_flow`, `task_manager_dispatcher` 는 console_script 가 아니다.
[`scripts/voice_to_robot.py`](../scripts/README.md) 가 모듈로 import 해서 쓴다.

---

## 3. [현행] supabase_status_bridge

### 3.1 책임 경계

`task_manager_node` 는 Supabase 를 모르고 문자열 토픽만 낸다. 웹은 ROS 토픽을 모르고
`robot_session` 테이블의 Realtime 변경만 본다. 이 노드는 그 사이에서 **단방향 번역**만 한다.
주문을 읽거나(그것은 `cobot_task_manager` 의 `SupabaseOrderProvider`), 재고를 차감하지(`cobot_db`) 않는다.

```mermaid
flowchart LR
    TM["task_manager_node"] -- "/task/status<br/>std_msgs/String" --> BR["supabase_status_bridge"]
    TM -- "/task/result<br/>std_msgs/String" --> BR
    RC["robot_control_node"] -- "/conveyor/place_ready<br/>std_msgs/Bool" --> BR
    BR -- "set_robot_state()" --> DB["cobot_db.CobotDbManager"]
    DB -- "upsert id=current" --> SB[("Supabase<br/>robot_session")]
    SB -- "Realtime UPDATE" --> WEB["web_stt_supabase_v2"]
```

### 3.2 인터페이스

| 종류 | 이름 | 타입 | 비고 |
|---|---|---|---|
| 구독 | `/task/status` | `std_msgs/String` | 형식 `"<state> [<info>]"` |
| 구독 | `/task/result` | `std_msgs/String` | 형식 `"<success\|failure> [<info>]"` |
| 구독 | `/conveyor/place_ready` | `std_msgs/Bool` | False→True 에지만 사용 |
| 파라미터 | `status_topic` / `result_topic` / `place_ready_topic` | string | 위 3개 토픽 이름 재지정 |
| 파라미터 | `db_env_path` | string, 기본 `""` | 빈 값이면 `CobotDbManager` 가 CWD 의 `.env` 를 찾는다 |
| 출력 | Supabase `robot_session` (id=`current`) | upsert | 쓰는 컬럼: `robot_state`, `robot_target_class`, `error` |

파라미터 선언은 [supabase_status_bridge.py#L88-L92](cobot_voice/supabase_status_bridge.py#L88-L92),
구독은 [#L120-L122](cobot_voice/supabase_status_bridge.py#L120-L122) 에 있다.
`host_system.launch.py` 는 이 노드에 파라미터를 넘기지 않으므로 운영에서는 `db_env_path` 가 항상 빈 값이고,
자격 증명은 `bringup_supabase.launch.py` 가 프로세스 환경 변수(`SUPABASE_URL`, `SUPABASE_KEY`)로 주입한 것을 쓴다
([cobot_bringup README](../cobot_bringup/README.md) 참고).

### 3.3 상태 매핑

`/task/status` 의 첫 토큰을 웹이 이해하는 `robot_state` 값으로 바꾼다
([#L42-L51](cobot_voice/supabase_status_bridge.py#L42-L51)).

| `/task/status` 첫 토큰 (TaskState) | `robot_state` | 함께 쓰는 필드 |
|---|---|---|
| `init` | `detecting` | — |
| `detect` | `detecting` | — |
| `select_target` | `picking` | info 가 견과류 이름이면 `robot_target_class` |
| `pick_and_place` | `picking` | info 가 견과류 이름이면 `robot_target_class` |
| `done` | `task_done` | — |
| `aborted` | `error` | info 가 있으면 `error` 컬럼 |
| `safety_stop` | `error` | info 가 있으면 `error` 컬럼 |
| `idle` | (미러링 안 함) | 의도적 제외 — idle 은 웹 음성 플로우가 관리 |
| **`cluster_push`** | **(미러링 안 함)** | 매핑 표에 없음 — [§9 한계](#9-알려진-한계와-개선-방향) |
| **`verify`** | **(미러링 안 함)** | 매핑 표에 없음 — [§9 한계](#9-알려진-한계와-개선-방향) |

그 외 두 입력의 처리:

| 입력 | 조건 | 결과 |
|---|---|---|
| `/task/result` | 첫 토큰 `failure` | `robot_state=error`, `error=<info 또는 "task_failed">` |
| `/task/result` | 그 외(= `success`) | `robot_state=task_done` (+ 직전 `robot_target_class`) |
| `/conveyor/place_ready` | False→True 에지 | `placing` 과 `conveyor_moving` 을 **연속 두 번** upsert |

`_on_status` 는 [#L134-L153](cobot_voice/supabase_status_bridge.py#L134-L153),
`_on_result` 는 [#L155-L168](cobot_voice/supabase_status_bridge.py#L155-L168),
에지 처리는 [#L170-L181](cobot_voice/supabase_status_bridge.py#L170-L181) 에 있다.
마지막으로 본 견과류 이름은 `self._target_class` 에 남겨 두었다가 이후 `picking` 갱신과 `placing`/`conveyor_moving`/`task_done` 에 실어 보낸다.

### 3.4 장애 격리

이 노드의 설계 목표는 "DB 가 죽어도 로봇은 계속 돈다" 하나다.

| 실패 상황 | 동작 | 근거 |
|---|---|---|
| `cobot_db` import 실패 (supabase-py 미설치 등) | 경고 1회 후 모든 쓰기를 건너뜀 | [#L33-L36](cobot_voice/supabase_status_bridge.py#L33-L36), [#L104-L108](cobot_voice/supabase_status_bridge.py#L104-L108) |
| `CobotDbManager` 생성 실패 | 경고 후 no-op | [#L113-L118](cobot_voice/supabase_status_bridge.py#L113-L118) |
| URL/KEY 누락, 네트워크 단절, RLS 거부 | 쓰기마다 예외를 잡아 경고만 출력 | [#L190-L198](cobot_voice/supabase_status_bridge.py#L190-L198) |
| 노드 자체 크래시 | `task_manager_node`·`robot_control_node` 는 별도 프로세스라 영향 없음 | launch 구성 |

쓰기 여부와 무관하게 보낼 값은 항상 `supabase_status_bridge: robot_state=...` 로그로 남으므로,
Supabase 없이도 터미널에서 매핑 결과를 확인할 수 있다.

---

## 4. [레거시] Firebase 브리지

Supabase 마이그레이션(2026-05-11, `69e86dd`) 이전의 백엔드다. 즉시 롤백을 위해 코드와 launch 토글이 남아 있다.

- **`firebase_status_bridge.py`** — 구독·파싱·매핑 표가 Supabase 판과 동일하다
  ([#L62-L71](cobot_voice/firebase_status_bridge.py#L62-L71)). 쓰기만 `firebase_bridge.publish_robot_progress()` 로 간다.
- **`firebase_bridge.py`** — Firestore `/robot_session/current` 문서 writer.
  - 쓰기는 호출 스레드에서 하지 않고 큐에 넣은 뒤 데몬 워커 스레드가 `set(merge=True, timeout=2)` 로 처리한다
    ([#L150-L203](cobot_voice/firebase_bridge.py#L150-L203)). 음성 파이프라인이 네트워크 지연에 막히지 않게 하기 위함이다.
  - 초기화나 쓰기가 한 번 실패하면 `_FIREBASE_UNAVAILABLE` 플래그가 서고 이후 호출은 모두 조용히 무시된다
    ([#L119-L147](cobot_voice/firebase_bridge.py#L119-L147)). **프로세스를 재시작하기 전까지 복구되지 않는다.**
  - 음성 단계용 `display_state` 와 로봇 진행용 `robot_state` 를 다른 필드로 분리한다
    ([#L22-L50](cobot_voice/firebase_bridge.py#L22-L50)). 이 분리 원칙은 Supabase 스키마에도 그대로 이어졌다.

두 브리지는 "기능적 쌍둥이"로 주석되어 있지만 쓰는 필드에는 차이가 있다.

| 항목 | Firebase 판 | Supabase 판 |
|---|---|---|
| 대상 견과류 | `robot_target_class` (kwargs 에 `robot_` 접두어 자동 부여) | `robot_target_class` (직접 지정) |
| 오류 문자열 | `robot_error` | **`error`** (음성 플로우와 같은 컬럼) |
| 결과 원문 | `robot_last_result` | 기록 안 함 |
| 쓰기 방식 | 큐 + 워커 스레드(비동기) | 콜백 안에서 동기 upsert |

접두어 규칙은 [firebase_bridge.py#L337-L353](cobot_voice/firebase_bridge.py#L337-L353) 에 있다.

---

## 5. [레거시] Python 음성 플로우

### 5.1 구조

```mermaid
flowchart TD
    MIC["mic_controller<br/>PyAudio 48kHz mono"] --> WAKE["wakeup_word<br/>openwakeword hello_rokey"]
    WAKE --> FLOW["voice_order_flow<br/>run_recommendation_flow"]
    QF["question_flow.json"] --> FLOW
    FLOW -- "질문 문구" --> TTS["speak<br/>ElevenLabs 또는 spd-say"]
    FLOW --> STT["stt<br/>sounddevice 5초 + Whisper"]
    STT --> LLM["keyword_extractor<br/>JobAnalyzer / SatietyAnalyzer"]
    LLM --> COMBO["nut_recommendation<br/>build_combo"]
    COMBO --> FILE[("output/latest_order.json")]
    FLOW -- "display_state" --> FB["firebase_bridge"]
    FILE --> DISP["task_manager_dispatcher<br/>ros2 service call"]
    DISP -- "/task/start" --> TM["task_manager_node<br/>order_source=file"]
```

### 5.2 모듈별 사실

| 모듈 | 핵심 동작 | 근거 |
|---|---|---|
| `mic_controller` | 48 kHz / mono / int16, chunk 12000 으로 PyAudio 입력 스트림을 연다 | [mic_controller.py#L12-L41](cobot_voice/mic_controller.py#L12-L41) |
| `wakeup_word` | 48 kHz 청크를 `scipy.signal.resample` 로 16 kHz 로 내린 뒤 openwakeword 추론, confidence > 0.003 이면 검출 | [wakeup_word.py#L26-L40](cobot_voice/wakeup_word.py#L26-L40) |
| `stt` | sounddevice 로 5초 / 16 kHz 녹음 → 임시 wav → `whisper-1` | [stt.py#L15-L41](cobot_voice/stt.py#L15-L41) |
| `keyword_extractor` | `JobAnalyzer`·`SatietyAnalyzer` 가 gpt-4o(temperature 0.2)에 JSON 출력을 요구하고, 파싱 실패 시 각각 무작위 2종 / `normal` 로 대체 | [keyword_extractor.py#L304-L351](cobot_voice/keyword_extractor.py#L304-L351) |
| `keyword_extractor` | `latest_order.json` 스키마의 단일 생성 지점. `success = categories 와 combo 가 모두 비어 있지 않음`, `request_id = YYYYMMDD_HHMMSS` | [keyword_extractor.py#L164-L264](cobot_voice/keyword_extractor.py#L164-L264) |
| `nut_recommendation` | 추천된 견과류마다 `intensity_counts[포만감]` 개를 배정 (low 3 / normal 2 / high 1) | [nut_recommendation.py#L73-L103](cobot_voice/nut_recommendation.py#L73-L103) |
| `question_flow` | `question_flow.json` 을 소스 트리 → ament share 순으로 찾아 로드, `{combo_text}` 치환 | [question_flow.py#L17-L60](cobot_voice/question_flow.py#L17-L60) |
| `voice_order_flow` | 질문 순서·재질문·무작위 대체·Firestore 표시 갱신·dispatch 훅을 묶는 본체 | [voice_order_flow.py#L366-L513](cobot_voice/voice_order_flow.py#L366-L513) |
| `voice_order_flow.speak` | `COBOT_TTS_PROVIDER=auto` 이면 ElevenLabs 를 먼저 시도하고 실패하면 `spd-say` 로 폴백. 재생은 `ffplay` | [voice_order_flow.py#L254-L287](cobot_voice/voice_order_flow.py#L254-L287) |
| `task_manager_dispatcher` | `success=false` 주문은 거부. `subprocess.run(["ros2","service","call","/task/start",...])` 후 stdout 의 `success=True` 문자열로 판정, 타임아웃 5초 | [task_manager_dispatcher.py#L29-L79](cobot_voice/task_manager_dispatcher.py#L29-L79) |
| `web_voice_bridge_server` | `GET /health`, `POST /voice-state`·`/voice-command`·`/voice-audio/start`·`/voice-audio/stop`, 기본 `127.0.0.1:8765`, CORS `*` | [web_voice_bridge_server.py#L100-L167](cobot_voice/web_voice_bridge_server.py#L100-L167) |
| `voice_processing_node` | wake word → STT 결과를 `/voice/text`, 단계를 `/voice/status` 로 발행 | [voice_processing_node.py#L28-L66](cobot_voice/voice_processing_node.py#L28-L66) |

대화 순서는 **호출어 → 직업 질문 → 직업 답변 분석 → 포만감 질문 → 포만감 분석 → 콤보 확정 → 확인 멘트 → dispatch** 다.
직업을 파악하지 못하면 견과류 2종을 무작위로 고른다([#L433-L438](cobot_voice/voice_order_flow.py#L433-L438)).
이 순서와 문구는 브라우저 판 `orchestrator.ts` 와 같다(2026-05-08 `sunga4017` 의 직업/포만감 개편을 2026-05-11 에 v2 로 포팅).

### 5.3 왜 브라우저로 옮겨 갔는가

[2026-05-10 changelog](../docs/changelog/2026-05-10_140050.md) 가 기록한 목표는
"Python voice bridge 를 거치지 않고 브라우저가 직접 음성 흐름을 끝까지 돌리는 것"이다.
코드 구조에서 확인되는 이전 방식의 부담은 다음과 같다.

| 이전 방식의 구조 (Python) | 부담 | 브라우저 판의 대응 |
|---|---|---|
| 웹(v1)은 표시만 하고, 마이크·STT·추천·TTS·DB 쓰기는 Python 이 담당. 웹은 `127.0.0.1:8765` HTTP 브리지를 호출 | 프로세스 3개(웹·HTTP 브리지·ROS)를 같은 PC 에서 맞춰 띄워야 함 | 음성 플로우 전체를 TS 로 포팅, HTTP 브리지 제거 |
| PyAudio + 48 kHz 고정 + 호스트별 입력 장치 | 마이크·ALSA 환경에 따라 재설정 필요 | `getUserMedia` + `MediaRecorder` |
| openwakeword TFLite 모델 | 브라우저 포팅 시 모델 3종 + JS 추론 런타임 필요(`wakeWord.ts` 주석) | Web Speech API 로 호출어 문구 인식 |
| 주문 전달이 `latest_order.json` 파일 | 파일 경로를 launch 인자로 맞춰야 하고, 같은 `request_id` 재사용 시 거부됨 | `robot_session` 행(Firestore → Supabase)으로 전달 |
| dispatch 가 `ros2 service call` 서브프로세스 | 브라우저는 셸을 못 씀 | `rosbridge_websocket` + `roslib` 로 `/task/start` 호출 |

요약하면, 데모 운영자가 **브라우저 탭 하나**로 대화·표시·로봇 트리거를 모두 다루게 하려는 결정이다.
대가로 API 키가 브라우저 번들에 들어가게 되었다(상세: [음성·웹 파이프라인 보고서](../docs/report/04-voice-web-pipeline.md)).

---

## 6. 환경 변수와 설정

### 6.1 `.env` 로딩 규칙 ([env.py](cobot_voice/env.py))

1. `COBOT_VOICE_ENV_PATH` 가 설정되어 있으면 그 경로를 쓴다([#L28-L34](cobot_voice/env.py#L28-L34)).
2. 아니면 `env.py` 기준 상위의 `resource/.env` 를 쓴다. `colcon build --symlink-install` 에서는 소스 트리의
   `cobot_voice/resource/.env` 가 된다.
3. 프로세스당 한 번만 `load_dotenv` 한다([#L37-L46](cobot_voice/env.py#L37-L46)).
4. `get_required_env(name)` 은 값이 없으면 `RuntimeError` 를 낸다([#L49-L54](cobot_voice/env.py#L49-L54)).

`.env` 는 설치 대상이 아니다. `setup.py` 는 `resource/*.example` 과 `*.tflite` 만 share 로 복사한다
([setup.py#L14-L15](setup.py#L14-L15), 2026-05-07 "Avoid packaging voice secrets"). 실제 값이 든 `.env` 는 git 에도 올리지 않는다.

### 6.2 변수 목록 (이름만)

| 변수 | 쓰는 곳 | 필수 여부 |
|---|---|---|
| `SUPABASE_URL`, `SUPABASE_KEY` | `supabase_status_bridge` (→ `cobot_db`) | 현행 경로에서 필요. 없으면 no-op |
| `OPENAI_API_KEY` | 레거시 STT·LLM | 레거시 플로우에 필수 |
| `FIREBASE_SERVICE_ACCOUNT` | `firebase_bridge` | 선택(없으면 기본 자격 증명 시도) |
| `ELEVENLABS_API_KEY` (또는 `ELEVEN_LABS_API_KEY`) | 레거시 TTS | 선택(없으면 `spd-say`) |
| `ELEVENLABS_VOICE_ID`·`_MODEL_ID`·`_LANGUAGE_CODE`·`_OUTPUT_FORMAT`·`_STABILITY`·`_SIMILARITY_BOOST`·`_STYLE`·`_USE_SPEAKER_BOOST` | 레거시 TTS | 선택 |
| `COBOT_TTS_ENABLED` | 레거시 TTS on/off (`0/false/no/off` 면 끔) | 선택, 기본 켬 |
| `COBOT_TTS_PROVIDER` | `auto` / `elevenlabs` / `spd-say` | 선택, 기본 `auto` |
| `COBOT_VOICE_PROMPT_MODE` | `freeform` / `menu` | 선택, 기본 `freeform` |
| `COBOT_VOICE_ENV_PATH` | `.env` 경로 재지정 | 선택 |

### 6.3 config JSON

- **`question_flow.json`** — 키 6개: `wake_response`, `ask_job`, `ask_satiety`, `retry_job`, `retry_satiety`, `confirm_template`.
  같은 내용의 사본이 웹 쪽 `public/config/` 에도 있다(동기화는 수동).
- **`nut_combo_rules.json`** — 코드가 읽는 키는 **`intensity_counts` 하나뿐**이다(low 3 / normal 2 / high 1).
  `max_total_count`, `single_category_rules`, `composite_category_rules` 는 과거 "상태(피로·혈당·다이어트·집중) 기반" 추천의 잔재로,
  현재 `build_combo` 는 참조하지 않는다.

---

## 7. 실행·검증 방법

```bash
# [현행] 브리지만 단독 실행해 매핑 확인 (Supabase 없이도 로그로 확인 가능)
ros2 run cobot_voice supabase_status_bridge
ros2 topic pub --once /task/status std_msgs/msg/String "{data: 'pick_and_place cashew'}"
ros2 topic pub --once /conveyor/place_ready std_msgs/msg/Bool "{data: true}"
ros2 topic pub --once /task/result std_msgs/msg/String "{data: 'failure home_failed'}"
# 기대 로그: robot_state=picking robot_target_class='cashew' → placing → conveyor_moving → error error='home_failed'

# [레거시] 마이크 없이 텍스트로 추천까지만
python3 cobot_voice/keyword_extraction.py "개발자이고 배가 많이 고파요"     # OPENAI_API_KEY 필요
```

레거시 플로우를 로봇까지 잇는 방법은 [scripts/README](../scripts/README.md) 의 `voice_to_robot.py`,
운영 절차 전체는 [실행 매뉴얼](../docs/03_run_manual.md)과 [Supabase 문서](../docs/09_supabase_migration.md)를 본다.

---

## 8. 테스트

테스트 파일은 `test/` 가 아니라 **패키지 루트**에 있다. `colcon test` 가 아니라 파일별로 직접 실행했다
(2026-11-30, ROS 2 Humble 환경, `cobot_voice/` 에서 `python3 -m pytest <file>`).

| 파일 | 결과 | 비고 |
|---|---|---|
| `test_env.py` | 3 passed | `.env` 경로 규칙 |
| `test_firebase_bridge.py` | 5 passed | Firestore payload 형태, 테마 폴백 |
| `test_web_voice_bridge_server.py` | 2 passed | mode → display_state 매핑 |
| `test_firebase_status_bridge.py` | 25 passed / **1 failed** | `test_status_map_covers_every_taskstate_except_idle` |
| `test_question_flow.py` | 1 passed / **2 failed** | `ask_state`·`ask_intensity` 키를 기대 |
| `test_nut_recommendation.py` | **수집 오류** (10건 미실행) | `recommend_nuts` import 실패 |

실패 원인은 모두 **코드가 바뀌었는데 테스트가 따라가지 못한 것**이다.

1. **상태 매핑 누락** — 테스트는 "`idle` 을 뺀 모든 `TaskState` 가 매핑 표에 있어야 한다"고 검사한다.
   2026-05-09 에 `TaskState` 에 `cluster_push`·`verify` 가 추가되었으나
   ([task_state.py](../cobot_task_manager/cobot_task_manager/task_state.py)) 매핑 표는 갱신되지 않았다.
   이 실패는 테스트의 낡음이 아니라 **실제 기능 공백을 정확히 짚은 것**이다(§9-1).
2. **질문 키 이름 변경** — 2026-05-08 직업/포만감 개편으로 `question_flow.json` 의 키가
   `ask_state`/`ask_intensity` 에서 `ask_job`/`ask_satiety` 로 바뀌었다.
3. **함수 제거** — 같은 개편에서 `nut_recommendation.recommend_nuts` 가 삭제되고 `build_combo` 만 남았다.

`supabase_status_bridge` 전용 테스트는 없다. 파싱·매핑 로직이 Firebase 판과 같아 간접 검증만 된다.

---

## 9. 알려진 한계와 개선 방향

| # | 한계 | 영향 | 개선 방향 |
|---|---|---|---|
| 1 | 두 브리지 모두 `cluster_push`·`verify` 상태를 미러링하지 않음 | 군집 푸시·검증 라운드 동안 웹의 `robot_state` 가 직전 값에 머문다 | 매핑 추가(예: `cluster_push→picking`, `verify→detecting`) 또는 전용 값 신설 + 웹 표시 추가 |
| 2 | `placing` 과 `conveyor_moving` 이 같은 에지에서 연속 발행됨 | 웹은 사실상 `conveyor_moving` 만 본다 | 액션 feedback(`stage`)을 브리지가 구독해 단계 분리 |
| 3 | 검증 라운드를 다 쓰고도 부족분이 남으면 `task_manager` 가 `done` 뒤에 `failure` 결과를 낸다 → `task_done` 직후 `error` 로 덮임 | 웹 완료 판정이 순서에 의존 | 결과 토픽만으로 종료 상태를 정하거나 `done` 발행 조건 조정 |
| 4 | Supabase 판은 오류를 `error` 컬럼에 쓴다(Firebase 판은 `robot_error`) | 음성 플로우 오류와 로봇 오류가 같은 컬럼을 공유 | 컬럼 분리 |
| 5 | Supabase upsert 가 구독 콜백 안에서 동기 실행됨 | 네트워크가 느리면 이 노드의 콜백이 밀린다(로봇 노드는 영향 없음) | Firebase 판처럼 큐 + 워커 스레드 |
| 6 | `nut_combo_rules.json` 에 쓰이지 않는 규칙·예시가 남아 있고, 예시(`high` → 3개)가 실제 규칙(`high` → 1개)과 반대 | 설정 파일을 읽는 사람이 오해 | 미사용 키 삭제 |
| 7 | `voice_order_flow` 의 `menu` 모드가 절반만 동작: 질문 문구는 메뉴형으로 바뀌지만 답 해석은 항상 LLM 이며 `_match_menu_choice` 와 메뉴 키워드 표는 호출되지 않는다 | Python 판에서는 메뉴 모드로 LLM 비용을 줄일 수 없다(브라우저 판은 정상 구현) | 레거시 정리 시 제거하거나 브라우저 판과 동일하게 구현 |
| 8 | `MicConfig.device_index=6` 은 선언만 되고 `open_stream` 에 전달되지 않는다 | 주석("특정 호스트의 USB 마이크 번호로 하드코딩")과 달리 실제로는 시스템 기본 입력 장치를 쓴다 | 파라미터화하거나 필드 삭제 |
| 9 | `package.xml`/`setup.py` 에 레거시 플로우의 서드파티 의존성(openai, langchain-openai, pyaudio, sounddevice, scipy, openwakeword, firebase-admin)이 선언되어 있지 않다 | `rosdep` 만으로는 레거시 플로우를 실행할 수 없다 | 문서화 또는 extras 분리 |
| 10 | `voice_processing_node` 가 발행하는 `/voice/text` 의 구독자가 없다(`command_parser_node` 는 2026-05-07 삭제) | 죽은 경로 | console_script 제거 |
| 11 | 테스트 3개 파일이 현행 코드와 어긋나 있다(§8) | 회귀 방지망에 구멍 | 테스트 갱신 |

---

## 10. 관련 문서

- [아키텍처 보고서](../docs/report/02-architecture.md) · [E2E 워크플로](../docs/report/03-workflow.md)
- [음성·웹 파이프라인](../docs/report/04-voice-web-pipeline.md) · [데이터 백엔드](../docs/report/05-data-backend.md)
- [테스트 보고서](../docs/report/06-testing.md) · [트러블슈팅](../docs/report/07-troubleshooting.md) · [회고](../docs/report/08-retrospective.md)
- 인접 패키지: [cobot_task_manager](../cobot_task_manager/README.md) · [cobot_db](../cobot_db/README.md) · [cobot_bringup](../cobot_bringup/README.md) · [web_stt_supabase_v2](../web_stt_supabase_v2/README.md)
- 팀 문서: [Supabase 백엔드](../docs/09_supabase_migration.md) · [실행 매뉴얼](../docs/03_run_manual.md)
