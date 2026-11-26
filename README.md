# AI Project Starter

面向 Codex 的项目模板，内置 Spec Kit。设计使用第一性原理，审查主动寻找能够推翻设计或验收结论的反例。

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
      -cf - .gitignore AGENTS.md README.md .agents/skills .specify |
    tar -xf - -C "$project_dir"
  git init "$project_dir"
)
```

复制中断时，目标目录可能留有已复制的文件。检查报错后可换一个新目录重试。

在 Codex 中打开新项目目录，在 [AGENTS.md](AGENTS.md) 补充实际技术栈和验证命令。项目长期原则写入 [Spec Kit 章程](.specify/memory/constitution.md)。

小改动可直接实现、验证和审查。需要规格时，在 Codex 中用 `$speckit-specify` 描述用户目标，用 `$speckit-plan` 形成方案。审查关键设计后，再用 `$speckit-tasks` 和 `$speckit-implement` 推进。交付前根据实际改动和验收条件做对抗性审查。

## 上游组件

- Spec Kit 1.0.13 提供 `.specify/` 的脚本、模板及 `speckit-*` Skills，附 [MIT 许可证](.specify/LICENSE)。
- `modern-web-guidance` 提供 Web 平台开发指引，附 [Apache 2.0 许可证](.agents/skills/modern-web-guidance/LICENSE)。
