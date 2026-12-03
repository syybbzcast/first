# Issue 跟踪：本地 Markdown

需求规格和工单存放在本仓库的 `.scratch/` 下。

## 约定

- 每项功能使用一个目录：`.scratch/<feature-slug>/`。
- 需求规格：`.scratch/<feature-slug>/spec.md`。
- 实施工单：`.scratch/<feature-slug>/issues/<NN>-<slug>.md`。从 `01` 开始编号，每条工单单独建文件。
- 在文件顶部附近用 `Status:` 记录分诊状态，取值见 [分诊标签](triage-labels.md)。
- 评论和讨论记录追加到文件末尾的 `## Comments` 下。

## 发布和读取

- 发布需求规格或工单时，按上述路径新建文件；按需创建目录。
- 读取工单时，打开用户给出的路径；如果只给了编号，在当前功能目录内查找。无法唯一定位时，先确认所属功能。

## Wayfinding operations

- 路线图：`.scratch/<effort>/map.md`，记录 `Notes`、`Decisions-so-far` 和 `Fog`。
- 子工单：`.scratch/<effort>/issues/<NN>-<slug>.md`，从 `01` 开始编号，正文记录待回答的问题。用 `Type:` 记录 `research`、`prototype`、`grilling` 或 `task`，用 `Status:` 记录 `claimed` 或 `resolved`。
- 阻塞关系：在文件顶部附近写 `Blocked by: NN, NN`。列出的工单全部为 `resolved` 时，当前工单才解除阻塞。
- 选取工单：按编号查找第一条未解决、未被阻塞且未认领的工单。
- 认领：开始工作前，先保存 `Status: claimed`。
- 解决：在 `## Answer` 下追加答案，将状态改为 `resolved`，再把结论摘要和工单链接追加到路线图的 `Decisions-so-far`。
