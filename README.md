# AI Project Starter

面向 Codex 的项目启动模板，内置 Spec Kit。通过两次确认，把用户需求推进到可验收的首版 MVP。

## 创建新项目

在模板根目录用 Bash 或 Zsh 执行，需要 Git 和 `tar`。把 `my-project` 换成新项目目录名。目标目录已存在时，命令会在复制前停止。

```bash
project_dir=../my-project
(
  set -e -o pipefail
  mkdir "$project_dir"
  tar --exclude='.DS_Store' \
      --exclude='.env' --exclude='.env.*' \
      --exclude='.specify/feature.json' \
      --exclude='.specify/extensions/*/local-config.yml' \
      --exclude='.specify/workflows/runs' \
      -cf - .gitignore AGENTS.md README.md docs/design-references.md .agents/skills .specify |
    tar -xf - -C "$project_dir"
  git init "$project_dir"
)
```

复制中断时，目标目录可能留有已复制的文件。检查报错后可换一个新目录重试。

在 Codex 中打开新项目目录，说明目标用户、他们要完成的核心任务和本轮范围，按 [AGENTS.md](AGENTS.md) 启动。

## 文件分工

| 入口 | 内容 |
| --- | --- |
| [AGENTS.md](AGENTS.md) | AI 协作流程、两次确认、审查和交付规则。方案定稿后补充实际技术栈和验证命令。 |
| `DESIGN.md` | 有界面的项目在第一次确认后创建。记录项目自己的视觉和组件规则。 |
| `specs/<功能>/` | 由 Spec Kit 生成。规格记录业务行为和验收条件，方案记录实现取舍，任务清单记录进度。 |
| [项目章程](.specify/memory/constitution.md) | Spec Kit 读取的长期工程原则。 |
| [设计参考](docs/design-references.md) · `.agents/skills/` · `.specify/` | 按需查阅的案例和工具，以及项目内的 Skills 和 Spec Kit 配套文件。 |

## 上游组件

- Spec Kit 1.0.13 提供 `.specify/` 的脚本、模板及 `speckit-*` Skills，附 [MIT 许可证](.specify/LICENSE)。
- `modern-web-guidance` 提供 Web 平台开发指引，附 [Apache 2.0 许可证](.agents/skills/modern-web-guidance/LICENSE)。
