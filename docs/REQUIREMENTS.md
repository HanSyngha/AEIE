# 에이아이 (AI) — 요구사항 명세서 (Requirements Specification)

> **내 폰안에 AI 만능비서, 무엇이든 도와드립니다.**

---

## 1. 프로젝트 개요 (Project Overview)

### 1.1 제품 정의
- **앱 이름**: 에이아이 (AI)
- **플랫폼**: Android (1차), iOS (추후)
- **컨셉**: Claude Code가 터미널을 자율 조종하듯, 에이아이는 사용자의 폰 전체를 자율 조종하는 AI Agent
- **핵심 가치**: 말하면 다 해주는 만능 비서. 모든 앱을 AI가 대신 실행하고, 정보를 수집/정리하는 자율 AI Agent

### 1.2 타겟 사용자
- **1차 타겟**: 40~60대 이상 (디지털 기기 사용에 어려움을 느끼는 세대)
- **2차 타겟**: 바쁜 직장인, 멀티태스킹이 필요한 사용자
- **사용자 특성**:
  - 작은 글씨 읽기 어려움 → 큰 폰트, 음성 우선 인터페이스
  - 복잡한 UI 조작 부담 → 음성 명령으로 모든 것을 처리
  - 발음이 불명확할 수 있음 → STT 성능이 핵심 (방언, 불명확한 발화 처리)
  - 존댓말 사용 → TTS가 자연스러운 존댓말로 응답

### 1.3 시장 출시 전략
| Phase | 지역 | 언어 | STT | TTS |
|-------|------|------|-----|-----|
| 1 | 한국 | 한국어 | Naver CLOVA Speech | Naver CLOVA Voice |
| 2 | 미국 | 영어 | Deepgram Nova-3 | ElevenLabs / Azure HD |
| 3 | 유럽 | 불어/독어/스페인어 | Deepgram Nova-3 | Microsoft Azure HD V2 |
| 4 | 일본 | 일본어 | Google Cloud STT | Microsoft Azure HD V2 |

> **원칙**: 언어별로 가장 성능이 좋은 STT/TTS 서비스를 사용한다. 하나의 서비스로 통일하지 않는다.

### 1.4 수익 모델

#### 1.4.1 구독 요금제

| 등급 | 가격 | AI 모델 (사용자에게 비공개) | 사용량 | 광고 |
|------|------|---------------------------|--------|------|
| **무료** | 0원 | GLM 4.6 | Dashboard % 기반 한도 | 있음 (아래 광고 정책 참조) |
| **프로** | 9,900원/월 | GLM 5 | Dashboard % 기반 한도 (무료의 5~10배) | 없음 |
| **MAX** | 29,900원/월 | GLM 5 | Dashboard % 기반 한도 (프로의 3~5배) | 없음 |

- **인앱 결제 (Google Play Billing)** 로 구독 관리. 충분히 테스트한 뒤 오픈.
- 요금제별 구체적 한도는 Dashboard 관리자가 QuotaPlan 테이블에서 설정
- 여러 모델(LLM, STT, TTS)을 혼합 사용하므로 가상화된 토큰 단위로 통합 관리

#### 1.4.2 모델 정책 (핵심 — 절대 사용자에게 노출 금지)

> **원칙**: 사용자는 어떤 AI 모델을 사용하는지 알 수 없고, 선택할 수도 없다.
> 모델 정보를 가려서 수익을 얻는 구조. 사용자는 "에이아이"라는 하나의 AI만 인식한다.

- 모델명, 버전, 제공업체 정보를 앱 UI 어디에도 표시하지 않음
- API 응답에서 모델 정보 제거 (Dashboard proxy에서 필터링)
- 설정 화면에 모델 선택 옵션 없음
- 모델 교체는 **오직 앱 버전 업데이트로만** 수행 (OTA 모델 스위칭 금지)
- 앱 코드에 모델 ID를 하드코딩:
  ```
  FREE  → BuildConfig.LLM_MODEL = "glm-4.6"
  PRO   → BuildConfig.LLM_MODEL = "glm-5"
  MAX   → BuildConfig.LLM_MODEL = "glm-5"  (한도만 다름)
  ```
- 모델 변경 시 새 앱 버전 빌드 → 스토어 업데이트 배포

#### 1.4.3 사용량 표시 정책

> **원칙**: 사용자에게는 Dashboard에서 가져오는 **% 기반 사용률만 공개**한다.

- 토큰 수, API 호출 횟수, 모델별 비용 등 내부 수치는 일절 비공개
- 앱 UI에 표시하는 정보:
  - "이번 달 사용량: **67%**" (프로그레스 바)
  - "남은 한도: **33%**"
  - 한도 초과 시: "이번 달 한도를 모두 사용했습니다. 프로로 업그레이드하시겠어요?"
- Dashboard API 응답에서 `usedPercent`, `remainPercent` 값만 앱에 전달
- 원시 토큰/호출 데이터는 Dashboard 관리자만 확인 가능

#### 1.4.4 무료 티어 광고 정책

무료 사용자에게는 반드시 광고를 노출한다. 유료 구독 시 모든 광고 제거.

| 광고 유형 | 조건 | 형태 |
|----------|------|------|
| **전면 광고 (쿼리 기반)** | 사용자 음성/텍스트 쿼리 **5회마다 1회** | 전면 인터스티셜 (15~30초, 5초 후 스킵 가능) |
| **전면 광고 (API 기반)** | 백그라운드 API 요청 누적 **100회마다 1회** | 전면 인터스티셜 (동일) |
| **배너 광고** | 메인 화면 하단 **상시 노출** | 320x50 배너 (Google AdMob) |
| **STT/TTS 광고** | 영업이익 30% 수준 달성을 위해 **STT 3회 호출당 1회** 또는 **TTS 500단어 출력당 1회** (둘 중 먼저 도달) | 전면 인터스티셜 (15~30초) |

