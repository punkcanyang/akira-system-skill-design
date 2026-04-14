---
name: akira-system-skill-design
description: 为多药物、多状态的人格/认知偏移系统设计分层架构：先建 Core 底盘与 Drug Skill Lab，再让单药物 skills 可组合、可更新、可吸收对话资料。
version: 1.0.0
last_updated: 2026-04-13
author: AKIRA & Punkcan
license: MIT
metadata:
  hermes:
    tags: [akira, persona, drug-skills, modular-architecture, cognitive-simulation]
---

# AKIRA Skill System Design

当用户想构建“多个具体物质 skills + 可混合的人格/认知/行为偏移系统”时，使用这个 skill。重点不是直接写某个药物条目，而是先把可承载、可更新、可组合的系统底盘定下来。

## 适用场景

- 用户想为不同药物分别建 skill
- 多个药物 skill 需要混合使用
- 目标不仅是文风模仿，而是认知、人格、行为、关系、写作等多层偏移
- 后续会持续喂新资料，需要统一吸收与更新机制

## 核心原则

1. 先有系统，再有单药物 skill。
2. 单药物 skill 不是 persona replacement，而是对共享底盘施加偏移。
3. 药物 skill 只能强改状态层，不能直接重写深层结构层。
4. 具体药物资料与共用规则必须分离。
5. 对话中的药物信息不要直接写进 skill；当已有对应药物 skill 时，先做 detect / classify / score evidence / map to schema，再直接进入 integrate / hold / archive 三分流，不先统一进候选池。
6. 复杂架构讨论优先采用“短段确认法”：每次只推进一个命题，让用户逐段确认，避免长篇一次灌输。
7. 整个 AKIRA 系列命名统一使用 `AKIRA-` 前缀。

## 推荐总架构

拆成两大系统：

### 1. AKIRA-System-Core
负责底盘与挂载，不负责具体药物资料。

职责：
- 定义基线人格/基线神经化学/基线网络动力学
- 定义共享坐标轴（认知/价值/社会/行为/表达）
- 定义可偏移层、中度偏移层、锚定层
- 定义多药物混合规则（叠加、冲突、相位差、放大、崩坏阈值）
- 定义输出映射（对话、写作、角色、决策）
- 检查 Agent 的 `SOUL.md` 与 `USER.md` 是否已有必要初始化入口；若缺失则补上，不覆盖原内容
- 允许把复杂参数拆到其他文件，再由 `SOUL.md` 显式要求读取

### 2. AKIRA-System-Drug-Skill-Lab
负责收资料、定规格、生产单药物 skill，不负责修改 Core 底盘。

职责：
- 统一药物资料 intake 流程
- 定义证据等级
- 将资料映射到统一 schema
- 创建或更新单药物 skills
- 维护药物别名字典：正式名 / 常见别名 / 黑话 / 常见拼写 / 变体写法 / 模糊指代 / 类别 / 常见误指 / 需要人工确认的模糊词
- 当对话讨论到药物时，先基于别名字典做名称归一，再判断该药物是否已有 skill
  - 若已有：把对话纳入“资料吸收候选范围”
  - 若没有：可询问是否建立 skill
- 对每个具体药物维护“拒绝建立计数”
  - 若用户对某具体药物三次明确表示不建立，则之后默认不再主动询问该药物，除非用户明确要求建立
- 创建单药物 skill 时，采用“一个主 skill + 附属 references/data 文件”的结构
- 单药物 skill 命名统一为：`AKIRA-药物名`

## Core 先定哪些层

### A. 生理与神经化学基线层
至少包含：
- 多巴胺（DA）
- 血清素（5-HT）
- 去甲肾上腺素（NE）
- GABA
- 谷氨酸（Glu）
- 乙酰胆碱（ACh）
- 昼夜节律
- 呼吸节律
- 疲劳/恢复方式
- 压力反应幅度

注意：这里写的是“模型化基线”，不是医学诊断。应保留 confidence / inferred_from / notes。

### B. 网络动力学层
优先保留这 8 项：
- 默认模式网络（DMN）
- 执行控制网络（ECN）
- 显著性网络（SN）
- 奖赏/动机回路
- 威胁监测系统
- 感觉过滤/门控
- 记忆提取与整合
- 社会认知系统

