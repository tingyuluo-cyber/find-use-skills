---
name: find-use-skills
description: >
  高优先级元技能。每次设计/开发任务开始前自动触发，搜索可用 skill 并决定是否使用、创建或安装。
  在开发过程中持续评估是否值得将新工作流沉淀为 skill。
tags: [meta, workflow, skill-discovery, always-use]
priority: high
---

# Find & Use Skills

在任何设计或开发任务中，按以下三阶段执行 skill 发现与管理：

## Phase 1 — 任务开始前（必做）

1. 用 `skills_list` 扫描当前所有可用 skill
2. 用关键词匹配任务类型（设计 → design/frontend/frontend-dev，开发 → plan/spike/test-driven-development，调试 → systematic-debugging/python-debugpy 等）
3. 对匹配的 skill 执行 `skill_view(name)` 加载内容
4. 评估是否适用：适用则遵循其工作流；不适用则跳过

**不要跳过此步骤，即使你认为自己已经知道怎么做。**

## Phase 2 — 开发过程中（持续观察）

每完成一个关键步骤后，自问：
- 这个操作模式会重复出现吗？→ 考虑创建 skill
- 有没有更好的工具/库我不知道？→ 用 web_search 搜索 `skill <关键词> site:hermes-agent.nousresearch.com` 或社区 skill 仓库
- 当前使用的 skill 是否有错误或遗漏？→ 立即 `skill_manage(action='patch')` 修复

## Phase 3 — 任务结束后（条件触发）

当以下任一条件满足时，提议创建新 skill：
- 任务涉及 5+ 次重复工具调用
- 解决了一个非显而易见的坑（pitfall）
- 用户纠正了你的方法并找到了更好的方案
- 工作流有复用价值

提议时用 `clarify` 询问用户是否要保存，确认后用 `skill_manage(action='create')` 创建。

## 约束

- 不要在每次任务后都创建 skill，只在真正有复用价值时才创建
- skill 内容保持精简：触发条件 + 步骤 + 关键坑 + 验证方式，不超过 100 行
- 已有 skill 不要重复创建，优先 patch 更新
