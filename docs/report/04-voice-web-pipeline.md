# 04. 음성·웹 파이프라인 상세 설계

[← 메인 README](../../README.md) · [문서 지도](README.md) · 이전: [03. 동작 흐름](03-workflow.md) · 다음: [05. 데이터 백엔드](05-data-backend.md)

대상: [`web_stt_supabase_v2/`](../../web_stt_supabase_v2/) — React 19 · Vite · TypeScript · Three.js · supabase-js · roslib.
실행 방법은 팀이 작성한 [web_stt_supabase_v2/README.md](../../web_stt_supabase_v2/README.md) 에 있다. 이 문서는 내부 구조와 설계 근거를 다룬다.

## 1. 역할

브라우저 하나가 세 가지 일을 한다.

| 역할 | 내용 | 대표 파일 |
|---|---|---|
| 대화 | 호출어 감지, 질문, 녹음, 전사, 분석, 추천 | `src/lib/voice/*` |
| 주문 | 추천 결과를 DB 에 게시하고 로봇 작업을 시작시킴 | `session.ts`, `rosbridge.ts` |
| 표시 | DB 의 세션 행을 구독해 화면·색·3D 지형으로 표현 | `useRobotSession.ts`, `lib/display/*`, `components/*` |

대화·주문과 표시는 **직접 연결돼 있지 않다.** 대화 쪽은 DB 에 쓰기만 하고, 표시 쪽은 DB 를 읽기만 한다. 그래서 같은 주소를 연 다른 브라우저(예: 고객용 화면)도 같은 화면을 본다.

```mermaid
flowchart LR
    subgraph write["쓰는 쪽"]
        orch["orchestrator.ts"]
        sess["session.ts"]
    end
    subgraph read["읽는 쪽"]
        hook["useRobotSession.ts"]
        disp["displayState.ts<br/>themeStyle.ts"]
        view["StatusPanel<br/>SceneCanvas, Terrain"]
    end
    db[("robot_session<br/>id = current")]

    orch --> sess --> db
    db -->|"Realtime UPDATE"| hook --> disp --> view
    bridge["supabase_status_bridge<br/>ROS 측"] --> db
```

## 2. 모듈 구성

| 파일 | 줄 수 | 책임 |
|---|---:|---|
| `lib/voice/orchestrator.ts` | 385 | 대화 한 사이클의 순서, 재질문, 기본값, 취소, 종료 후 초기화 |
| `lib/voice/session.ts` | 275 | 세션 행 쓰기(`publish*`), 테마 계산, 로봇 완료 대기 |
| `lib/voice/llm.ts` | 214 | gpt-4o 프롬프트와 응답 검증, 메뉴 모드 키워드 일치 |
| `lib/voice/wakeWord.ts` | 147 | Web Speech API 연속 인식으로 호출 문구 감지 |
| `lib/voice/tts.ts` | 135 | ElevenLabs 합성, 실패 시 브라우저 합성으로 대체 |
| `lib/voice/rosbridge.ts` | 131 | rosbridge 연결 재사용, `/task/start` 호출 |
| `lib/voice/recommendation.ts` | 74 | 수량 규칙 적용, 한국어 조합 문구 |
| `lib/voice/recorder.ts` | 64 | MediaRecorder 로 고정 시간 녹음 |
| `lib/voice/whisper.ts` | 40 | Whisper 전사 |
| `lib/voice/questionFlow.ts` | 25 | 질문 문구 JSON 로드 |
| `hooks/useVoiceOrchestrator.ts` | 111 | 환경 변수 읽기, 시작·정지, 단계 상태 |
| `hooks/useRobotSession.ts` | 236 | 세션 행 구독과 정규화 |
| `lib/display/displayState.ts` | 213 | 상태 → 문구·진행 단계·장면 모드 |
| `lib/display/themeStyle.ts` | 158 | 견과류 → 색 테마, 지형 색 명령 |
| `components/Terrain.tsx` 외 | 약 1,000 | Three.js 지형, 조명, 상태 패널 |

## 3. 대화 한 사이클