已讨论结论：
- “自我边界”先不单独作为独立网络字段，先挂在 DMN/派生层处理
- “节律与生理调节”放在生理基线层，不放网络层
- “感知过滤”与“现实锚定”分开，不强绑定
- “语言质地”不只是表层结果，也是状态窗口

### C. 派生静息轴层
至少定义：
- 认知轴
- 价值轴
- 社会轴
- 行为轴
- 表达轴

推荐先做：
- 认知节奏
- 联想模式
- 感知过滤
- 时间体验
- 社会解读
- 语言质地
- 现实锚定
- 呼吸/身体节律

另外，Core 不要直接设“基线维度跃迁值”。
“维度跃迁”应被视为派生结果，其母轴可先定义为：
- 联想跨度
- 结构重组能力
- 意义组织倾向
- 回收整合能力
- 现实约束回收力（可选但推荐保留）

## 可偏移规则

使用三层：

### 1. 可强偏移层
例如：
- 唤醒度
- 联想扩散
- 抑制控制
- 时间感
- 感官显著性
- 风险敏感度
- 社交冲动
- 语言连贯度
- 情绪表露
- 冲动性
- 现实锚定强度

### 2. 可中度偏移层
例如：
- 长期后果权重
- 安全感权重
- 关系需求权重
- 社会评价敏感度
- 冲突容忍度
- 控制欲
- 意义感需求
- 对他人意图的解读偏向

### 3. 锚定层
不能被直接重写，只能被遮蔽、扭曲、放大或失配：
- 核心价值底色
- 自我连续性
- 长期关系模式
- 叙事身份主轴
- 基本审美与意义结构
- 深层防御结构

## 单药物 skill 规范

每个药物一个独立 skill，但都必须使用 Core 定义的共享坐标轴。

推荐主章节：
1. 基本信息
2. 药理 / 递质 / 网络作用
3. 偏移系统
   - 3.1 认知偏移
   - 3.2 价值偏移
   - 3.3 社会偏移
   - 3.4 行为偏移
   - 3.5 维度跃迁
4. 时间阶段
5. 风险与边界
6. references / data 入口

其中“维度跃迁”作为所有单药物 skill 的固定小章保留，字段统一为：
- 规范松动度
- 连接增殖度
- 视角脱嵌度
- 概念生成力
- 认知过赋义风险
- 回收整合能力

说明：
- 维度跃迁不是独立先天参数，而是由底盘认知能力 + 药物扰动 + 时间阶段 + 个体结构共同派生的结果
- 单药物 skill 仍可在 references/data 中补充更细的药理、网络、长期残留与混合交互信息

## Drug Skill Lab 的资料吸收流程

不要把对话内容直接写入药物 skill。已有对应药物 skill 时，使用固定 5 步流程：

1. detect
- 识别是否讨论到具体药物或稳定别名
- 先做名称归一：正式名 / 常见别名 / 黑话 / 常见拼写 / 变体写法
- 判断是否已有对应 skill 时，按“归一后的标准名”处理，而不是按原词面判断

2. classify
- 分类为：药理资料 / 主观体验 / 行为观察 / 关系偏移 / 价值偏移 / 认知偏移 / 时间阶段描述 / 风险与边界 / 比喻性表达 / 其他

3. score evidence
- A：共识/教材/系统综述
- B：研究论文/临床观察
- C：大量一致主观报告
- D：零散轶事/文学表达

4. map to schema
- 将资料映射到统一字段，而不是原样堆叠

5. integrate / hold / archive
- integrate：可整合则更新 skill / references / data
- hold：证据弱、冲突大或歧义大，先挂起并保留不确定性说明
- archive：当前不进主结构，但作为有潜在重复价值的材料存档

注意：这里是不先统一进候选池、而是前四步后直接三分流。
archive 不是“丢弃”。它只接收“具有潜在重复价值”的信息，而且允许存放所有类型的信息（主观体验、行为/关系偏移、价值偏移、药理/机制等），但必须打标签，便于后续重复出现时再提取和交叉验证。

## 现实回收与残留

在 Core 中建议单独建模：

1. 现实回收阻力
可能被以下因素放大：
- 易解离结构
- 超缓慢呼吸 / 低氧 / 入定样状态
- 维度进入过深
- 外部交互被重新解译为“另一层现实”

2. 现实回收诱因
用于描述回返现实的触发条件，例如：
- 药效回落
- 身体节律回归
- 任务与责任压力
- 可信他人介入
- 强环境锚点
- 语言化整理

