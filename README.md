# my-first-repo

这是我的第一个 GitHub 仓库 🎉

- 账号：[@xiyang-xixia-2026](https://github.com/xiyang-xixia-2026)
- 创建日期：2026-12-19
- 用途：练习 Git 与 GitHub 的基本工作流（commit / push / branch / pull request）

## 工作流备忘

```bash
git switch -c feature/xxx     # 新建分支
git add .
git commit -m "feat: 描述改动"
git push -u origin feature/xxx
gh pr create --fill           # 发起 Pull Request
gh pr checks                  # 查看 CI 状态
gh pr merge --squash          # 合并
```

## 分支与 PR 练习

- 2026-12-19：在 `feature/hello` 分支上添加了本段内容，并通过 Pull Request 合并进 `main`。
- 这一步走完了完整的协作流程：建分支 → 修改 → 提交 → 推送 → 发起 PR → 合并。