**광고 세부 규칙**:
- 전면 광고 중에는 AI 기능 일시 정지 (광고 종료 후 재개)
- 통화 중/녹음 중에는 광고를 표시하지 않음 (통화 종료 후 큐에 쌓아서 표시)
- 긴급 상황 감지 시 (119, 112 등) 광고 비표시
- 광고 SDK: **개발 단계에서는 AdMob 테스트 광고 ID로 구현** (실 광고는 출시 직전 전환)
  - 테스트 배너: `ca-app-pub-3940256099942544/6300978111`
  - 테스트 전면: `ca-app-pub-3940256099942544/1033173712`
  - 프로덕션 전환 시: 실제 AdMob 단위 ID로 교체 + 카카오 애드핏 (한국 보조) 추가
- 광고 수익 목표: STT/TTS 운영비용의 최소 30%를 광고로 커버

**광고 → 구독 전환 유도**:
- 광고 표시 시 "광고 없이 사용하기 → 프로 구독" 버튼 항상 노출
- 월 광고 노출 50회 이상 시 "광고가 불편하시죠? 프로 구독으로 광고 없이!" 팝업 1회

---

## 2. 시스템 아키텍처 (System Architecture)

### 2.1 전체 구조

```
┌─────────────────────────────────────────────────────────┐
│                    사용자 디바이스 (Android)                │
│                                                         │
│  ┌──────────┐  ┌──────────────┐  ┌───────────────────┐  │
│  │ Voice UI │  │ Accessibility │  │  Local Encrypted  │  │
│  │ (STT/TTS)│  │   Service     │  │     Storage       │  │
│  │          │  │ (앱 제어 엔진) │  │  (녹음, 메시지,   │  │
│  └────┬─────┘  └──────┬───────┘  │   연락처 등)      │  │
│       │               │          └───────────────────┘  │
│       └───────┬───────┘                                 │
│               │                                         │
│       ┌───────▼───────┐                                 │
│       │  AI Orchestrator│ ← 핵심 두뇌: 의도 파악 + 액션 계획│
│       └───────┬───────┘                                 │
│               │ (암호화된 API 호출만)                     │
└───────────────┼─────────────────────────────────────────┘
                │
        ┌───────▼───────┐
        │  Dashboard     │  (기존 AWS 서버)
        │  API Server    │
        │                │
        │  ├─ LLM Proxy  │  (/v1/chat/completions)
        │  ├─ STT Proxy  │  (CLOVA/Deepgram/Google)
        │  ├─ TTS Proxy  │  (CLOVA/Azure/ElevenLabs)
        │  ├─ Auth       │  (Firebase Auth 연동)
        │  └─ Quota      │  (가상화된 사용량 관리)
        └───────────────┘
```

### 2.2 보안 아키텍처 (핵심 차별점)

```
[완전 로컬 전용 데이터]               [서버 전송 데이터]
──────────────────────              ──────────────────
✅ 통화 녹음 파일                    ✅ STT용 음성 스트림 (처리 후 즉시 삭제)
✅ 메시지 내용                       ✅ LLM 요청 (텍스트만, 최소한의 컨텍스트)
✅ 연락처                            ✅ TTS 요청 텍스트
✅ 앱 사용 기록                      ✅ 인증 토큰
✅ 캘린더 데이터                     ✅ 사용량 메트릭 (토큰 수만)
✅ STT 변환 결과 텍스트              ❌ 녹음 원본은 서버에 저장하지 않음
✅ AI 대화 히스토리                  ❌ 메시지 원문은 서버에 저장하지 않음
```

- **디바이스 저장소**: AES-256 암호화, Android Keystore 기반 키 관리
- **서버 통신**: TLS 1.3, Certificate Pinning
- **STT 처리 후**: 서버 측 음성 데이터 즉시 삭제 (메모리에서만 처리)
- **브랜딩 활용**: "당신의 데이터는 당신의 폰에만 있습니다" — 마케팅 핵심 메시지

### 2.3 백엔드 통합 (기존 Dashboard)

기존 Dashboard 프로젝트(~/Project/Dashboard)에 "에이아이" 서비스를 추가:

```
Dashboard API 활용:
├─ POST /api/services          → "ai" 서비스 등록
├─ POST /api/admin/models      → 사용할 LLM 모델들 등록 (serviceId 지정)
├─ POST /api/v1/chat/completions → LLM 호출 (X-Service-Id: ai)
├─ GET  /api/my-usage/quota    → 사용자 잔여 사용량 확인
└─ OAuth routes                → Firebase Auth 연동
```

**추가 개발 필요 (Dashboard 확장)**:
- STT Proxy 엔드포인트 (CLOVA/Deepgram/Google 라우팅)
- TTS Proxy 엔드포인트 (CLOVA/Azure/ElevenLabs 라우팅)
- 에이아이 전용 사용량 추적 (STT/TTS 분 단위 → 가상 토큰 환산)

---

## 3. 핵심 기능 상세 (Core Features)

### 3.1 백그라운드 상시 동작 (Always-On Background Service)

**요구사항**:
- Android Foreground Service로 항상 실행
- 배터리 최적화 예외 등록 안내 (사용자에게 설정 가이드)
- 상태바에 상시 아이콘 표시 (실행 중 알림)
- Wake Word 감지 또는 알림 기반 트리거

**구현 방식**:
```
Foreground Service
├─ NotificationListenerService (알림 모니터링)
│   ├─ 카카오톡 메시지 수신 감지
│   ├─ WhatsApp 메시지 수신 감지
│   ├─ Instagram DM 수신 감지
│   └─ SMS 수신 감지
├─ PhoneStateListener (전화 상태 모니터링)
│   ├─ 수신 전화 감지
│   ├─ 발신 전화 감지
│   └─ 통화 종료 감지
├─ AccessibilityService (앱 제어 엔진)
│   ├─ 화면 UI 트리 읽기
│   ├─ 버튼 클릭 / 텍스트 입력
│   ├─ 스크롤 / 제스처
│   └─ 앱 실행 / 전환
└─ MediaRecorder (통화 녹음)
    └─ 녹음 파일 로컬 암호화 저장
```

### 3.2 전화 기능 (Phone Call Features)

