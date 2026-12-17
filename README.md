<img src="./plugins/opr-portal/assets/portal.png" width="64" height="64" alt="플래드랩스 포털">

# 플래드랩스 포털

Codex와 Claude Code에서 프로젝트를 관리하고 포털 티켓을 조회·생성·수정하고, 데일리 로그를 남기거나 본인 재직증명서를 발급할 수 있습니다. 두 클라이언트가 같은 포털 계정의 데이터를 사용합니다.

프로젝트별 최근 7일 요약과 근거 티켓을 확인할 수 있습니다. 관리자는 프로젝트 생성 시 플래디의 첫 업무 제안을 검토하고 선택한 업무만 등록할 수 있습니다. 구성원 변경과 프로젝트 종료 전에는 남은 업무와 인계 대상을 확인합니다. 포털 MCP에서 해당 도구를 제공하는 버전부터 사용할 수 있습니다.

플래디는 EOD 초안을 전체 검토해 중복된 성과를 묶습니다. 업무함에서 사후 티켓 후보를 확인하고 선택한 기록을 연결할 수 있습니다. 프로젝트 제안에는 목표와 최근 작업을 대조한 근거, 추천 담당자와 완료 기준이 포함됩니다.

## 업무 정리와 운영 점검

- **오늘의 브리핑 → 전체 보기**에서 관리자는 팀 운영 현황을 확인한다. 본인이 승인할 일과 프로젝트 전체의 승인 대기를 구분하고, 기한을 넘긴 일은 30일 미만과 이상으로 나눈다. 프로젝트 제안 결과는 최근 30일간 응답한 제안 중 채택, 중복 표시, 채택 후 완료 건수를 보여 준다.
- **업무함 → 업무 정리**에서 병합과 CI, EOD 연결, 고객 연락, 기존 완료 업무를 검토한다. 플래디가 하루 한 번 서울 날짜 기준으로 묶음을 준비하고 열 때 최신 권한과 처리 상태를 다시 확인한다. 후보를 묶어도 상태는 자동으로 바뀌지 않는다.
- **업무함 → 고객사 기록**에는 공유를 확인한 티켓 요약만 나타난다. 고객사명이 없으면 프로젝트별로 보여 준다. 공유자와 매니저는 고객사명과 다음 연락일을 편집할 수 있다. 해결되거나 종료된 업무는 연락 대상에서 빠진다.
- **⌘ K / Ctrl K**로 업무, 팀 결정, 공유한 고객 기록, 제출된 EOD의 연결 티켓, GitHub 활동을 찾는다. “지난달 고객사에 약속하고 아직 처리하지 않은 일”처럼 질문하면 검색 결과가 먼저 나타난다. 플래디 답변은 근거가 확인될 때만 표시한다.
- **근태·휴가 → 월별 요약**은 개인 근무, 휴가와 미처리 기록을 보여 준다. **관리자 → 근태 → 월 마감**에서 입퇴사 확인과 향후 30일 인사 일정을 본다. 급여 변경과 임금 계약 갱신 예정일은 메인 관리자 전용이며 금액은 표시하지 않는다. 체크리스트는 계정, 휴가, 실제 마감에 영향을 주지 않는다.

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

## 플래디와 일하기

