# Architecture review prompts / 架构审查提示词

面向任意软件项目的可复用英文 prompt。本目录只是提示词库，存放位置不决定审查对象，也不引入宿主仓库的需求或设计限制。每种方法一个文件；方法 prompt 内置通用约束，可以独立复制。理论出处位于各文件末尾；这些提示词是实践改写，不是官方原文或经过验证的自动审计方法。

## 推荐入口：Review → Fix 循环

复制 [08-review-fix-loop.md](08-review-fix-loop.md) 中的完整 prompt，提供目标项目、范围和可选审查方法即可。若当前工作项目明确，可以直接使用；目标有歧义时才需要补充。

循环是 **确定基线 → 审查并验证发现 → 最小修复 → 测试 → 定向复查 → 结束或下一批**。08 可以独立使用，也能读取同目录的方法 prompt；它决定各阶段是否允许修改，01–07 提供分析视角。

- 调用 review-fix 就授权执行范围内的常规代码和测试修复，无需逐项确认；仅保存或讨论 prompt 不代表授权对其他项目执行它。
- 仅自动修复有证据的确认缺陷；条件性风险、可选改善分开报告，不自动变成重构任务。
- 默认最多 3 个修复批次，同一根因最多 2 次失败修复尝试；可由用户调整。达到上限要报告未完成，不能宣称通过，也不能换个名字重置计数。
- 修复后复查受影响路径。选定范围的审查完成、确认缺陷解决、相关验证通过且没有新缺陷时结束。
- 缺少验证环境或产品决策时明确报告 blocked/unverified；继续可独立完成的工作。
- 不自动部署、推送或执行破坏性操作；已有的额外用户授权继续有效。

示例调用：

```text
Use the review-fix loop in 08-review-fix-loop.md for /path/to/target-project.
Scope: background job execution and retry recovery.
Select the relevant review lenses and apply minimal fixes for confirmed defects.
Use the default loop budget and report verification results and remaining gaps.
```

## 方法文件与推荐顺序

| 文件 | 用途 |
| --- | --- |
| [00 通用约束](00-common-review-constraints.md) | 证据、范围、发现分类和模式规则；已嵌入 01–07，无需单独执行 |
| [01 不变量与 Safety/Liveness](01-invariants-safety-liveness.md) | 非法状态、业务不变量、无法继续推进的流程 |
| [02 并发与一致性](02-concurrency-consistency.md) | 并发交错、重复副作用、原子性边界 |
| [03 故障传播与过载](03-failure-propagation-overload.md) | 超时、重试放大、资源耗尽、故障恢复 |
| [04 属性/蜕变测试](04-property-metamorphic-tests.md) | 从独立业务性质与反例导出测试 |
| [05 Parnas 信息隐藏](05-parnas-information-hiding.md) | 用实际变化检验模块边界与抽象价值 |
| [06 ATAM 架构权衡](06-atam-quality-tradeoffs.md) | 质量场景、目标、测量与改动代价 |
| [07 公理设计 FR–DP](07-axiomatic-design-fr-dp.md) | 对特定子系统分析需求与设计参数的影响关系 |
| [08 Review-fix loop](08-review-fix-loop.md) | 编排审查、修复、验证和有限迭代 |

对于有状态、并发或异步服务，推荐先 **01 → 02 → 03**，在修复时使用 04 的验证方法；05、06 按实际问题选用，07 可选。对于纯计算模块可优先 01 + 04，对于模块边界问题可先 05，质量目标不明确时可先 06。编号便于索引，不是要求所有项目执行全部步骤，也不是让 08 等其他文件跑完才执行。

## 范围与模式

目标项目的需求、实现、配置和实际部署约束才是依据。指定目标 revision、工作流或模块；只有设计文档时做设计级分析，只有 demo 时不能推断生产行为。无法确定的要求明确标注，不从提示词示例推导新需求。

单独使用 01–03、05–07 默认只读。04 单独使用默认 design-only，可显式选择 implement-and-run-tests。调用 08 时：审查阶段只读，修复阶段允许修改范围内的生产代码，验证阶段允许编写/运行针对性测试；各方法的独立使用默认值不阻止循环已授权的修复。

循环不要求额外 agent 或额外流程文档。同一个 agent 可以执行全部阶段，保留简短发现记录即可；需要跨会话衔接时再保存报告。按根因去重，保留已关闭结论及证据，不重复无限全量 review。

## 建议结果格式

目标版本与范围、采用方法与覆盖范围、确认缺陷/条件性风险/可选改进、修改、实际验证结果、未解决事项、迭代次数和停止原因。确认缺陷需有具体触发轨迹或变化场景、违反的要求、文件/行号或文档章节、可观察后果及最小修复。测试未运行不能记为通过，未覆盖范围不能记为已审查。