#### 3.2.1 전화 걸기
- **명령 예시**: "에이아이, 엄마한테 전화해줘"
- **흐름**:
  1. 음성 인식 → 의도 파악 ("전화 걸기")
  2. 연락처에서 "엄마" 검색 (닉네임, 관계, 이름 매칭)
  3. 매칭 결과가 여러 개면 음성으로 확인: "엄마 휴대폰으로 전화할까요?"
  4. 확인 후 전화 발신

#### 3.2.2 통화 녹음
- **녹음 법적 처리**: 사용자가 설정에서 선택
  - 옵션 A: 통화 시작 시 상대방에게 자동 안내 ("이 통화는 녹음됩니다")
  - 옵션 B: 수동 안내 (사용자가 직접 고지)
  - 옵션 C: 안내 없음 (법적 책임은 사용자에게 있음을 명시적 동의)
- **녹음 방식**: 초기 설정 시 법적 고지 화면 필수 표시 및 동의
- **저장**: 디바이스 로컬, AES-256 암호화

#### 3.2.3 통화 후 AI 처리 (핵심 기능)
```
통화 종료
    │
    ▼
[녹음 파일] → STT 변환 (서버 경유, 원본 미저장)
    │
    ▼
[텍스트 결과] → LLM 분석
    │
    ▼
AI가 통화 내용 기반으로 제안 (음성 + 푸시 알림):
    │
    ├─ "통화 내용을 노트에 추가해드릴까요?"
    │   ├─ 삼성 노트
    │   ├─ Notion
    │   ├─ Google Keep
    │   └─ 기타 (사용자가 앱 추가 가능)
    │
    ├─ "2월 28일 오후 3시 미팅을 캘린더에 추가해드릴까요?"
    │   ├─ Google Calendar
    │   ├─ Samsung Calendar
    │   └─ 기타
    │
    ├─ "할 일 목록에 '견적서 보내기'를 추가해드릴까요?"
    │   ├─ Google Tasks
    │   ├─ Samsung Reminder
    │   ├─ Todoist
    │   └─ 기타
    │
    └─ "통화 요약을 보여드릴까요?" (요약 카드 표시)
```

- **사용자 응답**: 음성으로 "응", "네", "삼성노트에 저장해줘" 등
- **대기 시간**: 30초 대기 → 응답 없으면 "나중에 확인하시겠어요?" → 추가 15초 대기 → 알림으로 전환

### 3.3 메시지(SMS/MMS) 기능

#### 3.3.1 메시지 보내기
- **명령 예시**: "에이아이, 김과장한테 문자 보내줘. 내일 회의 10시로 변경되었습니다."
- **흐름**:
  1. 의도 파악 + 수신자 확인 + 내용 확인
  2. 보내기 전 확인: "김과장님께 '내일 회의 10시로 변경되었습니다' 보낼까요?"
  3. 확인 후 SMS 발송

#### 3.3.2 메시지 수신 시 처리
```
SMS 수신
    │
    ▼
[내용 분석] → LLM이 내용 판단
    │
    ▼
통화 후속 처리와 동일한 제안 로직:
    ├─ 일정 관련 → "캘린더에 추가해드릴까요?"
    ├─ 할일 관련 → "할 일 목록에 추가해드릴까요?"
    ├─ 답장 필요 → "답장하시겠어요?"
    └─ 스팸 판단 → "스팸으로 보입니다. 차단할까요?"
```

### 3.4 카카오톡 기능

#### 3.4.1 카카오톡 확인하기
- **명령 예시**: "에이아이, 카톡 확인해줘"
- **흐름**:
  1. AccessibilityService로 카카오톡 실행
  2. 읽지 않은 메시지 목록 수집
  3. 음성으로 요약 읽어주기: "김철수님이 '내일 저녁 뭐 먹을까?' 보냈고, 회사 단톡방에 3개 새 메시지가 있습니다."

#### 3.4.2 카카오톡 정리하기
- **명령 예시**: "에이아이, 카톡 정리해줘"
- **기능**:
  - 읽지 않은 메시지 카테고리별 정리 (개인/그룹/광고)
  - 중요 메시지 하이라이트
  - 요약 리포트 음성 안내

#### 3.4.3 카카오톡 보내기
- **명령 예시**: "에이아이, 홍길동한테 카톡 보내줘. 내일 점심 같이 먹자"
- **흐름**:
  1. AccessibilityService로 카카오톡 실행
  2. 검색창에 "홍길동" 입력
  3. 채팅방 진입
  4. 메시지 입력
  5. 보내기 전 확인 (음성): "홍길동님께 '내일 점심 같이 먹자' 보낼까요?"
  6. 확인 후 전송 버튼 클릭

#### 3.4.4 카카오톡 수신 시 처리
- NotificationListenerService로 카톡 알림 감지
- 메시지 내용 추출 → LLM 분석
- 통화 후속 처리와 동일한 제안 로직 (노트/캘린더/할일/답장)

### 3.5 WhatsApp 기능
- 카카오톡과 동일한 기능 세트 (확인/정리/보내기/수신 추적)
- AccessibilityService로 WhatsApp UI 조작
- NotificationListenerService로 알림 모니터링

### 3.6 Instagram DM 기능
- DM 수신 시 알림 감지 및 내용 확인
- 읽지 않은 DM 요약 리포트
- DM 보내기 (AccessibilityService로 UI 조작)
- DM 내용 기반 후속 제안 (통화와 동일한 패턴)

---

## 4. AI 응답 시스템 (AI Response System)

### 4.1 응답 모드
사용자가 선택 가능한 2가지 모드:

| 모드 | 안내 방식 | 응답 방식 | 기본값 |
|------|----------|----------|--------|
| **음성 + 알림** | TTS 음성 안내 + 푸시 알림 | 사용자가 음성으로 응답 | ✅ Default |
| **알림 + 터치** | 푸시 알림만 | 터치로 선택 (버튼) | |

### 4.2 모드 전환 안내
- **매 앱 실행 시**: 화면 하단에 현재 모드 표시 + "모드 변경" 버튼
- **"24시간 동안 안보기"** 옵션 제공 → 24시간 후 다시 표시
- 설정 > 응답 모드에서도 변경 가능

### 4.3 제안 흐름 (공통 패턴)

