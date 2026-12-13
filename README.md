# Stata MCP — Stata × Claude · ChatGPT

> **English summary** — Stata MCP is an **AI assistant for Stata**: an MCP (Model Context Protocol) server that connects **Stata** with **Claude** and **ChatGPT**.
> Ask for an analysis in chat and it runs in your own Stata on the same data — regressions, data management, graphs, do-files; send results you ran yourself back to the AI to interpret and continue.
> You keep using Stata as usual and bring in the AI only when you need it. Requires Stata 17+ (19 recommended) and Claude Desktop or the ChatGPT desktop app.
> Full English docs: [README.en.md](README.en.md) · [USAGE.en.md](USAGE.en.md) · [Demo videos](https://www.youtube.com/@Stata-MCP)

Stata MCP는 Claude·ChatGPT가 **Stata(결과 창·데이터 브라우저·그래프 등)에서 같은 데이터로 함께 작업**하게 해 주는 도구입니다. **분석 명령과 결과를 서로 주고받는** 방식으로, 대화로 분석을 요청하면 내 Stata에서 바로 실행되고, Stata에서 직접 돌린 결과도 AI에 보내 해석과 다음 작업을 이어 갈 수 있습니다. 연결된 상태에서도 Stata는 평소처럼 직접 사용할 수 있고, 필요할 때만 AI의 도움을 받으면 됩니다.

[![Stata MCP — AI assistant for Stata: Stata 와 Claude 가 같은 데이터로 함께 작업하는 화면 (Claude and Stata working on the same data)](images/hero.png)](https://www.youtube.com/@Stata-MCP)

▶ [데모 영상 보기 (YouTube 채널)](https://www.youtube.com/@Stata-MCP)

## 설치

**① Stata 에서 두 줄** (Stata 17 이상)

```stata
net install stata-mcp, from("https://raw.githubusercontent.com/mhjung0822/stata-mcp/main/release") replace
mcp_setup, install
```

**② Claude 또는 ChatGPT 데스크톱 앱에서 플러그인 설치**

마켓플레이스 주소:

```
mhjung0822/stata-mcp
```

| | Claude | ChatGPT (Work · Codex) |
|---|---|---|
| 1. 플러그인 화면 | 왼쪽 목록 **플러그인** | 왼쪽 메뉴 **맞춤 설정 → 플러그인** |
| 2. 마켓플레이스 추가 | **추가** → **마켓플레이스 추가** → **저장소에서 추가** | **추가** → **마켓플레이스 추가** |
| 3. 주소 입력 | URL 에 **`mhjung0822/stata-mcp`** 입력 → **동기화** | **출처** 에 **`mhjung0822/stata-mcp`** 입력 → **마켓플레이스 추가** |
| 4. 설치 | **Stata MCP** 를 **설치** → **계속** | **개인용** 탭의 **stata-mcp-chatgpt** 옆 **+**(추가) 버튼 |

- **Claude 는 마켓플레이스의 자동 업데이트(Sync automatically)를 켜 두면 새 버전이 나올 때 알아서 업데이트됩니다** — 처음엔 꺼져 있습니다. 켜지 않았다면 새 버전마다 마켓플레이스에서 업데이트(Check for updates)하세요. ChatGPT 는 새 버전마다 플러그인을 업데이트합니다(다시 설치할 필요 없음)
- 마켓플레이스와 파일(`stata-mcp.plugin`) 설치는 **둘 중 한 가지 방법으로만** 하세요. 전에 파일로 설치했다면 기존 Stata MCP 플러그인을 먼저 제거한 뒤 마켓플레이스로 설치합니다
- 화면 그림과 다른 설치 방법은 [INSTALL.md](INSTALL.md)

**③ 새 대화에서 확인** — 둘 중 하나만

방법 1 (권고) — 작업 지침 · 앱 · push 받기까지 한 번에

```
/stata-setup
```

방법 2 — 그냥 묻기

```
Stata MCP 연결됐어?
```

- 그냥 물어도 Stata 도구는 바로 쓸 수 있습니다. `/stata-setup` 은 작업 지침 적용 · Stata MCP 앱 열기 · push 자동 받기 · 새 버전 알림까지 한 번에 켭니다 (Claude Code 탭에서는 `/stata-mcp:stata-setup`). 차이는 [USAGE.md](USAGE.md) 2-2

다음부터는 Stata 에서 `mcp_setup`, Claude 에서 `/stata-setup` 이면 됩니다.

새 버전에서 바뀐 것은 [소식](https://mhjung0822.github.io/stata-mcp/news/) 에 있습니다.

---

## 문서

- [INSTALL.md](INSTALL.md) — 그림으로 보는 플러그인 설치
- [USAGE.md](USAGE.md) — 사용법 · 업데이트 · 제어판 · 설정
- [CHAT.md](CHAT.md) — Claude 채팅 화면에서 쓰기
- [TROUBLESHOOTING.md](TROUBLESHOOTING.md) — 연결이 안 될 때 · 문제 해결

---

## 이용 안내

- 연결할 때마다 연결 횟수가 익명으로 집계됩니다. 끄려면 `mcp_setup, updatecheck(off)`.
- 이 서비스는 사정에 따라 종료되거나 변경될 수 있습니다.

---

## 라이선스

Copyright (c) 2026 [JasonTG, Inc.](https://www.jat.co.kr/) and mhjung0822

개인 및 비영리 기관의 비상업적 연구·교육 목적으로 무료로 제공됩니다. 그 밖의 사용과 허가 없는 재배포·수정·판매는 금지됩니다. 소프트웨어는 "있는 그대로" 제공되며, 사용 및 분석 결과에 대해 어떠한 보증이나 책임도 지지 않습니다. 이용 조건은 새 버전에서 변경될 수 있습니다. 전문은 [LICENSE](LICENSE) 참고.

Stata는 StataCorp LLC의 등록상표입니다. 이 프로젝트는 독립적으로 개발된 도구로, StataCorp LLC와 제휴·보증 관계가 없습니다.