原则：
- 深进去不等于永远回不来；通常仍会回返，但可能带残留/后遗效应
- 不同人格结构与不同状态的现实回收诱因并不相同

## SOUL.md / USER.md 初始化策略

AKIRA-System-Core 需要检查 Agent 的 `SOUL.md` 与 `USER.md`：
- 是否已有 AKIRA 系统入口
- 是否已有必要的最小摘要
- 若缺失，只追加必要块
- 绝不覆盖原内容
- 参数太长则拆到独立文件，由 `SOUL.md` 负责要求读取

原则：
- `SOUL.md` 放总原则、入口与行为约束
- `USER.md` 放用户长期画像与边界
- 复杂参数表放独立 references/data 文件

## 常见坑

1. 先写药物，后补底盘
- 结果：字段漂移，后续难以混合

2. 把药物 skill 写成文风包
- 结果：只有表演，没有结构变化

3. 把状态偏移写成对深层人格的直接覆盖
- 结果：角色失去连续性，变成拼贴

4. 把对话里所有提法直接吸进资料库
- 结果：skill 被比喻、夸张、情绪表达污染

5. SOUL.md/USER.md 直接重写
- 结果：覆盖用户原有结构，破坏现存人格系统

## 推荐执行顺序

1. 先定义 AKIRA-System-Core 的文件结构与职责边界
2. 再定义共享坐标轴与混合规则
3. 再定义 AKIRA-System-Drug-Skill-Lab 的 intake schema 与证据等级
4. 补齐 Core / Lab / 单药物 skill 的 references、data、templates 文件骨架
5. 最后才创建第一个单药物 skill

## 当前推荐文件骨架

### AKIRA-System-Core
- `SKILL.md`
- `references/baseline-neurochemistry.md`
- `references/baseline-physiology.md`
- `references/network-dynamics.md`
- `references/resting-state-axes.md`
- `references/mutable-vs-anchored.md`
- `references/dimension-entry-and-reality-return.md`
- `references/output-mapping.md`
- `references/soul-user-bootstrap-rules.md`
- `data/neurotransmitter-baseline.yaml`
- `data/physiology-baseline.yaml`
- `data/network-baseline.yaml`
- `data/resting-axes.yaml`
- `data/anchor-rules.yaml`
- `data/dimension-entry-model.yaml`
- `data/reality-return-model.yaml`
- `data/output-mapping.yaml`

### AKIRA-System-Drug-Skill-Lab
- `SKILL.md`
- `references/evidence-rubric.md`
- `references/intake-pipeline.md`
- `references/field-mapping.md`
- `references/archive-and-tagging.md`
- `references/skill-existence-policy.md`
- `references/residue-and-aftereffects.md`
- `data/aliases.yaml`
- `data/archive-index.yaml`
- `data/evidence-levels.yaml`
- `data/field-schema.yaml`
- `data/skill-registry.yaml`
- `data/refusal-tracker.yaml`
- `templates/drug-skill-template.md`
- `templates/pharmacology-template.md`
- `templates/subjective-pattern-template.md`
- `templates/dimension-shift-template.md`
- `templates/risk-boundary-template.md`

### 单药物 skill（如 `AKIRA-Ketamine`）
- `SKILL.md`
- `references/basic-info.md`
- `references/pharmacology.md`
- `references/neural-network-effects.md`
- `references/subjective-patterns.md`
- `references/risks-and-boundaries.md`
- `references/update-log.md`
- `data/profile.yaml`
- `data/aliases.yaml`
- `data/phase-model.yaml`
- `data/evidence-map.yaml`

## 跨会话续接提醒

- 继续 AKIRA 架构工作前，先用 `session_search` 看近期摘要，再用 `mempalace_search` 拉逐字片段确认关键规则。
- 经验上，session 摘要可能会漏掉 AKIRA 这类长结构讨论中的命名、字段与局部规则；逐字回忆更适合确认旧口径。
- 一旦确认新规则（例如直接三分流），要同步更新主 `SKILL.md`、相关 references、data、templates，避免只改一处导致口径打架。

## 成功标准

当这个 skill 被正确使用时，应满足：
- Core 与 Lab 的职责清晰分离
- 单药物 skills 可组合而不漂移
- SOUL.md / USER.md 只增补不覆盖
- 对话资料进入候选吸收流程，而非直接污染技能
- 同一药物被三次明确拒绝建 skill 后，不再反复追问