모든 이벤트(통화/메시지/카톡/WhatsApp/Instagram DM)에 동일 적용:

```
이벤트 발생 (통화 종료, 메시지 수신 등)
    │
    ▼
LLM이 내용 분석 → 액션 가능 항목 추출
    │
    ▼
[음성+알림 모드]                    [알림+터치 모드]
TTS: "통화 내용 중 내일 3시          푸시 알림:
미팅이 있었습니다.                   "내일 15:00 미팅 - 캘린더 추가"
캘린더에 추가해드릴까요?"            [추가] [나중에] [무시]
    │                                    │
사용자 음성: "응"                    사용자 터치: [추가]
    │                                    │
    ▼                                    ▼
AccessibilityService로 캘린더 앱 열기 → 일정 추가 실행
    │
    ▼
완료 안내: "캘린더에 추가했습니다"
```

### 4.4 대상 앱 연동 (사용자 선택)

| 카테고리 | 지원 앱 | 연동 방식 |
|----------|---------|----------|
| **노트** | 삼성 노트, Notion, Google Keep, Apple Notes | AccessibilityService |
| **캘린더** | Google Calendar, Samsung Calendar, Outlook | AccessibilityService + ContentProvider |
| **할일** | Google Tasks, Samsung Reminder, Todoist, Things | AccessibilityService |
| **메신저** | 카카오톡, WhatsApp, Instagram DM, SMS | AccessibilityService + NotificationListener |

- 초기 설정 시 사용자가 기본 앱 선택
- 음성으로 특정 앱 지정 가능: "노션에 저장해줘" / "삼성노트에 넣어줘"

---

## 5. STT/TTS 상세 설계 (Speech Engine Design)

### 5.1 핵심 원칙
> 타겟 사용자가 나이대가 있는 분들이므로, STT/TTS 성능이 앱의 성패를 좌우한다.
> 발음이 불명확하거나 방언이 있어도 정확하게 인식해야 하고,
> TTS는 따뜻하고 명확한 존댓말로 응답해야 한다.

### 5.2 STT (Speech-to-Text) 설계

#### 5.2.1 언어별 STT 서비스 선정

| 언어 | 서비스 | 선정 이유 |
|------|--------|----------|
| **한국어** | **Naver CLOVA Speech** | 한국어 인식률 최고. 의료용어 정확도 75.1% (Google 50.9%). PSTN(전화) 최적화. 방언/불명확 발화 처리. CLOVA CareCall이 15,000+ 고령자 가구에서 검증됨. |
| **영어** | **Deepgram Nova-3** | WER 최저. 300ms 미만 지연. $0.0052/분. 키워드 프롬프팅으로 도메인 특화 가능. |
| **일본어** | **Google Cloud STT** | 일본어 지원 안정적. Neural2 모델. 스트리밍 지원. |
| **불어/독어/스페인어** | **Deepgram Nova-3** | 2025 Nova-3에서 유럽어 WER 27% 개선. 멀티언어 통합 가능. |

#### 5.2.2 STT 처리 흐름
```
[디바이스] 음성 캡처
    │
    ▼
[디바이스] 음성 스트리밍 (암호화) → [Dashboard Server]
    │                                      │
    │                              [언어 감지 → 해당 STT 서비스 라우팅]
    │                                      │
    │                              CLOVA / Deepgram / Google
    │                                      │
    │                              텍스트 결과 반환
    │                                      │
    ▼                                      ▼
[디바이스] 텍스트 수신 ← ── ── ── ── [서버: 음성 데이터 즉시 삭제]
    │
    ▼
[디바이스] 로컬 저장 (암호화)
```

#### 5.2.3 통화 녹음 STT 특화 요구사항
- 전화 음질(8kHz narrowband) 최적화된 모델 사용
- 화자 분리(Speaker Diarization): 나 vs 상대방 구분
- 장시간 통화 지원 (최대 2시간)
- 배경 소음 필터링

### 5.3 TTS (Text-to-Speech) 설계

#### 5.3.1 언어별 TTS 서비스 선정

| 언어 | 서비스 | 선정 이유 |
|------|--------|----------|
| **한국어** | **Naver CLOVA Voice** | 한국어 최고 자연스러움. CareCall 고령자 전용 음성 검증됨. 존댓말 완벽. 따뜻하고 공감적인 목소리. 100+ 음성 옵션. |
| **영어** | **ElevenLabs** (프리미엄) / **Azure HD** (일반) | ElevenLabs: 자연스러움 1위 (ELO 1097). Flash v2.5 75ms 지연. Azure: HD V2 감정 자동 감지. `<mstts:express-as style="calm">` 고령자 적합. |
| **일본어** | **Microsoft Azure HD V2** | 복수 일본어 음성. HD 품질. 감정 스타일 제어. SSML 속도 조절 신뢰성 최고. |
| **불어/독어/스페인어** | **Microsoft Azure HD V2** | 140+ 언어/로케일. 유럽어 최강. 감정 감지 + 스타일 제어. |

#### 5.3.2 고령자 최적화 TTS 요구사항
- **속도 조절**: 기본 0.85x (약간 느리게). 사용자가 0.5x~1.5x 범위에서 조절 가능
- **음성 톤**: 따뜻하고, 명확하고, 차분한 목소리 (CLOVA CareCall "친근하고 공감적인" 스타일)
- **존댓말**: 한국어는 반드시 존댓말. "~해드릴까요?", "~하겠습니다"
- **반복**: 사용자가 "다시 말해줘" 하면 같은 내용 반복
- **SSML 활용**: 중요 정보(시간, 이름)에 `<emphasis>` 태그로 강조

#### 5.3.3 TTS 처리 흐름
```
[AI Orchestrator] 응답 텍스트 생성
    │
    ▼
[Dashboard Server] → 언어별 TTS 서비스 라우팅
    │
    ▼
CLOVA Voice / Azure / ElevenLabs
    │
    ▼
음성 스트림 → [디바이스] 스피커 출력
```

---

## 6. 인증 및 사용자 관리 (Authentication)

