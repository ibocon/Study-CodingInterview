# Study-CodingInterview

이 파일의 하단 managed block은 Garden Harness bootstrap이 관리한다.

<!-- HARNESS:START -->
- 시작: `lib/Garden.Harness/src/agents/AGENT_CONTEXT.md`; 에이전트 동기화: `lib/Garden.Harness/src/agents/scripts/Sync-SharedAgents.ps1`
- 라우터: `lib/Garden.Harness/src/agents/skills/orchestrate-workflows/SKILL.md`
- 워크플로우: `lib/Garden.Harness/src/core/docs/harness-workflow.md`
- 검증: `lib/Garden.Harness/src/agents/skills/verify-completion/SKILL.md`
- 작업 단위: 말단 이슈 1개 = 브랜치 `<type>/<n>-<slug>` 1개 = 작업 트리 1개 = PR 1개(`Closes #n`). 인수 조건 묶음 2개 이상, diff 약 400줄 초과, 저장소 2개 이상이면 착수 전에 하위 이슈로 나눈다: `lib/Garden.Harness/src/git/docs/architecture/issue-pr-workflow.md#작업-단위-불변식`
- GitHub 쓰기: 관리 저장소 목록(`lib/Garden.Harness/src/git/scripts/github-managed-repositories.psd1`)에 없는 저장소의 이슈·PR·라벨·프로젝트 항목·설정은 바꾸지 않는다: `lib/Garden.Harness/src/git/docs/convention/managed-repositories.md`
<!-- HARNESS:END -->
