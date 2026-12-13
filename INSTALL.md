# 그림으로 보는 플러그인 설치

> English: [INSTALL.en.md](INSTALL.en.md)

Stata 쪽 설치(명령 두 줄)는 [README.md](README.md) 에 있습니다. 여기서는 Claude·ChatGPT 에 플러그인을 넣는 화면을 그림으로 보여 줍니다. 쓰는 앱 쪽만 보면 됩니다.

마켓플레이스 주소 (Claude · ChatGPT 공통):

```
mhjung0822/stata-mcp
```

> 어느 방법이든 Stata 에서 `mcp_setup` 을 실행해 두어야 도구가 동작합니다.

> 설치는 **한 가지 방법으로만** 하세요. 마켓플레이스 설치를 권장합니다.

---

## 1. Claude — 마켓플레이스

Claude Desktop 과 Claude Code 탭에서 쓸 수 있습니다. **설치한 뒤 마켓플레이스의 자동 업데이트(Sync automatically)를 켜 두면 새 버전이 나올 때 알아서 업데이트됩니다.** 처음엔 꺼져 있습니다. 켜지 않았다면 새 버전마다 마켓플레이스에서 업데이트(Check for updates)하세요. 파일을 다시 받아 올릴 필요가 없습니다.

> 전에 파일(`stata-mcp.plugin`)로 설치했다면, 플러그인 화면에서 기존 **Stata MCP** 를 먼저 제거한 뒤 아래 순서로 설치하세요.

1. Claude Desktop 왼쪽 목록에서 **플러그인** 을 누릅니다

2. 오른쪽 위 **추가** → **마켓플레이스 추가**

   <img src="images/claude-market-1.png" alt="추가 메뉴의 마켓플레이스 추가" width="640">

3. **저장소에서 추가** 를 누릅니다

   <img src="images/claude-market-2.png" alt="마켓플레이스 추가 - 저장소에서 추가" width="640">

4. URL 에 `mhjung0822/stata-mcp` 를 입력하고, **자동으로 동기화** 가 켜진 채로 **동기화** 를 누릅니다

   <img src="images/claude-market-3.png" alt="URL 입력과 동기화 버튼" width="640">

5. 목록에 나온 **Stata MCP** 의 **+** (Stata MCP 추가) 를 누릅니다

   <img src="images/claude-market-4.png" alt="마켓플레이스 목록의 Stata MCP 와 추가 버튼" width="640">

   > Claude 서비스 상태에 따라 마켓플레이스를 등록한 직후에 이 화면(**Stata MCP** 와 **+** 버튼)이 나오지 않을 수 있습니다. 그럴 때는 플러그인 화면 오른쪽 위 **추가** → **마켓플레이스 관리** 에서 이 마켓플레이스를 제거하고, 잠시 뒤에 2번부터 다시 추가하세요. 바로 써야 한다면 플러그인 파일을 내려받아 설치하세요 → [3-1. Claude — 파일 업로드](#3-1-claude--파일-업로드)

6. "이 플러그인에는 로컬 MCP 서버가 포함되어 있습니다" 창에서 **계속** 을 누릅니다

   <img src="images/claude-market-5.png" alt="로컬 MCP 서버 안내 창의 계속 버튼" width="640">

> 슬래시 명령 목록과 사용법은 [USAGE.md](USAGE.md). Claude Code 탭에서는 이름 앞에 `stata-mcp:` 가 붙습니다 (예: `/stata-mcp:stata-exec`).

---

## 2. ChatGPT (Work · Codex) — 마켓플레이스

ChatGPT 데스크톱 앱의 Work 와 Codex 에서 쓸 수 있습니다. **마켓플레이스로 설치하면 MCP 연결과 스킬(슬래시 명령)이 함께 등록됩니다.**

1. 왼쪽 메뉴에서 **맞춤 설정 → 플러그인** 을 열고, 오른쪽 위 **추가** → **마켓플레이스 추가**

   <img src="images/chatgpt-market-1.png" alt="플러그인 화면 - 추가 메뉴의 마켓플레이스 추가" width="640">

2. **출처** 에 `mhjung0822/stata-mcp` 를 입력하고 **마켓플레이스 추가** 를 누릅니다 (다른 칸은 비워 둡니다)

   <img src="images/chatgpt-market-2.png" alt="플러그인 마켓플레이스 추가 - 출처 입력" width="640">

3. **개인용** 탭의 **stata-mcp-chatgpt** 옆 **+**(추가) 버튼을 눌러 설치합니다

   <img src="images/chatgpt-market-3.png" alt="개인용 탭 - stata-mcp-chatgpt 와 + 버튼" width="640">

4. 새 대화에서 `Stata MCP 연결됐어?` 라고 물어 버전과 작업폴더가 오면 연결 완료입니다

---

## 3. 다른 방법

### 3-1. Claude — 파일 업로드

오프라인이거나 마켓플레이스가 안 보이는 환경에서 씁니다. 마켓플레이스로 이미 설치했다면 이 방법은 쓰지 마세요.

> 파일로 설치하면 업데이트가 자동으로 되지 않습니다. 새 버전마다 파일을 다시 받아 같은 방법으로 올려야 합니다.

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

7. **Stata MCP** 화면에 **Skills · 5**, **커넥터 · 1** 이 보이고 오른쪽 위 스위치가 켜져 있으면 완료

   <img src="images/claude-plugin-7.png" alt="설치 완료 - Stata MCP 플러그인 화면" width="640">

### 3-2. ChatGPT — 주소만 등록

주소만 입력하면 **MCP 연결만 됩니다. 스킬(슬래시 명령)은 자동으로 등록되지 않아 따로 등록해야 합니다.** 스킬까지 한 번에 넣으려면 2장의 마켓플레이스로 설치하세요. 포트를 바꾼 경우에는 이 방법을 씁니다.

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

4. 새 대화에서 `Stata MCP 연결됐어?` 라고 물어 버전과 작업폴더가 오면 연결 완료입니다.

> 화면은 Mac 기준입니다. 포트를 바꿨다면 URL 의 `8080` 을 바꾼 포트로 입력하세요 (포트 설정은 [USAGE.md](USAGE.md) 8-4). 마켓플레이스 설치와 함께 쓰지 마세요.