> **참고 구현**: ~/Tripsync 프로젝트의 OAuth 구현 패턴을 기반으로 함

### 6.1 Firebase Authentication 아키텍처

```
┌─────────────────────────────────────────────────────┐
│                    로그인 흐름                         │
│                                                     │
│  [Google]  ──→ Google Sign-In SDK                   │
│                  ──→ GoogleAuthProvider.credential() │
│                  ──→ Firebase signInWithCredential() │
│                  ──→ 완료 (직접 연동, 백엔드 불필요)    │
│                                                     │
│  [카카오]  ──→ Kakao SDK loginWithKakaoTalk/Account  │
│                  ──→ ID Token 있으면:                 │
│                     OAuthProvider('oidc.kakao')      │
│                     .credential(idToken, accessToken)│
│                     ──→ Firebase signInWithCredential│
│                  ──→ ID Token 없으면 (폴백):          │
│                     Cloud Function createKakaoToken  │
│                     ──→ Firebase signInWithCustomToken│
│                                                     │
│  [네이버]  ──→ Naver Login SDK authenticate()        │
│                  ──→ NaverLoginSDK.profile() (필수)   │
│                  ──→ Cloud Function createNaverToken  │
│                  ──→ Firebase signInWithCustomToken() │
│                                                     │
│  ──→ Firebase ID Token 획득                          │
│  ──→ Dashboard API Token 교환                        │
│     POST /api/auth/firebase-exchange                 │
│  ──→ 세션 시작                                       │
└─────────────────────────────────────────────────────┘
```

### 6.2 각 Provider 구현 상세

#### 6.2.1 Google 로그인 (가장 단순)
- **SDK**: `com.google.android.gms:play-services-auth`
- **방식**: Firebase 직접 연동 (백엔드 불필요)
- **흐름**: Google Sign-In → accessToken + idToken → `GoogleAuthProvider.credential()` → Firebase
- **설정**:
  - Firebase Console에서 Android 앱 등록
  - `google-services.json` 다운로드 → `app/` 디렉토리
  - SHA-1 인증서 해시 등록 (debug + release 키스토어 모두)

#### 6.2.2 카카오 로그인 (OIDC 우선, Custom Token 폴백)
- **SDK**: `com.kakao.sdk:v2-user` (Kotlin)
- **방식**: OIDC 직접 연동 우선 → 실패 시 Cloud Function 경유
- **필수 설정**:
  - Kakao Developers Console에서 앱 등록
  - **OpenID Connect 활성화** (필수 — 없으면 ID Token 미제공)
  - Native App Key 발급
  - 플랫폼 등록: 패키지명 + 키 해시
  - `AndroidManifest.xml`:
    ```xml
    <meta-data android:name="com.kakao.sdk.AppKey"
               android:value="@string/kakao_app_key"/>
    <activity android:name="com.kakao.sdk.auth.AuthCodeHandlerActivity"
              android:exported="true">
        <intent-filter>
            <data android:scheme="kakao{NATIVE_APP_KEY}" android:host="oauth"/>
        </intent-filter>
    </activity>
    <queries><package android:name="com.kakao.talk"/></queries>
    ```
  - Firebase Console → Authentication → OIDC Provider → `oidc.kakao` 등록
- **키 해시 생성** (중요: debug/release 각각):
  ```bash
  keytool -exportcert -alias androiddebugkey \
    -keystore ~/.android/debug.keystore \
    -storepass android | openssl sha1 -binary | openssl base64
  ```

#### 6.2.3 네이버 로그인 (항상 Custom Token 경유)
- **SDK**: `com.navercorp.nid:oauth-jdk8` (Kotlin)
- **방식**: 항상 Cloud Function 경유 (네이버는 OIDC 미지원)
- **흐름**: Naver SDK authenticate → profile() → Cloud Function → Custom Token → Firebase
- **주의**: SDK가 콜백 기반이므로 Kotlin Coroutine `suspendCancellableCoroutine`으로 래핑 필요
- **필수 설정**:
  - Naver Developers Console에서 앱 등록
  - Client ID + Client Secret 발급
  - 사용 API: "네아로(네이버 로그인)" 선택
  - `AndroidManifest.xml`:
    ```xml
    <meta-data android:name="com.naver.sdk.clientId"
               android:value="@string/naver_client_id"/>
    <meta-data android:name="com.naver.sdk.clientSecret"
               android:value="@string/naver_client_secret"/>
    <meta-data android:name="com.naver.sdk.clientName"
               android:value="에이아이"/>
    <queries><package android:name="com.nhn.android.search"/></queries>
    ```

### 6.3 Cloud Function (Kakao/Naver Custom Token 생성)

Dashboard API 서버에 추가하거나 Firebase Cloud Functions로 배포:

```
createKakaoToken({ kakaoId, email, displayName, photoUrl })
  → UID: "kakao:{kakaoId}"
  → Firebase Admin createUser() 또는 getUser()
  → 프로필 업데이트 (변경 시)
  → createCustomToken(uid) 반환

createNaverToken({ naverId, email, displayName, photoUrl })
  → UID: "naver:{naverId}"
  → 동일 로직
  → createCustomToken(uid) 반환
```

- UID 패턴: `google:{uid}`, `kakao:{kakaoId}`, `naver:{naverId}` (충돌 방지)
- 첫 로그인 시 사용자 자동 생성, 이후 로그인 시 프로필 업데이트

### 6.4 Dashboard 토큰 교환

Firebase 인증 완료 후, Dashboard API와 연동:
```
1. Firebase ID Token 획득: FirebaseAuth.getInstance().currentUser.getIdToken()
2. Dashboard로 교환: POST /api/auth/firebase-exchange { firebaseToken: "..." }
3. Dashboard JWT 수신: { token: "dashboard-jwt-...", expiresIn: 86400 }
4. 이후 모든 API 호출에 Dashboard JWT 사용: Authorization: Bearer {dashboard-jwt}
```

### 6.5 인증 키/시크릿 관리
- 모든 OAuth 키는 `local.properties` 또는 `secrets.xml`에 저장 (Git 미포함)
- CI/CD 환경에서는 환경변수로 주입
- 앱에 포함되는 키 (Native App Key 등)는 난독화 + ProGuard 적용
- Cloud Function의 Firebase Admin SDK 키는 서버에만 존재

