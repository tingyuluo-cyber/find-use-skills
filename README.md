# find-use-skills

> Hermes Agent 高优先级元技能 — 自动发现、评估和管理 skill

每次设计/开发任务开始前自动触发，搜索可用 skill 并决定是否使用、创建或安装。

## 功能

- **Phase 1 — 任务开始前**：自动扫描可用 skill，关键词匹配，加载并评估适用性
- **Phase 2 — 开发过程中**：持续观察是否值得创建新 skill 或寻找更好的工具
- **Phase 3 — 任务结束后**：条件触发，提议创建有复用价值的 skill

## 安装

```bash
# 方法一：直接下载 SKILL.md 放入 skill 目录
mkdir -p ~/.hermes/skills/find-use-skills
cp SKILL.md ~/.hermes/skills/find-use-skills/SKILL.md

# 方法二：通过 GitHub 仓库克隆（推荐）
cd ~/.hermes/skills
git clone https://github.com/tingyuluo-cyber/find-use-skills.git
```

## 使用

安装后该 skill 会自动加载，无需手动触发。在任何设计或开发任务中，Agent 会按三阶段执行 skill 发现与管理。

## 约束

- 不滥建 skill，只在真正有复用价值时才创建
- skill 内容保持精简（≤100 行）
- 已有 skill 优先 patch 更新

## License

MIT
