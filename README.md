# OpenClaw 기능 분석

> 분석일: 2026-02-02

## 개요

**OpenClaw**는 로컬 디바이스에서 실행되는 오픈소스 개인 AI 어시스턴트입니다. 사용자가 이미 사용 중인 메시징 플랫폼(WhatsApp, Telegram, Slack, Discord 등)을 통해 AI 어시스턴트와 상호작용할 수 있습니다.

| 항목 | 내용 |
|------|------|
| GitHub | [openclaw/openclaw](https://github.com/openclaw/openclaw) |
| 공식 사이트 | [openclaw.ai](https://openclaw.ai) |
| 문서 | [docs.openclaw.ai](https://docs.openclaw.ai) |
| 라이선스 | MIT |
| 언어 | TypeScript |
| Stars | 147,000+ |
| Forks | 22,000+ |

## 역사

| 시기 | 이름 | 비고 |
|------|------|------|
| 2025년 11월 | **Clawdbot** | 최초 출시 |
| 2025년 12월 | **Moltbot** | Anthropic 상표권 요청으로 변경 |
| 2026년 1월 | **OpenClaw** | 현재 이름으로 변경 |

개발자: **Peter Steinberger** (PSPDFKit 창업자, GitHub: [steipete](https://github.com/steipete))

## 핵심 기능

### 1. 멀티 채널 메시징 통합

다양한 메시징 플랫폼과 통합하여 단일 AI 어시스턴트로 모든 채널에서 응답:

- WhatsApp (Baileys)
- Telegram (grammY)
- Slack (Bolt)
- Discord (discord.js)
- Google Chat (Chat API)
- Signal (signal-cli)
- iMessage (imsg)
- Microsoft Teams
- Matrix
- Zalo
- WebChat

### 2. 로컬 우선 아키텍처

```
WhatsApp / Telegram / Slack / Discord / Signal / iMessage / ...
               │
               ▼
┌───────────────────────────────┐
│            Gateway            │
│       (control plane)         │
│     ws://127.0.0.1:18789      │
└──────────────┬────────────────┘
               │
               ├─ Pi agent (RPC)
               ├─ CLI (openclaw …)
               ├─ WebChat UI
               ├─ macOS app
               └─ iOS / Android nodes
```

- 모든 데이터가 로컬에서 처리됨
- 프라이버시 보호
- 인터넷 연결 없이도 로컬 모델 사용 가능

### 3. 지속적 메모리 (Persistent Memory)

- 세션 간 컨텍스트 유지
- 사용자 선호도 학습
- 대화 히스토리 관리

### 4. 시스템 접근 권한

- **파일 시스템**: 읽기/쓰기
- **셸 명령**: 직접 실행
- **브라우저 제어**: 웹 검색, 양식 작성, 데이터 추출

### 5. 스킬 시스템

100개 이상의 사전 구성된 AgentSkills 제공:

- 셸 명령 실행
- 파일 시스템 관리
- 웹 자동화
- 커뮤니티 스킬 마켓플레이스: [ClawHub](https://github.com/openclaw/clawhub)

### 6. 음성 기능

- **Voice Wake**: 항상 켜진 음성 인식 (macOS/iOS/Android)
- **Talk Mode**: 음성 대화 오버레이
- ElevenLabs 통합

### 7. Canvas (시각적 작업 공간)

- A2UI (Agent-to-UI) 푸시/리셋
- 에이전트 기반 시각적 워크스페이스
- 실시간 렌더링

### 8. 자동화

- **Cron 작업**: 예약된 태스크 실행
- **Webhooks**: 외부 이벤트 트리거
- **Gmail Pub/Sub**: 이메일 알림 통합

## 지원 AI 모델

| 제공자 | 모델 | 권장 여부 |
|--------|------|----------|
| Anthropic | Claude Opus 4.5 | **권장** (장문맥 + 프롬프트 인젝션 저항) |
| Anthropic | Claude Pro/Max | 권장 |
| OpenAI | GPT-4, ChatGPT | 지원 |
| 로컬 모델 | Ollama 등 | 지원 |

## 설치 방법

### 요구 사항
- Node.js ≥ 22

### 방법 1: npm (권장)
```bash
npm install -g openclaw@latest
openclaw onboard --install-daemon
```

### 방법 2: One-liner
```bash
curl -fsSL https://openclaw.ai/install.sh | bash
```

### 방법 3: 소스 빌드
```bash
git clone https://github.com/openclaw/openclaw.git
cd openclaw
pnpm install
pnpm ui:build
pnpm build
pnpm openclaw onboard --install-daemon
```

## 관련 프로젝트

| 프로젝트 | 설명 |
|----------|------|
| [openclaw/clawhub](https://github.com/openclaw/clawhub) | 스킬 디렉토리 |
| [openclaw/skills](https://github.com/openclaw/skills) | 스킬 아카이브 |
| [cloudflare/moltworker](https://github.com/cloudflare/moltworker) | Cloudflare Workers 버전 |
| [VoltAgent/awesome-openclaw-skills](https://github.com/VoltAgent/awesome-openclaw-skills) | 700+ 커뮤니티 스킬 모음 |

## 보안 고려사항

### 위험 요소
- 전체 컴퓨터 접근 권한
- 잘못 구성 시 악용 가능성
- DM을 통한 비인가 접근

### 보안 기본값
- **DM 페어링 정책**: 알 수 없는 발신자는 페어링 코드 필요
- **허용 목록**: 명시적 승인 필요
- **Doctor 명령**: `openclaw doctor`로 보안 설정 점검

### 스캠 주의
- 사기성 웹사이트 및 비공식 배포판 주의
- 공식 소스에서만 설치: [openclaw.ai](https://openclaw.ai) 또는 [GitHub](https://github.com/openclaw/openclaw)

## 생태계

### Moltbook
- 2026년 1월 출시
- AI 에이전트 전용 소셜 네트워크
- 에이전트 간 자율적 상호작용
- 인간 사용자는 관찰만 가능

### Molthub
- 봇 기능 마켓플레이스
- 스킬 모듈 공유 및 배포

## 참고 자료

- [OpenClaw 공식 사이트](https://openclaw.ai/)
- [OpenClaw GitHub](https://github.com/openclaw/openclaw)
- [OpenClaw Wikipedia](https://en.wikipedia.org/wiki/OpenClaw)
- [1Password 블로그: It's incredible. It's terrifying. It's OpenClaw.](https://1password.com/blog/its-openclaw)
- [DigitalOcean: What is OpenClaw?](https://www.digitalocean.com/resources/articles/what-is-openclaw)
- [TechCrunch: OpenClaw's AI assistants are now building their own social network](https://techcrunch.com/2026/01/30/openclaws-ai-assistants-are-now-building-their-own-social-network/)