```mermaid
stateDiagram-v2
    [*] --> idle
    idle --> wake_detected: 호출어
    wake_detected --> asking_job
    asking_job --> listening_job: TTS 종료
    listening_job --> transcribing_job: 5초 녹음 종료
    transcribing_job --> asking_job: 분석 실패, 재질문 1회
    transcribing_job --> asking_satiety: 견과류 결정
    asking_satiety --> listening_satiety
    listening_satiety --> transcribing_satiety
    transcribing_satiety --> asking_satiety: 분석 실패, 재질문 1회
    transcribing_satiety --> recommending
    recommending --> result_ready: 조합 계산
    result_ready --> dispatching: 주문 게시, 작업 시작
    dispatching --> completed: robot_state = task_done
    dispatching --> error: robot_state = error 또는 180초 초과
    recommending --> error: 조합이 비어 있음
    completed --> idle: 5초 뒤
    error --> idle: 5초 뒤
```

화면의 진행 표시는 이 13개 상태를 6 단계로 묶는다: **호출 → 직업 질문 → 포만감 질문 → 추천 → 로봇 동작 중 → 완료**. 오류처럼 어느 단계에도 속하지 않는 상태로 잠깐 떨어져도 채워진 막대가 꺼지지 않도록, 사이클 안에서 도달한 최고 단계를 기억해 둔다(`App.tsx` 의 `progressFloor`).

## 4. 단계별 설계

### 4.1 호출어 — `wakeWord.ts`

| 항목 | 내용 |
|---|---|
| 방식 | `SpeechRecognition`(또는 `webkitSpeechRecognition`)을 `continuous`, `interimResults` 로 켜 두고, 중간 결과 문자열에 호출 문구가 **포함**되는지 본다 |
| 문구 | "hello rokey", "헬로 로키", "헤이 로키" 등 6개 (대소문자 무시) |
| 끊김 대응 | 인식이 스스로 끝나면(`onend`) 다시 시작한다. `no-speech`, `audio-capture` 오류는 무시한다 |
| 미지원 브라우저 | 취소될 때까지 끝나지 않는 대기로 대체한다(호출어 없이는 시작되지 않음) |

레거시 Python 구현은 openwakeword 의 전용 모델을 썼다. 브라우저에서 같은 모델을 돌리려면 TFLite 모델 세 개와 추론 런타임이 필요해, 문구 일치 방식으로 바꿨다. 대가로 음성이 브라우저 제공자의 인식 서비스를 거치고, Chrome·Edge 에서만 동작한다.

### 4.2 녹음과 전사 — `recorder.ts`, `whisper.ts`

- 마이크는 사이클당 한 번 열어 재사용한다. 단일 채널, 에코 제거와 잡음 억제를 켠다.
- 녹음은 **고정 5초**다. 말이 끝났는지 감지하지 않는다.
- 컨테이너는 브라우저가 지원하는 첫 형식(`webm/opus` → `webm` → `ogg/opus` → `mp4`)을 고른다.
- 전사는 `whisper-1`, 언어 `ko`.

### 4.3 분석 — `llm.ts`

두 질문에 프롬프트가 하나씩 있다. 모델은 `gpt-4o`, `temperature=0.2`, 응답 형식은 JSON 객체로 강제한다.

| 질문 | 모델에게 요구하는 출력 | 받은 뒤 검증 |
|---|---|---|
| 직업 | `recommended_nuts`(1~4종), `reasoning_message` | 4종 이름에 없는 값은 버린다. 비면 실패로 본다 |
| 포만감 | `satiety`(`low`/`normal`/`high`), `reasoning_message` | 세 값이 아니면 `normal` |

모델 출력을 그대로 믿지 않는 것이 핵심이다. 허용 목록으로 걸러 낸 뒤의 값만 주문에 들어가므로, 모델이 없는 견과류 이름을 만들어 내도 로봇에 전달되지 않는다. 호출이 실패하거나 JSON 이 깨지면 빈 추천(직업) 또는 `normal`(포만감)로 떨어진다.

**메뉴 모드**(`VITE_PROMPT_MODE=menu`)는 모델을 부르지 않는다. "1번 교사, 2번 개발자…" 식으로 묻고, 전사 결과에서 번호나 키워드를 찾는다.

| 직업 | 추천 | 포만감 | 값 |
|---|---|---|---|
| 교사 | 호두, 캐슈넛 | 적음 | `low` |
| 개발자 | 호두, 아몬드 | 보통 | `normal` |
| 운동선수 | 캐슈넛, 피스타치오 | 배부름 | `high` |
| 학생 | 호두, 아몬드 | | |

한 글자짜리 숫자 키워드("1")는 공백·문장부호로 나눈 낱말과 **통째로** 같을 때만 일치시키고, 나머지 키워드("1번", "교사" 등)는 부분 문자열로 찾는다. "12" 나 "2026" 같은 숫자 속의 "1" 이 선택으로 잘못 걸리지 않게 하려는 처리다.

