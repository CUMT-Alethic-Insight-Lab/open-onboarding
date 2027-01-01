# Branch, Commit, PR | 分支、提交与 PR

The smallest complete unit of collaboration: one branch, a few small commits, one PR.

协作的最小完整单元：一个分支、几个小提交、一个 PR。

## 1. Branch | 分支

Always branch from the latest `main`. Name it `<type>/<short-topic>`:

永远从最新 `main` 开分支，命名为 `<类型>/<简短主题>`：

```bash
git checkout main && git pull
git checkout -b docs/onboarding-typo
```

| Prefix | 用途 | Example |
| --- | --- | --- |
| `docs/` | Documentation only, including typos and broken links / 纯文档改动，包括文档错字、措辞和失效链接 | `docs/onboarding-typo` |
| `fix/` | Correct existing behavior or program output / 修复已有行为或程序输出错误，包括界面错字 | `fix/login-redirect` |
| `feat/` | Add a capability / 新增功能 | `feat/export-csv` |

Choose by the effect of the whole change. A README typo uses `docs/`. A typo in a CLI message uses `fix/`. Include related docs under the same fix or feature branch. Split unrelated changes.

按整个改动的效果选前缀。只修 README 错字用 `docs/`，修命令行输出的错字用 `fix/`。同步更新配套文档时，沿用修复或新功能的分支前缀。无关改动拆开提交 PR。

## 2. Commit | 提交

The branch describes the PR. Each commit describes its own change, e.g. `docs: fix typo in task 01`.

分支前缀描述整个 PR，提交类型描述单次改动。例如在 `fix/` 分支上单独更新配套文档，仍可用 `docs:`。

Use [Conventional Commits](https://www.conventionalcommits.org): `<type>: <what changed>`. Keep commits small — one logical change per commit.

提交信息遵循 [Conventional Commits](https://www.conventionalcommits.org/zh-hans/)：`<类型>: <改动说明>`。小步提交，一次提交只做一件事。

| Type | 场景 |
| --- | --- |
| `feat` | New feature / 新功能 |
| `fix` | Bug fix / 修复 |
| `docs` | Documentation / 文档 |
| `refactor` | Restructure without behavior change / 不改变行为的重构 |
| `test` | Tests only / 只动测试 |
| `chore` | Tooling, deps, config / 工具、依赖、配置 |

## 3. Pull Request | 发起 PR

Push and open a PR against `main`:

推送并向 `main` 发起 PR：

```bash
git push -u origin docs/onboarding-typo
```

A good PR description answers three questions — the org PR template already asks for them:

好的 PR 描述回答三个问题（org 的 PR 模板已包含）：

| Question | 说明 |
| --- | --- |
| What changed | What the diff does, in one or two sentences / 一句话说清改了什么 |
| Why | Link the Issue (`Closes #12`) or state the motivation / 关联 Issue 或说明动机 |
| How verified | Commands you ran and their result / 实际跑过的验证命令与结果 |

Keep the PR small. If the description needs more than a short paragraph, split it into two PRs.

PR 保持小。描述需要写一大段时，拆成两个 PR。

## Done When | 完成标志

- [ ] You can create a branch with a conventional name / 能开出规范命名的分支
- [ ] Your commits use `<type>: ...` messages / 提交信息符合 conventional 格式
- [ ] Your PR description covers what / why / how verified / PR 描述覆盖三点
