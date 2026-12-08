# 全局技能集维护说明

全局技能集安装与更新统一跟踪 `main` 分支。

- 公共贡献请以 `main` 为目标分支。
- `global-essentials` 是本次切换前的维护分支，不再作为安装和自更新来源。

安装：

```bash
git clone --branch main --single-branch https://github.com/mxyhi/ok-skills.git ~/.agents/skills/ok-skills
```

更新：

```bash
git -C ~/.agents/skills/ok-skills pull --ff-only origin main
```
