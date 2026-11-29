---
name: figma-design-review
description: 用 Codex 和 Impeccable 在 Figma 中设计产品界面，按视觉层级和用户任务评审改稿。
when_to_use: 需要可编辑的产品设计稿，或已有 Figma Frame 需要评审
related: [/skills/design, /visual-engineering/input-docs, /visual-engineering/design-critique]
stage: workflow
---

# Figma 产品界面出稿与评审

从一条用户任务开始，交付可编辑的 Figma Frame 和可复查的修改结果。下面用「创作者首次发布作品」贯穿整个流程。已有设计稿可以直接从 Phase 2 开始。

## 前置准备

- 在 Codex 输入 `$impeccable` 检查是否能选到 Skill。首次安装可运行 `npx impeccable install --providers=codex --scope=global`，重新打开 Codex 后使用。命令写在 Codex 对话里，画布读写由已连接的 Figma 工具执行。[官方安装与命令说明](https://github.com/pbakaus/impeccable#installation)
- 准备目标文件或 Frame 链接，确认有相应的查看或编辑权限。附上已有组件库、产品需求或参考页面，说明谁在什么设备上完成什么任务，以及怎样才算完成。[设计输入指南](../visual-engineering/input-docs.md)

## Phase 1 · 梳理流程并出稿

| 步骤 | 在 Codex 中怎么做 | 检查产出 |
|---|---|---|
| 梳理任务 | 用 `$impeccable shape` 明确入口、用户决策、正常结果和可恢复的失败。 | 例如创作者核对作品、点击发布、等待结果，随后查看作品或重试。 |
| 画到 Figma | 给出目标文件，指定复用的组件、样式和关键状态。让 Codex 用 Figma 工具创建可编辑 Frame，并返回链接。 | 打开目标 Frame，检查实际文案、主操作和状态变化，需要走查的跳转连成原型。 |

一次出稿可以这样下达任务：

> 用 $impeccable shape 梳理首次发布作品的流程，再用 Figma 工具画到〈文件链接〉。沿用〈已有页面或组件库链接〉的组件。创作者要能在发布前核对作品，发布后找到作品。画出确认、发布中、成功、失败重试四个状态，连好主流程并返回起始 Frame。

## Phase 2 · 评审已有 Frame

把具体 Frame 链接、用户任务和目标尺寸交给 Codex。可单开评审对话，让评审者从用户能看到的界面判断。两份材料分别用在以下时机：

| 何时参考 | 评审动作 | 发布流程示例 |
|---|---|---|
| **第一版布局出来后**，用 [Refactoring UI](https://www.refactoringui.com/) 检查视觉主次。 | 找与当前问题相近的前后对照案例，比较字重、间距、分组和对比度。若已选好书中的案例，可附上有权使用的摘录或自己的笔记。 | 标题、文件大小和两个按钮都很醒目时，试着降低文件信息和次要操作的视觉分量，再看能否一眼认出要发布的作品及主操作。 |
| **关键状态齐备、原型能走通时**，用 [NN/g 十条可用性原则](https://www.nngroup.com/articles/ten-usability-heuristics/) 检查用户能否完成任务。 | 从入口走到结果，优先检查与任务有关的状态反馈、用户控制、错误预防及恢复。缺少的状态记为待补。 | 点击后是否看得出正在发布？失败后是否保留作品？成功后能否找到查看入口？重复提交能否真正避免，留到实现阶段验证。 |

> 用 $impeccable critique 评审〈起始 Frame 链接〉。作为首次发布作品的创作者走完流程，再走一遍失败重试。列出最影响完成任务的三个问题，每条写清 Frame、具体元素、用户会在哪里犹豫、建议的最小修改。先给评审意见。

## Phase 3 · 修改并复查

| 步骤 | 在 Codex 中怎么做 | 完成依据 |
|---|---|---|
| 修改 | 先补会中断任务的状态或操作，再用 `$impeccable polish` 指定需要微调的 Frame 和元素，要求通过 Figma 工具改稿。 | 例如补齐保留作品的失败态，再调整确认页两个按钮的层级。 |
| 复查 | 打开修改后的 Frame，按同一任务和尺寸重走原型。 | 回传 Frame 链接，逐条标明已修正、仍待设计决定或待实现验证。 |

## 快速参考

`$impeccable shape` 梳理任务 → Figma 出稿 → 用 Refactoring UI 看主次、用 NN/g 走流程 → `$impeccable critique` 汇总问题 → 修改并用 `$impeccable polish` 收尾 → 重走原型。