### 6.2 온보딩 흐름
```
앱 설치 → 환영 화면 (큰 글씨, 음성 안내 병행)
    │
    ▼
로그인 (Google/카카오/네이버 선택)
    │
    ▼
권한 요청 (하나씩 단계적으로, 각 권한의 이유를 음성으로 설명)
    ├─ 접근성 서비스 (앱 제어를 위해)
    ├─ 알림 접근 (메시지 확인을 위해)
    ├─ 전화 권한 (전화 걸기/녹음을 위해)
    ├─ 마이크 권한 (음성 명령을 위해)
    ├─ 연락처 접근 (연락처 검색을 위해)
    └─ 배터리 최적화 예외 (백그라운드 동작을 위해)
    │
    ▼
기본 앱 설정
    ├─ 기본 노트 앱 선택
    ├─ 기본 캘린더 앱 선택
    ├─ 기본 할일 앱 선택
    └─ 응답 모드 선택 (음성+알림 / 알림+터치)
    │
    ▼
통화 녹음 법적 고지
    ├─ 통화 녹음 관련 법률 안내
    ├─ 녹음 안내 방식 선택 (자동안내/수동안내/안내없음)
    └─ 동의 확인 (필수)
    │
    ▼
음성 테스트
    ├─ "에이아이, 안녕하세요" 테스트
    ├─ STT 정확도 확인
    └─ TTS 음성/속도 조절
    │
    ▼
설정 완료 → 메인 화면
```

---

## 7. UI/UX 설계 원칙

### 7.1 고령자 친화 디자인
- **폰트 크기**: 최소 18sp, 기본 20sp, 최대 28sp (설정에서 조절)
- **버튼 크기**: 최소 48dp x 48dp (Material Design 기준의 1.5배)
- **색상 대비**: WCAG AAA 기준 충족 (7:1 대비비)
- **아이콘**: 텍스트 라벨 항상 병행
- **애니메이션**: 최소화, 전환 효과 단순하게
- **다크모드**: 지원 (눈 피로 감소)

### 7.2 메인 화면
```
┌──────────────────────────┐
│  에이아이                  │
│  "무엇을 도와드릴까요?"    │  ← TTS로도 안내
│                          │
│  ┌──────────────────┐    │
│  │  🎤 음성 명령     │    │  ← 큰 마이크 버튼 (화면 중앙)
│  └──────────────────┘    │
│                          │
│  최근 활동:              │
│  ┌──────────────────┐    │
│  │ 📞 엄마 통화 요약  │    │
│  │ 📱 카톡 3건 미확인  │    │
│  │ 📅 내일 10시 미팅   │    │
│  └──────────────────┘    │
│                          │
│  [모드: 음성+알림 | 변경]  │  ← 모드 전환 바
│  [24시간 안보기]          │
└──────────────────────────┘
```

### 7.3 음성 인터랙션 우선
- 모든 기능은 음성으로 사용 가능해야 함
- 터치는 보조 수단 (음성이 불편한 상황용)
- 마이크 버튼을 누르지 않아도 Wake Word로 활성화 가능 (옵션)

---

## 8. Accessibility Service 설계 (앱 제어 엔진)

### 8.1 지원 앱 및 동작 매핑

| 앱 | 패키지명 | 주요 동작 |
|----|---------|----------|
| 카카오톡 | `com.kakao.talk` | 메시지 읽기/보내기/검색/채팅방 진입 |
| WhatsApp | `com.whatsapp` | 메시지 읽기/보내기/검색 |
| Instagram | `com.instagram.android` | DM 읽기/보내기 |
| 삼성 노트 | `com.samsung.android.app.notes` | 노트 생성/텍스트 입력 |
| Google Calendar | `com.google.android.calendar` | 일정 추가 |
| Samsung Calendar | `com.samsung.android.calendar` | 일정 추가 |
| Notion | `notion.id` | 페이지 생성/텍스트 입력 |
| Google Keep | `com.google.android.keep` | 메모 생성 |
| 전화 | `com.samsung.android.dialer` / 시스템 | 전화 걸기 |
| 메시지 | `com.samsung.android.messaging` / 시스템 | SMS 보내기 |

### 8.2 앱 제어 안정성
- **UI 변경 대응**: Vision LLM (스크린샷 분석)을 AccessibilityService의 보조 수단으로 활용
  - 1차: AccessibilityNodeInfo 기반 UI 트리 탐색
  - 2차 (실패 시): 스크린샷 → Vision LLM으로 요소 위치 파악
- **앱 버전 관리**: 주요 앱의 UI 변경 모니터링 자동화
- **타임아웃**: 각 액션에 10초 타임아웃, 3회 재시도 후 사용자에게 수동 안내

### 8.3 안전장치
- **결제/금융**: 결제 화면 감지 시 반드시 사용자 확인 ("결제가 감지되었습니다. 계속할까요?")
- **삭제 작업**: 메시지/파일 삭제 전 반드시 확인
- **비밀번호 입력**: 비밀번호/PIN 입력 화면 감지 시 자동으로 조작 중단
- **로그**: 모든 앱 제어 동작 로컬 로그 기록 (사용자가 확인 가능)

---

## 9. 기술 스택 (Technology Stack)

### 9.1 Android 앱
| 구성요소 | 기술 |
|---------|------|
| **언어** | Kotlin |
| **최소 SDK** | Android 10 (API 29) — 통화 녹음 지원 기준 |
| **아키텍처** | MVVM + Clean Architecture |
| **DI** | Hilt (Dagger) |
| **비동기** | Kotlin Coroutines + Flow |
| **네트워크** | Retrofit + OkHttp (Certificate Pinning) |
| **로컬 DB** | Room (SQLCipher로 암호화) |
| **암호화** | Android Keystore + AES-256 |
| **UI** | Jetpack Compose (Material 3) |
| **음성 캡처** | AudioRecord / MediaRecorder |
| **앱 제어** | AccessibilityService |
| **알림 감시** | NotificationListenerService |
| **백그라운드** | Foreground Service + WorkManager |
| **인증** | Firebase Auth |
| **분석** | Firebase Analytics + Crashlytics |