### 4.4 추천 수량 — `recommendation.ts`

```
종류당 개수 = intensity_counts[포만감]     (low 3, normal 2, high 1)
조합 = 추천된 각 종류 × 종류당 개수
```

규칙은 `public/config/nut_combo_rules.json` 에 있다. 추천이 최대 4종이므로 한 주문은 1~12개다. 같은 파일의 `max_total_count`(20)는 현재 코드에서 참조하지 않는다(KI-17).

### 4.5 실패 시 기본값

| 단계 | 1차 실패 | 2차 실패 |
|---|---|---|
| 직업 | 재질문 후 다시 분석 | 4종 중 무작위 2종, 안내 문구로 알림 |
| 포만감 | 재질문 후 다시 분석 | `normal` |

"대화가 끊기지 않는 것"을 "정확한 추천"보다 앞에 둔 선택이다. 시연에서 한 번의 인식 실패로 사이클 전체가 끝나는 일을 막는다.

### 4.6 음성 합성 — `tts.ts`

```mermaid
flowchart TD
    A["speak(text)"] --> B{"ElevenLabs 키 있음"}
    B -- 없음 --> W["브라우저 speechSynthesis"]
    B -- 있음 --> C{"이번 세션에서 차단됨"}
    C -- 예 --> W
    C -- 아니오 --> D["ElevenLabs 요청"]
    D -- 성공 --> P["오디오 재생"]
    D -- "401, 402, 403, 429" --> E["차단 표시"] --> W
    D -- "그 외 오류" --> W
```

권한·결제·호출 제한 오류를 한 번 받으면 그 세션 동안 다시 시도하지 않는다. 실패가 확정된 요청에 매번 지연을 쓰지 않기 위해서다. 브라우저 합성은 새 발화가 시작되면 이전 발화를 끊는다.

### 4.7 주문 게시와 작업 시작 — `session.ts`, `rosbridge.ts`

```mermaid
sequenceDiagram
    participant O as orchestrator
    participant DB as robot_session
    participant RB as rosbridge
    participant TM as task_manager

    O->>DB: result_ready (combo, success, request_id)
    O->>O: 확인 문구 TTS
    O->>DB: dispatching
    O->>RB: /task/start 호출 (5초 한도)
    RB->>TM: Trigger
    TM->>DB: 주문 읽기
    TM-->>RB: accepted
    O->>DB: Realtime 구독 (UPDATE)
    Note over O: robot_state 가 task_done 또는 error 가 될 때까지<br/>최대 180초 대기
    DB-->>O: robot_state = task_done
    O->>DB: completed
    O->>O: 5초 대기
    O->>DB: idle 로 초기화 (robot_state 도 비움)
```

- `request_id` 는 `YYYYMMDD_HHMMSS` 형식의 시각 문자열이다.
- `/task/start` 의 응답은 "받았다"는 뜻일 뿐이다. 실제 완료는 DB 의 `robot_state` 로 안다.
- rosbridge 연결은 한 번 맺어 재사용한다. 연결 실패는 경고만 남기고 완료 대기로 넘어가므로, 결국 180초 뒤 시간 초과로 끝난다.
- `VITE_ROSBRIDGE_URL` 이 비어 있으면 시작 호출과 완료 대기를 건너뛴다(주문만 게시).
- 사이클이 끝나면 세션 행을 초기화한다. `robot_state` 를 비워 두지 않으면 다음 사이클에서 이전의 `task_done` 이 남아 색 테마와 완료 판정이 어긋난다.

### 4.8 표시 — `useRobotSession.ts`, `lib/display/*`

| 입력(세션 열) | 화면 요소 |
|---|---|
| `display_state` | 제목·부제 문구, 진행 막대, 3D 장면 모드, 조명 세기 |
| `question`, `transcript` | 질문·전사 단계에서만 부제로 표시 |
| `combo_text`, `confirm_message` | 추천 완료 단계의 부제, 하단 조합 표시 |
| `categories`, `theme` | 배경·패널·지형의 색 테마 |
| `robot_target_class` | **로봇 동작 중**일 때 지금 집는 견과류의 색으로 테마 전환 |
| `robot_state` | 완료(`task_done`)와 오류(`error`) 판정에만 사용 |
| `error` | 오류 문구 |

