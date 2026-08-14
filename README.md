# deeppet
Deeply in Love with You.

## 项目背景

DeepPet 是一款桌面端电子宠物产品：

- **桌面常驻、快捷唤醒**：宠物常驻桌面，可随时快捷唤醒、快速进入。
- **延伸至智能手表**：参考 Codex 开源键盘（实体 Agent Keys 快捷唤起、操控智能体的交互形态），将宠物的唤醒与快捷进入体验迁移至智能手表侧。
- **NFT 宠物**：宠物以 NFT 形态存在，归用户真正拥有。
- **社交 + 工作玩法**：基于宠物构建社交关系，并深入工作场景——例如团队内两只宠物结对后，一方完成工作时可将完成信息转交给结对同事。
- **养成与成就**：配合宠物养成玩法与成就系统，让宠物随互动成长。

## Development

This repository uses [GitHub Spec Kit](https://github.com/github/spec-kit) for spec-driven development:

- Engineering principles: [`.specify/memory/constitution.md`](.specify/memory/constitution.md)
- Agent workflow and boundaries: [`AGENTS.md`](AGENTS.md) / [`CLAUDE.md`](CLAUDE.md)
- Feature specs live in `specs/<NNN>-<slug>/` and follow `specify -> clarify -> plan -> tasks -> analyze -> implement -> converge`.

Create a new feature spec with:

```bash
.specify/scripts/bash/create-new-feature.sh --json --short-name "pet-profile" "Support creating pet profiles"
```
