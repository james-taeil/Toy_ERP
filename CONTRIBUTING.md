# 기여 가이드 / Contributing

기여를 환영합니다. 이 프로젝트는 **스펙 주도 개발(SDD)** 로 진행하므로, 코드보다 스펙이 먼저입니다.
Contributions are welcome. The project follows **Spec-Driven Development**: the spec comes before the code.

## 기여 흐름

1. [`specs/00-product/spec.md`](specs/00-product/spec.md)와 해당 기능의 스펙을 읽습니다.
2. 이슈를 만듭니다. [이슈 템플릿](.github/ISSUE_TEMPLATE/task.md) 형식을 따릅니다.
3. `main`에서 브랜치를 만듭니다. 이름 규칙은 [README의 브랜치 규칙](README.md#브랜치-규칙)을 따릅니다.
4. 구현하고 테스트를 추가합니다. 스펙에 없는 기능은 추가하지 않습니다. 스펙을 바꿔야 하면 스펙 PR을 먼저 냅니다. 커밋 메시지는 [커밋 규칙](README.md#커밋-규칙), 변수·파일 이름은 [코드 스타일](README.md#코드-스타일)을 따릅니다.
5. PR을 만듭니다. 제목은 `[Server] #이슈번호 feat: 요약` 형식이고, 본문에 `Closes #이슈번호`를 씁니다.
6. 검토와 검증을 거쳐 머지되면 PR과 이슈가 닫히고 브랜치는 삭제됩니다.

자세한 규칙은 [README](README.md)와 [`docs/workflow.md`](docs/workflow.md), 에이전트용 규칙은 [`AGENTS.md`](AGENTS.md)에 있습니다.

## Contribution flow (summary)

1. Read [`specs/00-product/spec.md`](specs/00-product/spec.md) and the spec of the feature you touch.
2. Open an issue using the [issue template](.github/ISSUE_TEMPLATE/task.md).
3. Branch from `main`. Naming rules: see [Branch rules in the English README](README.en.md#branch-rules).
4. Implement with tests. Do not add features that are not in the spec; change the spec first via a spec PR. Follow the [commit rules](README.en.md#commit-rules) and the [code style](README.en.md#code-style).
5. Open a PR titled `[Server] #<issue> feat: summary` and put `Closes #<issue>` in the body.
6. After review and verification the PR is merged; the PR and issue close and the branch is deleted.

## 지켜야 할 것 / Ground rules

- 비밀 값과 실제 개인정보를 올리지 않습니다. 자세한 내용은 [SECURITY.md](SECURITY.md)를 보세요.
  Never commit secrets or real personal data. See [SECURITY.md](SECURITY.md).
- `main`에 직접 push하지 않습니다. / Do not push directly to `main`.