### 9.2 Dashboard 확장 (서버)
| 구성요소 | 기술 |
|---------|------|
| **기존 스택** | Node.js 20 + Express + Prisma + PostgreSQL + Redis |
| **추가 엔드포인트** | STT Proxy, TTS Proxy |
| **STT 연동** | CLOVA Speech API, Deepgram API, Google Cloud STT |
| **TTS 연동** | CLOVA Voice API, Azure TTS, ElevenLabs API |
| **사용량 추적** | 기존 UsageLog 확장 (STT/TTS 분 → 가상 토큰 환산) |

---

## 10. 데이터 모델 (Local Database Schema)

### 10.1 디바이스 로컬 DB (Room + SQLCipher)

```
Contact (연락처 캐시)
├── id: Long (PK)
├── name: String
├── nickname: String?          // "엄마", "김과장" 등
├── phoneNumbers: List<String>
├── relationship: String?      // AI가 학습한 관계
└── lastInteraction: Timestamp

CallRecord (통화 기록)
├── id: Long (PK)
├── contactId: Long (FK)
├── direction: ENUM (INCOMING, OUTGOING)
├── startTime: Timestamp
├── endTime: Timestamp
├── duration: Long (seconds)
├── recordingPath: String? (암호화된 파일 경로)
├── transcription: String? (STT 결과)
├── summary: String? (LLM 요약)
├── actionsProposed: List<ProposedAction>
├── actionsTaken: List<TakenAction>
└── recordingConsent: ENUM (AUTO_ANNOUNCED, MANUAL, NONE)

MessageRecord (메시지 기록)
├── id: Long (PK)
├── source: ENUM (SMS, KAKAO, WHATSAPP, INSTAGRAM)
├── contactId: Long (FK)
├── direction: ENUM (INCOMING, OUTGOING)
├── content: String (암호화)
├── timestamp: Timestamp
├── summary: String?
├── actionsProposed: List<ProposedAction>
└── actionsTaken: List<TakenAction>

ProposedAction (AI가 제안한 액션)
├── id: Long (PK)
├── recordId: Long (FK → CallRecord 또는 MessageRecord)
├── type: ENUM (ADD_NOTE, ADD_CALENDAR, ADD_TODO, REPLY, SUMMARIZE)
├── targetApp: String (패키지명)
├── content: String (추가할 내용)
├── status: ENUM (PROPOSED, ACCEPTED, REJECTED, EXECUTED, FAILED)
└── timestamp: Timestamp

AppPreference (사용자 기본 앱 설정)
├── id: Long (PK)
├── category: ENUM (NOTE, CALENDAR, TODO, MESSENGER)
├── packageName: String
├── displayName: String
└── isDefault: Boolean

AIConversation (AI 대화 히스토리)
├── id: Long (PK)
├── role: ENUM (USER, ASSISTANT, SYSTEM)
├── content: String
├── timestamp: Timestamp
└── relatedRecordId: Long? (관련 통화/메시지)

Settings (앱 설정)
├── responseMode: ENUM (VOICE_AND_NOTIFICATION, NOTIFICATION_ONLY)
├── ttsSpeed: Float (0.5 ~ 1.5, default 0.85)
├── fontSize: ENUM (MEDIUM, LARGE, EXTRA_LARGE)
├── recordingConsent: ENUM (AUTO_ANNOUNCE, MANUAL, NONE)
├── wakeWordEnabled: Boolean
└── language: String (ko, en, ja, fr, de, es)
```

---

## 11. API 설계 (Dashboard 확장)

### 11.1 기존 Dashboard API 활용
```
# 인증
POST   /api/auth/firebase-exchange    ← Firebase Token → Dashboard JWT 교환 (신규)

# LLM 호출
POST   /api/v1/chat/completions       ← X-Service-Id: ai
GET    /api/v1/models                 ← 사용 가능한 모델 목록

# 사용량
GET    /api/my-usage/quota            ← 잔여 사용량 확인
GET    /api/my-usage/summary          ← 사용량 요약
```

### 11.2 신규 엔드포인트 (Dashboard에 추가)
```
# STT
POST   /api/ai/stt/transcribe         ← 음성 파일 → 텍스트
POST   /api/ai/stt/stream             ← WebSocket 실시간 STT

# TTS
POST   /api/ai/tts/synthesize         ← 텍스트 → 음성 파일
POST   /api/ai/tts/stream             ← WebSocket 실시간 TTS

# 사용량 (STT/TTS 전용)
POST   /api/ai/usage/report           ← STT/TTS 사용량 리포트 (분 → 가상 토큰 환산)
```

### 11.3 WebSocket 설계 (실시간 STT/TTS)
```
Client → Server: { type: "stt_start", language: "ko", format: "pcm_16k" }
Client → Server: { type: "audio_chunk", data: <base64 audio> }  (반복)
Server → Client: { type: "partial_result", text: "안녕하세..." }
Server → Client: { type: "final_result", text: "안녕하세요", confidence: 0.97 }
Client → Server: { type: "stt_stop" }
```

---

## 12. 개인정보 보호 및 법적 준수 (Privacy & Legal)

### 12.1 한국 개인정보보호법 준수
- **개인정보 처리방침** 작성 및 앱 내 게시
- **수집하는 개인정보**: Firebase 인증 정보(이메일, 이름, 프로필), 사용량 데이터
- **수집하지 않는 정보**: 통화 녹음, 메시지 내용, 연락처 (모두 디바이스 로컬)
- **서버 전송 데이터**: STT 음성 스트림 (처리 후 즉시 삭제), LLM 요청 텍스트 (로그 미보관)

### 12.2 통화 녹음 법적 고지
- 한국 통신비밀보호법: 통화 당사자 중 1인의 동의로 녹음 가능 (제3조)
- 앱 내 법적 고지 화면 필수
- 녹음 안내 방식 사용자 선택 시 법적 책임 안내

