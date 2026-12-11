<img src="./plugins/opr-portal/assets/portal.png" width="64" height="64" alt="플래드랩스 포털">

# 플래드랩스 포털

Codex와 Claude Code에서 포털 티켓을 조회·생성·수정하고, 데일리 로그를 남기거나 본인 재직증명서를 발급할 수 있습니다. 두 클라이언트가 같은 포털 계정의 데이터를 사용합니다.

## Codex

```sh
codex plugin marketplace add plaid-ai/potral-plugin
codex plugin add opr-portal@plaid-portal
```

새 세션에서 MCP 연결을 열고 포털의 로그인 안내를 따르세요.

## Claude Code

```text
/plugin marketplace add plaid-ai/potral-plugin
/plugin install opr-portal@plaid-portal
/reload-plugins
```

`/mcp`에서 포털 서버를 선택하고 **Authenticate**를 누르세요.

## 회사 계정으로 연결하기

처음 사용하는 직원은 웹 포털에서 먼저 회사 계정으로 로그인해 직원 연결을 마칩니다. 플러그인에서도 같은 계정을 선택한 뒤 “내가 맡은 업무 티켓을 보여줘”로 연결을 확인할 수 있습니다. 브라우저 인증 후 결과는 해당 클라이언트로 돌아옵니다. [포털 로그인](https://portal.plaidlabs.ai/login)

Codex는 웹 로그아웃 후에도 인증을 갱신할 수 있습니다. 이 기기의 연결을 종료하려면 `codex mcp logout opr-portal`을 실행하세요.

| 기능 | MCP 도구 |
| --- | --- |
| 티켓 목록과 상세 조회 | `work_list`, `work_get` |
| 티켓 생성·수정·상태 변경 | `work_create`, `work_update`, `work_act` |
| 데일리 로그 조회·작성·수정 | `daily_list`, `daily_publish` |
| 본인 재직증명서 발급 | `certificate_issue` |