- **출근**을 입력하면 재택 일정과 선택한 근무 유형을 반영합니다. 전날 퇴근 누락은 오늘 출근과 따로 정정할 수 있습니다. 위치 확인은 포털에서만 선택할 수 있습니다.
- **다음 주 월요일부터 수요일까지 연차 신청**은 주말, 한국 공휴일과 회사 휴무일을 제외한 차감 날짜를 확인하고 한 건으로 신청합니다.
- **플래디 리뷰**는 완료 승인 요청과 매니저 본인 완료 후 티켓 댓글에 표시됩니다. 담당자를 태그하고 담당자와 매니저에게 알림을 보냅니다. 매니저의 승인 권한은 그대로 유지됩니다.
- **오늘의 브리핑**은 모든 직원에게 각자 확인할 문제와 근거, 판단할 내용을 최대 세 건까지 보여 줍니다. 관련 티켓은 링크로 확인할 수 있습니다. 관리자에게는 근무 유형 확인 사유별 명단과 연차 일정별 대상자도 표시합니다. 오전 8시 30분에 미리 준비하고 새 기록을 반영합니다. 출퇴근 상태는 바뀌지 않습니다. 포털에서 업무 알림을 허용하면 평일 08:50에 안내할 내용이 있을 때 기기로 알림을 받습니다.
- **퇴근**은 오늘 열린 근무만 종료합니다. **퇴근 리포트 작성**은 승인한 EOD를 저장할 때 오늘 열린 근무를 자동 종료합니다. [내 기록](https://portal.plaidlabs.ai/journal?view=work)에서도 초안을 편집하고 제출할 수 있습니다. 리포트는 포털에만 게시됩니다.
- **이번 주 리포트**, **오늘 업무 분석**, **OPR 프로젝트 지연 확인**으로 확인할 기록과 제안을 조회합니다. [오늘의 브리핑](https://portal.plaidlabs.ai/briefing)과 [주간 리포트](https://portal.plaidlabs.ai/journal?view=weekly)에서도 확인할 수 있습니다.

- **OPR 프로젝트 목표와 지금 집중하는 일 알려 줘**라고 하면 매니저가 작성한 개요를 확인합니다.
- **다음 업무를 추천해 줘**라고 하면 프로젝트별로 최대 5개의 제안과 근거를 확인합니다. 제안마다 담당자 한 명을 추천합니다. 관련 업무를 맡은 사람이 없으면 매니저를 우선합니다. 티켓을 만들 때 추천 담당자가 기본으로 지정되며 직접 변경할 수 있습니다.

### GitHub 밖에서 한 일

업무 기록이나 EOD 작성을 요청하면 플래디가 현재 대화에서 확인한 운영·검증 결과를 포털 기록과 대조합니다. 누락된 결과만 본인의 업무 기록에 추가합니다. 배포 도구가 직접 연동할 때도 \`work_log_add\`에 작업별로 고정한 \`activityRef\`를 전달하면 재시도로 같은 항목이 늘어나지 않습니다. 외부 터미널 기록을 수집하지 않습니다.

## 업무 지식과 사후 티켓 정리

- “OPR에서 퇴근 리포트와 비슷한 업무를 끝낸 사람과 관련 티켓을 찾아줘.”
- “이 티켓을 진행하려면 어떤 선행 작업이 남았는지 팀 결정과 함께 알려줘.”
- “오늘 티켓 없이 진행한 일을 모아서 기존 티켓과 연결할 수 있는지 보여줘.”
- “방금 선택한 업무를 내 티켓으로 등록하고 완료 승인도 요청해줘.”

팀 결정은 프로젝트 매니저가 기록합니다. 프로젝트 추정은 직접 정정할 수 있고, 사후 제안을 숨겨도 원래 업무와 EOD는 남습니다. 이미 등록한 티켓은 연결만으로 상태가 바뀌지 않습니다.

## 티켓 완료와 승인

- **이 티켓 완료해 줘**라고 하면 본인이 담당한 티켓을 확인합니다. 프로젝트 매니저의 업무는 바로 완료되고, 일반 구성원의 업무는 승인 대기로 바뀝니다.
- **내가 승인할 업무 보여 줘**로 요청 목록을 확인합니다. 매니저에게는 포털 알림함과 구독한 기기로 알림이 갑니다.
- **이 티켓 완료 승인해 줘**로 최종 완료하거나 **이 티켓 수정 요청해 줘**로 원 담당자에게 돌려보냅니다. 공동 매니저가 여러 명이어도 한 명의 승인으로 끝납니다.

## 회사 계정으로 연결하기

처음 사용하는 직원은 웹 포털에서 먼저 회사 계정으로 로그인해 직원 연결을 마칩니다. 플러그인에서도 같은 계정을 선택한 뒤 “내가 맡은 업무 티켓을 보여줘”로 연결을 확인할 수 있습니다. 브라우저 인증 후 결과는 해당 클라이언트로 돌아옵니다. [포털 로그인](https://portal.plaidlabs.ai/login)

Codex는 웹 로그아웃 후에도 인증을 갱신할 수 있습니다. 이 기기의 연결을 종료하려면 `codex mcp logout opr-portal`을 실행하세요.

| 기능 | MCP 도구 |
| --- | --- |
| 오늘의 브리핑, 일정, 부재자와 계획 | `daily_brief`, `daily_plan` |
| 본인 출퇴근 및 유형 | `daily_check_in`, `daily_check_out`, `attendance_get`, `attendance_mode_change`, `attendance_history_get` |
| 점심 시작과 복귀 | `attendance_lunch_start`, `attendance_lunch_end` |
| 관리자 출근 확인 및 근무지 설정 | `admin_workplace_get`, `admin_workplace_review`, `admin_workplace_save` |
| 관리자 월별 집계와 점검, Excel | `admin_attendance_month`, `admin_attendance_resolve`, `admin_attendance_export` |
| 메인 관리자 월 마감과 본인 정정 | `admin_attendance_close`, `admin_attendance_self_correct` |
| 프로젝트 개요 조회·편집 | `project_overview_get`, `project_overview_save` |
| 후속 업무 제안과 추천 담당자, 개인별 숨김 | `project_suggestions`, `project_suggestion_skip`, `work_create` |
| 프로젝트 병목과 팀 리포트 | `project_alerts`, `insights_read` |
| 티켓 목록과 상세 조회 | `work_list`, `work_get` |
| 티켓 생성·수정·상태 변경 | `work_create`, `work_update`, `work_act` |
| 데일리 로그 조회·작성·수정 | `daily_list`, `daily_publish` |
| 본인 재직증명서 발급 | `certificate_issue` |
| 완료 승인 요청·매니저 승인 | `work_request_approval`, `work_approve`, `approvals_list` |
| 기간 연차 확인·신청·취소·승인 | `leave_preview`, `leave_request`, `leave_cancel`, `leave_approval_list`, `leave_decide` |
| 근무 시각 수정 요청·점심 설정 | `correction_targets`, `correction_request`, `correction_decide`, `lunch_setting_get`, `lunch_setting_save` |
| 프로젝트 현황·관리자 주간 브리핑 | `project_health`, `weekly_brief` |
| GitHub 병합 후 완료 제안, 장기 업무 정리와 취소 결정 | `work_cleanup`, `work_get`, `work_act` |
| 개인 알림함 조회와 읽음 | `notification_list`, `notification_read` |
| GitHub 본인 확인·활동·병합 처리 결과 | `github_status`, `project_github`, `github_transition`, `work_log_github` |
| 개인 업무 기록·티켓 연결·EOD 초안 | `work_log_list`, `work_log_add`, `work_log_review`, `work_log_link`, `work_digest`, `daily_publish` |
| 댓글·공지사항 | `work_comment`, `notice_list`, `notice_get`, `notice_comment` |

## 자주 쓰는 요청

- “OPR-123 완료 승인을 매니저에게 요청해 줘”
- “플래디, 병합하고 CI까지 통과한 내 업무 중 완료 요청할 만한 게 있어?”
- “플래디, 오래된 업무 중 병합된 PR이 있는 것부터 보여줘”
- “읽지 않은 알림이랑 오늘 퇴근 리포트 초안 보여줘”
- “오늘 티켓과 PR을 묶어 EOD 초안 만들어 줘”
- “프로젝트별 지연 업무와 이번 주 마감 보여 줘”

관리자가 구성원의 GitHub 계정을 매칭하면 회사 저장소의 본인 작업이 내 기록에 표시됩니다. 프로젝트 외 개인 전용 근거는 공유 초안에서 제외됩니다. 기존 사용자명 필터만으로는 병합 자동 처리가 실행되지 않습니다. 업무 승인과 관리자용 브리핑은 포털의 현재 권한을 따릅니다.
