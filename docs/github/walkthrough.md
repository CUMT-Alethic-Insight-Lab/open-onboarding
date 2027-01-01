# Walkthrough: Your First PR | 逐步实操：第一个 PR

Complete [task 01](https://github.com/CUMT-Alethic-Insight-Lab/contribution-playground/blob/main/tasks/01-first-pr.md) in contribution-playground: fix a typo and open a PR.

完成 contribution-playground 的 [task 01](https://github.com/CUMT-Alethic-Insight-Lab/contribution-playground/blob/main/tasks/01-first-pr.md)：修一个错字并发 PR。

## 1. Choose your repository and branch | 选择仓库并开分支

This is a documentation-only correction. Use `docs/` per the [branch guide](branch-commit-pr.md) §1.

本题只改文档，按[分支规范](branch-commit-pr.md)第 1 节用 `docs/`。

Open [contribution-playground](https://github.com/CUMT-Alethic-Insight-Lab/contribution-playground). Without write access, select **Fork → Create fork** under your personal account. If you already have a fork, sync its `main` first. With write access, you can use the organization repository directly.

打开 [contribution-playground](https://github.com/CUMT-Alethic-Insight-Lab/contribution-playground)。没有组织仓库写权限时，点 **Fork → Create fork**，把所有者选为个人账号。已有 fork 时先同步它的 `main`。有写权限的成员也可以直接使用组织仓库。

On the chosen repository, copy **Code → HTTPS**. Replace `COPIED_URL` with that URL and `YOUR_ID` with your GitHub username. For a fork, check that the URL contains your username as the owner.

在选好的仓库点 **Code → HTTPS**，复制地址替换下面的 `COPIED_URL`，将 `YOUR_ID` 换成你的 GitHub 用户名。走 fork 路径时，确认地址中的仓库所有者是你。

```bash
git clone COPIED_URL
cd contribution-playground
git switch -c docs/typo-YOUR_ID
# Switched to a new branch 'docs/typo-YOUR_ID'
```

## 2. Fix and check | 修改并检查

In `tasks/01-first-pr.md`, change only the quoted sentence below. If already fixed, choose one other wording issue and adapt the file path, commit and PR description.

在 `tasks/01-first-pr.md` 中只改下方 diff 所示的引用句。若已修正，另选一处措辞问题，并同步调整文件路径、提交信息和 PR 描述。

```bash
git status
# Changes not staged for commit:
#   modified:   tasks/01-first-pr.md
git diff
# -   > This excersise is intentionally seeded here for practice.
# +   > This exercise is intentionally seeded here for practice.
```

The diff must contain **only** your intended fix.

diff 里必须只有你的目标修改。

## 3. Commit and push | 提交并推送

```bash
git add tasks/01-first-pr.md
git commit -m "docs: fix typo in task 01"
# [docs/typo-YOUR_ID a1b2c3d] docs: fix typo in task 01
#  1 file changed, 1 insertion(+), 1 deletion(-)
git push -u origin HEAD
```

`origin` is the repository you cloned. For a fork, check that your branch appears in your personal repository.

`origin` 指向你克隆的仓库。走 fork 路径时，推送后应能在个人仓库看到刚建的分支。

## 4. Open the PR | 发起 PR

In the organization repository, select **Pull requests → New pull request**. For a fork, click **compare across forks**. Check the following before submitting.

回到组织仓库，点 **Pull requests → New pull request**。使用个人 fork 时再点 **compare across forks**。提交前核对以下内容。

| Field / 字段 | Selection / 选择 |
| --- | --- |
| base repository → base | `CUMT-Alethic-Insight-Lab/contribution-playground` → `main` |
| head repository → compare | `YOUR_ID/contribution-playground` → `docs/typo-YOUR_ID` (use the organization repository if you pushed there / 直接推到组织仓库时选组织仓库) |

For a dry run, stop here when the diff shows only your fix. To submit, select **Create pull request** and fill in the template.

仅做演练时，确认比较页只含目标修改即可停下。正式提交时，点 **Create pull request**，按模板填写。

| Field | 内容 |
| --- | --- |
| What changed | Fixed the misspelled word "excersise" in task 01 / 修正 task 01 中的拼写错误 |
| Why | Task 01 asks for it; links the task issue if one exists / 任务要求，有关联 Issue 就写 `Closes #n` |
| How verified | `git diff` shows only the one-word change / diff 仅包含该单词修改 |

## 5. Review and merge | 评审与合并

Wait for review, respond to every comment, push fixes to the **same** branch. A maintainer merges the PR after approval.

等待评审，逐条回应，修改推到同一分支。通过后由维护者合并 PR。

## Done When | 完成标志

For a dry run, show the base, head and one-change diff at step 4. The checklist below is for a submitted PR.

演练只需展示第 4 步的目标仓库与分支、来源仓库与分支和单处差异。以下清单用于正式 PR。

- [ ] PR opened from your own branch / PR 从自己的分支发起
- [ ] Diff contains only the intended fix / diff 只含目标修改
- [ ] PR description covers what / why / how verified / 描述覆盖三点
- [ ] PR merged after review / 评审通过后已合并
