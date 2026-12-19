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