### 12.3 접근성 서비스 사용 고지
- Google Play 접근성 서비스 정책 준수
- 접근성 서비스 사용 목적 명확히 고지
- 수집하는 화면 정보의 범위와 처리 방식 안내

### 12.4 Google Play Store 정책
- Accessibility Service: 장애인 보조 목적 외 사용 시 Google 심사 기준 충족 필요
- 통화 녹음: Android 14+ 제한 사항 확인 및 대응
- 알림 접근: NotificationListenerService 사용 목적 명시

---

## 13. 구현 계획 (Implementation Plan)

### Phase 1: Foundation (4주)
```
Week 1-2: 프로젝트 셋업 + 핵심 인프라
├── Android 프로젝트 생성 (Kotlin, Compose, Hilt, Room)
├── MVVM + Clean Architecture 셋업
├── Firebase Auth 연동
├── Dashboard에 "ai" 서비스 등록
├── 암호화 저장소 (Room + SQLCipher) 구현
└── 기본 UI 프레임워크 (고령자 친화 디자인 시스템)

Week 3-4: 서버 연동 + 기본 AI
├── Dashboard에 STT/TTS Proxy 엔드포인트 추가
├── LLM 호출 파이프라인 (Dashboard /v1/chat/completions)
├── STT 연동 (CLOVA Speech — 한국어)
├── TTS 연동 (CLOVA Voice — 한국어)
└── 기본 음성 명령 → AI 응답 루프
```

### Phase 2: Core Features (6주)
```
Week 5-6: 전화 기능
├── 전화 걸기 (음성 명령 → 연락처 검색 → 발신)
├── 통화 녹음 (MediaRecorder + 법적 고지)
├── STT 변환 (녹음 → 텍스트)
├── 통화 후 AI 제안 시스템 (노트/캘린더/할일)
└── 사용자 응답 처리 (음성/터치)

Week 7-8: 메시지 + 카카오톡
├── SMS 보내기/받기
├── AccessibilityService 기본 구현
├── 카카오톡 읽기/보내기/검색
├── 카카오톡 알림 모니터링
├── 메시지 수신 시 AI 제안 시스템
└── 카카오톡 정리 기능

Week 9-10: WhatsApp + Instagram + 앱 연동
├── WhatsApp 읽기/보내기
├── Instagram DM 읽기/보내기
├── 삼성 노트 / Notion / Google Keep 연동
├── Google Calendar / Samsung Calendar 연동
├── 할일 앱 연동 (Google Tasks, Reminder)
└── AccessibilityService 안정성 강화 (Vision LLM 폴백)
```

### Phase 3: Polish & Launch (4주)
```
Week 11-12: 안정화 + 최적화
├── 배터리 최적화
├── 메모리 관리 최적화
├── AccessibilityService 안정성 테스트 (다양한 기기)
├── 보안 감사 (암호화, 네트워크, 데이터 흐름)
├── 에러 핸들링 강화
└── 사용자 테스트 (50-60대 대상)

Week 13-14: 출시 준비
├── Google Play Store 정책 검토 및 대응
├── 접근성 서비스 사용 정당성 문서화
├── 개인정보 처리방침 작성
├── 스토어 등록 자료 (스크린샷, 설명, 영상)
├── 클로즈 베타 테스트
└── 한국 출시
```

### Phase 4: Expansion (이후)
```
├── iOS 앱 개발
├── 영어 지원 (Phase 2 시장: 미국)
├── 일본어 지원 (Phase 4 시장: 일본)
├── 유럽어 지원 (Phase 3 시장: 유럽)
├── 추가 앱 연동 확대
└── AI 학습 개인화 (사용 패턴 기반)
```

---

## 14. 리스크 및 대응 (Risks & Mitigation)

| 리스크 | 영향 | 대응 |
|--------|------|------|
| Google Play 접근성 서비스 심사 거부 | 출시 불가 | 장애인 보조 기능 강화, 심사 사유서 준비, 사이드로딩 배포 백업 플랜 |
| Android 14+ 통화 녹음 제한 | 녹음 기능 제한 | CallScreeningService API 활용, OEM별 대응 |
| 카카오톡 UI 업데이트 | 카톡 제어 실패 | Vision LLM 폴백 + UI 변경 자동 감지 시스템 |
| LLM API 비용 증가 | 수익성 악화 | Dashboard 쿼터 시스템으로 제어, 캐싱, 로컬 소형 모델 병행 |
| 개인정보 유출 | 법적 리스크 | 로컬 전용 설계, 정기 보안 감사, 암호화 강제 |
| 배터리 과소모 | 사용자 이탈 | 백그라운드 최적화, Doze 모드 대응, 이벤트 기반 처리 |

---

## 15. 성공 지표 (KPIs)

| 지표 | 목표 (출시 3개월) |
|------|-----------------|
| 다운로드 | 10,000+ |
| DAU (일일 활성 사용자) | 2,000+ |
| 유료 전환율 | 5%+ |
| STT 정확도 (한국어) | 90%+ |
| 앱 평점 | 4.0+ |
| 통화 후 AI 제안 수락률 | 40%+ |
| 평균 일일 음성 명령 수 | 10+ |

---

## 부록: 참고 자료

### STT 벤치마크 출처
- CLOVA vs Google 한국어 의료용어: https://pmc.ncbi.nlm.nih.gov/articles/PMC9091429/
- Deepgram Nova-3 다국어 확장: https://deepgram.com/learn/deepgram-expands-nova-3-with-11-new-languages
- OpenAI Whisper 한국어 이슈: https://github.com/openai/whisper/discussions/1523

### TTS 벤치마크 출처
- CLOVA CareCall 고령자 배치: https://www.koreaherald.com/view.php?ud=20220530000643
- ElevenLabs 한국 진출: https://elevenlabs.io/blog/expanding-into-korea
- Azure HD V2 감정 감지: https://techcommunity.microsoft.com/blog/azure-ai-foundry-blog/march-2025-azure-ai-speech

### 법률 참고
- 통신비밀보호법 제3조 (통화 녹음)
- 개인정보보호법 (개인정보 처리)
- Google Play Developer Program Policy (접근성 서비스)