견과류와 색의 대응: 캐슈넛 = 노란 계열, 아몬드 = 갈색, 피스타치오 = 녹색, 호두 = 짙은 갈색. 로봇이 호두를 집는 동안 화면이 호두 색으로 바뀌는 식으로, 진행 상황을 문구가 아닌 색으로 전달한다.

<p align="center">
  <img src="../assets/web-ui-robot-working.jpg" alt="로봇 동작 중 단계의 웹 화면과 같은 시점의 로봇 촬영 영상" width="820"><br>
  <sub>"로봇 동작 중" 단계의 화면(왼쪽)과 같은 시점의 로봇(오른쪽, 시연 영상의 한 장면). 진행 막대, 전사 문장(Transcript), 추천 조합(Combo), 지금 집는 견과류(Active Nut)가 보이고, 배경과 지형이 그 견과류의 색으로 바뀌어 있다.</sub>
</p>

구독으로 받은 행은 그대로 쓰지 않고 정규화한다. 알 수 없는 상태 값은 `idle` 로, 4종이 아닌 견과류 이름은 버린다. DB 에 예상 밖 값이 들어와도 화면이 깨지지 않는다.

## 5. 환경 변수

이름만 적는다. 값은 `web_stt_supabase_v2/.env`(커밋 금지)에 둔다.

| 변수 | 필수 | 용도 |
|---|---|---|
| `VITE_SUPABASE_URL`, `VITE_SUPABASE_KEY` | 필수 | 없으면 앱이 시작 시 예외를 던진다 |
| `VITE_OPENAI_API_KEY` | 필수 | 없으면 음성 시작 시 오류 표시 |
| `VITE_ELEVENLABS_API_KEY` | 선택 | 없으면 브라우저 합성 |
| `VITE_PROMPT_MODE` | 선택 | `menu` 면 메뉴 모드, 그 외 자유 응답 |
| `VITE_TTS_ENABLED` | 선택 | `0`/`false`/`no`/`off` 면 무음 |
| `VITE_ROSBRIDGE_URL` | 선택 | 없으면 로봇 작업을 시작하지 않는다 |

## 6. 설계 결정

| 결정 | 대안 | 근거 | 대가 |
|---|---|---|---|
| 브라우저에서 전 과정 실행 | Python 흐름 + 로컬 HTTP 브리지 | 브리지 프로세스와 Python 오디오 의존성 제거, 화면과 대화가 한 코드 | 외부 API 키가 번들에 포함, rosbridge 필요 |
| 쓰기와 표시를 DB 로 분리 | React 상태로 직접 전달 | 여러 화면이 같은 상태를 봄, 로봇 측도 같은 행에 씀 | 모든 단계 전환이 네트워크 왕복 |
| 고정 5초 녹음 | 발화 종료 감지(VAD) | 구현 단순, 예측 가능한 시간 | 짧은 답에는 길고 긴 답은 잘림 |
| 모델 출력의 허용 목록 검증 | 출력 신뢰 | 없는 견과류가 주문되는 것을 원천 차단 | — |
| 실패해도 기본값으로 진행 | 실패 시 종료 | 시연 연속성 | 사용자의 뜻과 다른 주문 가능 |
| 시작 신호와 완료 신호의 분리 | 서비스 응답을 완료로 간주 | 로봇 작업은 수십 초, 서비스는 즉시 응답 | 완료 판정이 DB·브리지에 의존 |

## 7. 알려진 한계

| 항목 | 내용 | 참조 |
|---|---|---|
| 키 노출 | `VITE_` 접두 변수는 번들에 그대로 들어간다. 배포하면 OpenAI·ElevenLabs 키가 누구에게나 보인다. 로컬 시연 전용 구조다 | KI-09 |
| 쓰기 권한 | 브라우저의 공개 키로 세션 행을 쓸 수 있어야 하므로, 키를 아는 누구나 주문을 만들 수 있다 | KI-10 |
| 완료 오표시 | 보정이 끝내 실패해도 제목은 완료로 표시된다 | KI-19 |
| 시간 초과 | 큰 주문에서는 180초 한도에 걸릴 수 있다 | KI-20 |
| 자동 시험 없음 | 이 앱에는 단위·통합 테스트가 없다. `npm run lint`, `npm run build` 만 있다 | [06](06-testing.md) |
| 브라우저 제약 | 호출어는 Chrome·Edge 전용 | — |
| 진행 단계 해상도 | 로봇 측의 검출·집기·놓기·이송 구분은 DB 까지만 가고 화면 문구로는 나타나지 않는다 | — |
