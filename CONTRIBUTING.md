# 모두타 협업 규칙

## 작업과 이슈

- 서비스 저장소는 develop에서 작업 브랜치를 만들고 develop으로 PR을 엽니다
- 배포 반영은 develop → main PR로 진행합니다
- 공통 문서 저장소 .github는 main으로 PR을 엽니다
- 브랜치는 feat/login, fix/12-return-status처럼 목적을 드러내며, 자동화 작업은 codex/ 접두사를 사용할 수 있습니다
- WBS 번호를 브랜치·커밋·PR 제목에 강제하지 않습니다. 필요한 WBS/Jira 링크는 이슈 또는 PR 본문에 적습니다
- 현재 서비스 저장소의 기본 브랜치는 develop이고, 공통 문서 저장소의 기본 브랜치는 main입니다
- PR을 해당 저장소의 기본 브랜치로 머지할 때 Closes #12가 이슈를 자동 종료합니다. 다른 저장소 이슈는 Closes MoDuTa/backend#12처럼 명시합니다
- 기본 브랜치가 아닌 곳으로 보내는 PR에서는 Refs #12 또는 이슈 URL로 관련 작업을 표시합니다. 자동 종료는 기대하지 말고, 기본 브랜치에 반영하는 PR에 Closes를 적거나 담당자가 완료를 확인한 뒤 수동 종료합니다
- 기본 브랜치가 나중에 main으로 바뀌면 develop 작업 PR에는 Refs를, main 배포 PR에는 완료된 이슈의 Closes 목록을 적습니다
- 현재 develop에서 이미 종료된 이슈를 main 배포 PR에서 다시 종료할 필요는 없습니다

## PR 제목과 커밋

PR 제목은 Conventional Commits 형식을 사용합니다

```text
feat: 자전거 대여 기능 추가
fix(auth): 로그인 만료 처리 수정
ci: 빌드 검사 추가
chore(release): develop 변경사항 배포 반영
```

- 종류: feat, fix, docs, style, refactor, perf, test, build, ci, chore, revert, infra
- 선택적 scope와 호환성을 깨는 변경 표시 !를 지원합니다. scope는 공백 없는 모듈 이름이며 한글·영문 모두 허용합니다. 타입은 소문자를 권장하되 대소문자 구분 없이 검사합니다. 예: fix(대여): 반납 수정, FIX: 오류 수정
- 작업 중 커밋 메시지는 이해하기 쉽게 작성하며, 모든 중간 커밋에 형식 검사를 강제하지 않습니다
- Squash merge의 최종 커밋 제목은 PR 제목을 사용합니다. 머지 시에도 이 형식을 유지합니다
- 기존 [Add]_WBS/요약, [Feat]_WBS/요약, [#이슈번호] 제목 형식은 신규 PR에 사용하지 않습니다
- 기존 .githooks/commit-msg 강제 검사는 제거합니다. core.hooksPath를 이 검사만을 위해 설정했다면 로컬에서 git config --unset core.hooksPath로 해제할 수 있습니다. 다른 훅을 사용 중이면 유지합니다

## 리뷰와 머지

- GitHub 기본 보호 규칙으로 작성자를 제외한 승인 권한이 있는 리뷰어 1명 이상의 승인을 받습니다
- 새 변경사항을 push하면 기존 승인을 해제하고 다시 리뷰받습니다
- 승인 대기를 별도 Actions 실패로 표시하지 않습니다
- 리뷰 대화를 해결하고 필수 검사를 통과한 뒤 작업 PR → develop은 Squash merge합니다. 공통 문서 저장소의 작업 PR → main도 Squash merge합니다
- CodeRabbit은 보조 리뷰어입니다. 자동 리뷰가 사람의 승인을 대체하지 않습니다
- PR 작성자는 리뷰어를 지정하고 팀 채널에 PR 링크와 요청사항을 공유합니다
- 서비스의 develop → main 배포 PR은 Merge commit으로 합쳐 공통 조상을 보존합니다. 배포 PR에는 Squash를 사용하지 않습니다
- 저장소 보호 규칙은 develop에 Squash만, 서비스 main에 Merge commit만 허용합니다. 공통 문서 저장소 .github의 main은 Squash를 유지합니다
- 배포 전에 diff와 충돌을 확인하며 임의의 강제 push로 이력을 맞추지 않습니다

## 자동 검사의 역할

- Actions: PR 제목과 대상 브랜치, 각 서비스의 lint·타입 검사·빌드 등 재현 가능한 검사
- CodeRabbit: 로직 오류, 권한, 개인정보, 동시성, 외부 API 실패 처리, 테스트 누락
- 사람: 요구사항 충족, 설계, 사용자 경험, 운영 영향
- 자동 포맷이나 lint로 검증하는 스타일은 CodeRabbit에서 중복 지적하지 않도록 합니다
- CI는 개발 의존성도 lockfile 기준으로 설치합니다. 운영 시크릿이나 실제 결제·외부 서비스 호출 없이 검증합니다
- 아직 서비스 코드가 없는 backend·worker-app·infra에는 가짜 빌드 성공 검사를 만들지 않습니다. 구현과 함께 해당 런타임 CI를 추가합니다
- 테스트가 없는 저장소는 테스트 통과로 표현하지 않습니다. 테스트가 추가되면 같은 CI에서 자동 실행하도록 연결합니다
- 새 필수 검사는 실제 PR에서 실행되는 것을 확인하고 활성화합니다. 검사 파일이 없는 브랜치에 먼저 필수 상태만 등록하지 않습니다

## 코드 컨벤션과 AI 사용

- TypeScript: 각 프로젝트의 ESLint 설정을 기준으로 하며, 타입 검사를 수행합니다
- Python: 프로젝트의 Ruff 설정과 Python 버전을 기준으로 합니다
- 서로 다른 런타임에 같은 포맷터나 폴더 구조를 강제하지 않습니다
- AI가 만든 변경도 작성자가 동작과 영향을 설명할 수 있어야 하며, 테스트 결과를 PR에 남깁니다
- API·이벤트·DB·설정 계약 변경은 영향받는 파트와 공유하고 관련 명세를 갱신합니다
- 기관별 데이터와 권한, 위치정보·개인정보, 외부 API 자격 증명이 로그나 코드에 노출되지 않도록 합니다

## 기준 자료

- https://www.conventionalcommits.org/en/v1.0.0/
- https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/configuring-commit-squashing-for-pull-requests
- https://docs.github.com/en/actions/tutorials/build-and-test-code/nodejs
- https://docs.astral.sh/uv/guides/integration/github/

## 이번 규칙 전환의 반영 순서

1. 공통 규칙 PR MoDuTa/.github#1을 승인·머지합니다
2. 각 서비스의 협업 규칙 PR을 승인·머지합니다
3. 서비스 develop에 반영한 설정은 정규 develop → main PR로 배포 브랜치에도 반영합니다

전환 PR은 검토 중인 공통 규칙의 커밋 고정 링크를 사용합니다. 기존 main의 WBS 필수 안내와 혼동하지 않도록, 해당 전환 PR에는 Conventional Commits 제목과 WBS 선택 정책을 적용합니다. 다른 미전환 브랜치의 검사는 자동으로 변경되지 않습니다

일상적인 개발·배포에서는 사람의 승인과 보호 규칙을 유지합니다
