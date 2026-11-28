# Stata MCP — Stata × Claude · ChatGPT

> **English summary** — Stata MCP is an **AI assistant for Stata**: an MCP (Model Context Protocol) server that connects **Stata** with **Claude** and **ChatGPT**.
> Ask for an analysis in chat and it runs in your own Stata on the same data — regressions, data management, graphs, do-files; send results you ran yourself back to the AI to interpret and continue.
> You keep using Stata as usual and bring in the AI only when you need it. Requires Stata 17+ (19 recommended) and Claude Desktop or the ChatGPT desktop app.
> Full English docs: [README.en.md](README.en.md) · [USAGE.en.md](USAGE.en.md) · [Demo videos](https://www.youtube.com/@Stata-MCP)

Stata MCP는 Claude·ChatGPT가 **Stata(결과 창·데이터 브라우저·그래프 등)에서 같은 데이터로 함께 작업**하게 해 주는 도구입니다. **분석 명령과 결과를 서로 주고받는** 방식으로, 대화로 분석을 요청하면 내 Stata에서 바로 실행되고, Stata에서 직접 돌린 결과도 AI에 보내 해석과 다음 작업을 이어 갈 수 있습니다. 연결된 상태에서도 Stata는 평소처럼 직접 사용할 수 있고, 필요할 때만 AI의 도움을 받으면 됩니다.

[![Stata MCP — AI assistant for Stata: Stata 와 Claude 가 같은 데이터로 함께 작업하는 화면 (Claude and Stata working on the same data)](images/hero.png)](https://www.youtube.com/@Stata-MCP)

▶ [데모 영상 보기 (YouTube 채널)](https://www.youtube.com/@Stata-MCP)

## 설치 요약

**① Stata 에서 두 줄** (Stata 17 이상)

```stata
net install stata-mcp, from("https://raw.githubusercontent.com/mhjung0822/stata-mcp/main/release") replace
```

```stata
mcp_setup, install
```

**② Claude 또는 ChatGPT 데스크톱 앱에서 플러그인 설치**

- 플러그인 → **추가** → **마켓플레이스 추가** → `mhjung0822/stata-mcp` 입력 → **Stata MCP** 설치

**③ 새 대화에서 확인**

```
Stata 버전 알려줘
```

다음부터는 Stata 를 켜고 `mcp_setup` 한 줄이면 됩니다. 단계별 설명은 아래 1~5장.

설치 후 사용법·문제 해결은 [USAGE.md](USAGE.md) 참고.

---

## 1. 사전 요구 사항

| 항목 | 버전 |
|------|------|
| Stata | 17 이상 (19 권장) |
| Claude Desktop 또는 ChatGPT 데스크톱 앱 | 최신 — [Claude](https://claude.ai/download) · [ChatGPT](https://chatgpt.com/download) |

---

## 2. Stata 측 설치

Stata 에서 두 줄:

```stata
net install stata-mcp, from("https://raw.githubusercontent.com/mhjung0822/stata-mcp/main/release") replace
```

```stata
mcp_setup, install
```

- `net install …` — Stata 명령(ado)과 연결 모듈을 설치합니다
- `mcp_setup, install` — 서버 프로그램과 도움말 DB(~32MB)를 받고 바로 연결합니다 (인터넷 연결 필요, 처음 한 번만)

업데이트는 **Stata 를 새로 켠 뒤, 연결하기 전에**:

```stata
mcp_setup, update
```

- `mcp_setup, update` — 최신 버전으로 재설치하고 서버 프로그램·도움말 DB 도 새 판이면 받습니다. 오류가 나면 위의 설치 명령 두 줄을 다시 실행하세요

> 업데이트를 적용하려면 **Stata 를 다시 재시작**한 뒤 `mcp_setup` 으로 연결하세요.

> Claude 확장 프로그램(`.mcpb`)은 위 업데이트와 별개입니다. 새 버전이 나오면 4-1장의 파일을 다시 받아 같은 방법으로 설치하세요.

> 포트를 바꾸려면 (기본 8080/8001) 홈 폴더의 `.stata_mcp/stata_mcp.properties` 에서 `BRIDGE_PORT`/`DRONE_PORT` 수정 — 파일은 첫 기동 시 자동 생성.

> 서버 프로그램을 실행할 수 없는 PC 는 [TROUBLESHOOTING.md](TROUBLESHOOTING.md) 의 "서버 프로그램이 실행되지 않는 PC" 참고.

---

## 3. 서버 기동

```stata
mcp_setup
```

이 Stata 가 Claude 와 연결됩니다. Stata 를 켤 때마다 이 한 줄이면 됩니다 (처음 설치할 때는 `mcp_setup, install` 이 연결까지 합니다). Stata 와 Claude 는 어느 쪽을 먼저 켜도 됩니다.

> 예전 명령 `mcp_connect` 도 그대로 쓸 수 있습니다.

> Stata 와 Claude 를 모두 끄면 서버도 자동으로 꺼집니다. 명령 대신 GUI 제어판(`db mcp`)으로도 켤 수 있습니다 — [USAGE.md](USAGE.md) 참고.

> 연결할 때 새 버전이 있는지 한 번 확인하고, 있으면 결과 창에 안내가 나옵니다 (Stata 를 재시작한 뒤 연결하기 전에 `mcp_setup, update` 실행). 이때 연결 횟수만 익명으로 집계됩니다. 끄려면 `mcp_setup, updatecheck(off)`. 지원이 끝난 버전은 연결되지 않고 안내가 나옵니다.

> ⚠️ **`Java 17 이상이 필요합니다` 안내가 나오거나, `java.lang.UnsupportedClassVersionError` 가 붉게 출력되며 드론이 시작되지 않으면** — Stata 내장 Java 가 구버전인 경우입니다. Stata 에서 `update all` 로 최신 업데이트 후 **Stata 재시작** → `mcp_setup` 재실행. 상세는 [USAGE.md](USAGE.md) 문제 해결 참고.

---

## 4. 플러그인 설치 (Claude · ChatGPT)

쓰는 앱 쪽만 설치하면 됩니다.

### 4-1. 마켓플레이스로 설치 (Claude · ChatGPT 공통)

Claude 는 Claude Desktop 과 Claude Code 탭에서, ChatGPT 는 데스크톱 앱의 Work 와 Codex 에서 쓸 수 있습니다. 순서는 두 앱이 같습니다.

1. 플러그인 화면을 엽니다
2. 오른쪽 위 **추가** → **마켓플레이스 추가**
3. `mhjung0822/stata-mcp` 를 입력하고 추가합니다
4. 목록에 나온 플러그인을 설치합니다

| | Claude | ChatGPT (Work · Codex) |
|---|---|---|
| 1. 플러그인 화면 | 왼쪽 목록 **플러그인** | 왼쪽 메뉴 **맞춤 설정 → 플러그인** |
| 3. 주소 입력 | **저장소에서 추가** → URL 에 입력 → **동기화** | **출처** 에 입력 → **마켓플레이스 추가** (다른 칸은 비워 둡니다) |
| 4. 설치 | **Stata MCP** 를 **설치** → "로컬 MCP 서버" 안내 창에서 **계속** | **개인용** 탭의 **stata-mcp-chatgpt** 옆 **+**(추가) 버튼 |

**2. 추가 → 마켓플레이스 추가**

<table>
<tr><th>Claude</th><th>ChatGPT</th></tr>
<tr><td><img src="images/claude-market-1.png" alt="Claude - 추가 메뉴의 마켓플레이스 추가" width="420"></td><td><img src="images/chatgpt-market-1.png" alt="ChatGPT - 추가 메뉴의 마켓플레이스 추가" width="420"></td></tr>
</table>

**3. 주소 입력**

<table>
<tr><th>Claude</th><th>ChatGPT</th></tr>
<tr><td><img src="images/claude-market-2.png" alt="Claude - URL 입력과 동기화 버튼" width="420"></td><td><img src="images/chatgpt-market-2.png" alt="ChatGPT - 출처 입력과 마켓플레이스 추가 버튼" width="420"></td></tr>
</table>

**4. 설치** (ChatGPT 는 **+** 버튼을 눌러야 설치됩니다)

<img src="images/chatgpt-market-3.png" alt="ChatGPT - 개인용 탭의 stata-mcp-chatgpt 와 + 버튼" width="640">

> Stata 에서 3장의 `mcp_setup` 을 실행해 두어야 도구가 동작합니다. Claude 는 **자동으로 동기화** 를 켜 두면 새 버전을 알아서 받습니다. 슬래시 명령 목록과 사용법은 [USAGE.md](USAGE.md). Claude Code 탭에서는 이름 앞에 `stata-mcp:` 가 붙습니다 (예: `/stata-mcp:stata-exec`).

### 4-2. 다른 방법

<details>
<summary><b>Claude — 파일 업로드</b> (오프라인·마켓플레이스가 안 보이는 환경)</summary>

1. [`stata-mcp.plugin` 다운로드](https://raw.githubusercontent.com/mhjung0822/stata-mcp/main/claude-plugins/stata-mcp.plugin)

   <img src="images/claude-plugin-1.png" alt="다운로드 폴더의 stata-mcp.plugin" width="640">

2. Claude Desktop 왼쪽 목록에서 **플러그인** 을 누릅니다

3. 오른쪽 위 **추가** → **플러그인 업로드**

   <img src="images/claude-plugin-3.png" alt="플러그인 화면 - 추가 메뉴의 플러그인 업로드" width="640">

4. 받은 파일을 이 화면에 **끌어다 놓거나**, 찾아보기로 선택합니다

   <img src="images/claude-plugin-4.png" alt="플러그인 업로드 화면" width="640">

5. 미리보기에 **stata-mcp** 가 보이면 **업로드**

   <img src="images/claude-plugin-5.png" alt="파일 선택 후 미리보기와 업로드 버튼" width="640">

6. "이 플러그인에는 로컬 MCP 서버가 포함되어 있습니다" 창에서 **계속**

   <img src="images/claude-plugin-6.png" alt="로컬 MCP 서버 안내 창" width="640">

7. **Stata MCP** 화면에 **Skills · 11**, **커넥터 · 1** 이 보이고 오른쪽 위 스위치가 켜져 있으면 완료

   <img src="images/claude-plugin-7.png" alt="설치 완료 - Stata MCP 플러그인 화면" width="640">

> 업데이트는 새 `.plugin` 파일을 같은 방법으로 다시 업로드합니다.

</details>

<details>
<summary><b>ChatGPT — 주소만 등록</b> (MCP 연결만 · 포트를 바꾼 경우)</summary>

1. ChatGPT 데스크톱 앱 왼쪽 아래 **프로필**을 클릭 → **설정** → 왼쪽 목록의 **통합 → 플러그인**을 엽니다.

   <img src="images/chatgpt-mcp-1.png" alt="ChatGPT 설정 - 플러그인 화면" width="640">

2. 위쪽 **MCP** 탭을 누르고, 오른쪽 위 **추가** → **MCP 서버 추가**를 누릅니다.

   <img src="images/chatgpt-mcp-2.png" alt="MCP 탭 - 추가 - MCP 서버 추가" width="640">

3. 아래와 같이 입력하고 오른쪽 아래 **저장**을 누릅니다.
   - **이름**: `Stata-mcp` (원하는 이름으로 바꿔도 됩니다)
   - **유형**: **스트리밍 가능한 HTTP** 선택
   - **URL**: `http://127.0.0.1:8080/mcp`
   - 기본 token 환경 변수·헤더·환경 변수의 헤더 칸은 **비워 둡니다**

   <img src="images/chatgpt-mcp-3.png" alt="맞춤형 MCP에 연결 - 입력 예" width="640">

4. 새 대화에서 `Stata 버전 알려줘` 를 입력해 버전이 답으로 오면 연결 완료입니다.

> 화면은 Mac 기준입니다. 포트를 바꿨다면(2장 참고) URL 의 `8080` 을 바꾼 포트로 입력하세요. 마켓플레이스 설치와 함께 쓰지 마세요.

</details>

### 4-3. Claude 채팅에서도 쓰려면 (선택)

채팅 화면은 플러그인 대신 확장 프로그램과 스킬 zip 을 씁니다. 설치 방법은 [CHAT.md](CHAT.md). Claude Desktop·Claude Code 만 쓴다면 건너뛰세요.

---

## 5. 연결 테스트

Stata 와 Claude Desktop 을 모두 **완전 종료**한 상태에서 시작합니다 — Claude 는
창만 닫으면 백그라운드에 남으므로, Windows 는 트레이 아이콘 우클릭 → **Quit**,
Mac 은 **⌘Q** 로 종료하세요. 이후 순서대로:

```
1. Stata 실행 → mcp_setup
2. Claude Desktop 실행
```

순서는 바뀌어도 됩니다.

이후 Claude Desktop 대화(또는 Claude Code 탭)나 ChatGPT 새 대화에서 둘 중 하나를 입력합니다:

```
Stata 버전 알려줘
```

```
/stata-setup
```

버전·에디션(예: StataNow/MP 19.5)이 답으로 오면 설치 완료입니다. `/stata-setup` 은 환경·작업 폴더 확인까지 한 번에 합니다 (Claude Code 탭에서는 `/stata-mcp:stata-setup`).

안 되면 순서대로 확인하세요:

1. Stata 결과창 — `mcp_setup` 출력에 `Ready for commands` 가 있는지 (없으면 3장 서버 기동)
2. Claude: 왼쪽 목록 **플러그인** — **Stata MCP** 가 켜져 있는지 (채팅은 설정 → 확장 프로그램). 켜져 있는데 안 되면 Claude Desktop 완전 종료 후 재실행
3. ChatGPT: **맞춤 설정 → 플러그인** 의 설치됨 목록에 **stata-mcp-chatgpt** 가 있는지

사용법 전반은 [USAGE.md](USAGE.md) 참고 — 시작 순서, 제어판, push 알림, 도움말 조회, 문제 해결. 드문 환경 이슈는 [TROUBLESHOOTING.md](TROUBLESHOOTING.md).

---

## 이용 안내

- 연결할 때마다 연결 횟수가 익명으로 집계됩니다. 끄려면 `mcp_setup, updatecheck(off)`.
- 이 서비스는 사정에 따라 종료되거나 변경될 수 있습니다.

---

## 라이선스

Copyright (c) 2026 [JasonTG, Inc.](https://www.jat.co.kr/) and mhjung0822

개인 및 비영리 기관의 비상업적 연구·교육 목적으로 무료로 제공됩니다. 그 밖의 사용과 허가 없는 재배포·수정·판매는 금지됩니다. 소프트웨어는 "있는 그대로" 제공되며, 사용 및 분석 결과에 대해 어떠한 보증이나 책임도 지지 않습니다. 이용 조건은 새 버전에서 변경될 수 있습니다. 전문은 [LICENSE](LICENSE) 참고.

Stata는 StataCorp LLC의 등록상표입니다. 이 프로젝트는 독립적으로 개발된 도구로, StataCorp LLC와 제휴·보증 관계가 없습니다.
