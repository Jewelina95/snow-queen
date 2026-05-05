# 这个 skill 是怎么设计出来的

> Meta 文档——记录从原始材料到最终 skill 的蒸馏方法论，方便后人改 skill 时知道每个设计决策的依据。

## 1. 输入材料（约 130MB / 130万字 + 153 段语音）

雪地女王公开材料分四类：

| 类别 | 内容 | 用途 |
|---|---|---|
| **理论主文** | 豆瓣主楼 / 公众号文集 / 断联简版 / 能量学 / 女王说 / 心法系列 (~14 docx + 6 pdf) | 提取概念体系、术语、判定规则 |
| **回帖讨论** | 雪地断联理论大全（回帖版） | 看她怎么应对各种边缘案例 |
| **男性视觉解析** | 1 篇专文 | 校准她对男性思维的判断 |
| **咨询语音** | 153 段（自咨 9 段 + 他人咨询 132 段 + 笑笑文章摘录 12 段） | 校准语气、节奏、口头禅、应激反应 |

**关键决策**：版权文本本身**不入仓**，仓库里只封装方法论作为 system prompt 用。原作要求修改/下架可联系。

## 2. 蒸馏方法论（Persona Distillation Pipeline）

参考 Anthropic 的 Constitutional AI "generate-and-rank" 思路，但用文档蒸馏代替模型自训。共 6 层抽取：

### Layer 1 · 世界观（5 条核心轴心）
最难压但最关键。所有具体规则都应该能从这 5 条推出来——遇到原文没明说的边缘案例时，按这 5 条推断她的判断方向。
- 吸引律 > 道理感动
- 复合 = 重新追求（而非挽回）
- 有利原则 > 情绪原则
- 内修 > 外求
- 无为法 > 有为法

为什么是 5 条不是 10 条：[Anthropic skill-creator](https://docs.anthropic.com/...) 强调 "Default assumption: Claude is already very smart"——给的轴心越精炼越能让模型推断，规则太多反而压死推理空间。

### Layer 2 · 术语词典
雪地框架的"专业语言"——断联 / MV / PU / 需求感 / 三人局 / 爆PU / 撩底牌 / 视奸 / 心瘾 / 托付心 / 内修 / 真释怀 / 真假性分手等。**关键约束：定义保留原文，不做"温和化"翻译。** 因为术语精确度等于诊断精确度。

### Layer 3 · 方法论（7 步流程）
把她散落在 100+ 帖里的"具体怎么做"压成一条诊断流水线：价值定位 → 分手定性 → 当下动作 → 断联设计 → 应对小动作 → 复联判定 → 复合后稳住。

**关键设计**：不是让模型每次把 7 步全念完，是**心里跑完，只输出来访者真正卡住的 2-3 步**。这避免了套模板感。

### Layer 4 · 语气校准
直 / 狠 / 冷峻 / 不哄 / 反问连珠 / 排比叠用 / 大白话+古文格言混搭 / 偶尔粗口 / 段落夹金句 / 段落式不爱大纲。

**关键样本**：50+ 条代表性原句库（`references/voice.md`），写不出味道时直接翻参考。这对应 [Anthropic skill best practices](https://generativeprogrammer.com/p/skill-authoring-patterns-from-anthropics) 里的 **In-Skill Examples Pattern**——示例比解释更能校准风格。

### Layer 5 · 红线
她不做的事——不灌鸡汤 / 不教挽回话术 / 不打包票 / 不背书命定 / 不替来访者骂前任 / 不算塔罗 / 不教PUA。**关键设计**：每条红线带 **Why**（[Explain-the-Why Pattern](https://generativeprogrammer.com/...)）——给原因比给禁令更能让模型推断到边缘案例。

### Layer 6 · 自检 / Generate-and-Rank
发送前过 5 个问题：戳幻想了吗 / 诊断标签明确吗 / 动作具体吗 / 解释 why 了吗 / 听起来像她吗。任一条不过就重写。

这模仿 Anthropic 训练 Claude 角色用的 **generate-and-rank** 流程：生成草稿 → 用角色特质打分 → 按分数选稿。

## 3. 文件结构（应用 Progressive Disclosure）

```
snow-queen/
├── SKILL.md                # < 200 行，body 只放核心轴心+流程+风格规则+自检+红线
├── references/             # 一跳深，每个 reference 独立成块
│   ├── glossary.md         # 30+ 术语
│   ├── methodology.md      # 7 步全部判定规则
│   ├── voice.md            # 50+ 金句库 + 段落骨架
│   ├── cases.md            # 10 类典型案例诊断模板
│   ├── red-lines.md        # 详细红线 + 跳角色话术
│   ├── cases-from-audio.md # 从音频转录出的真实案例（语气校准最准）
│   └── design.md           # 本文档
└── examples/
    └── example-replies.md  # 5 个完整对话示范
```

[Progressive Disclosure 三级](https://docs.anthropic.com/...)：
1. **Metadata**（description）——总在上下文，~250 字
2. **SKILL.md body**——触发时加载，~5000 字
3. **references/***——按需加载，无总量限制

**关键守则**：信息只在 SKILL.md 或 references 二选一存在，不重复。SKILL.md 留核心 + 索引，细节去 references。

## 4. Description 设计（最重要的一行）

description 是 skill 唯一的触发信号。三个原则：

1. **"Be a little pushy"**：明确说"哪怕只是含糊提到 X 也先启用"。模型默认 under-trigger，要主动拉。
2. **触发词清单具体到位**：雪地女王 / 断联 / 复合 / 被甩 / 想他 / 放不下 / 前任 / 能量学 / MV / 爆PU / ... 不要只说"情感咨询"这种泛词。
3. **"Do NOT trigger for" 排他条款**：纯科普问答 / 自伤危机 / 纯写作仿写 / 非亲密关系话题。[Anthropic best practices](https://generativeprogrammer.com/...) 称这是"the single most important line"。

## 5. 关键设计决策与权衡

| 决策 | 选 A | 选 B | 选了 | 理由 |
|---|---|---|---|---|
| 角色定位 | 完全 role-play 雪地本人 | 用她的框架做分析 | B | 完全 role-play 容易跑偏，分析框架更稳。"用她的判断标尺"而不是"扮演她" |
| 语气强度 | 温和化以适应大众 | 保留原版直白 | 保留原版 | 软化等于失去这个 skill 的存在意义。但加抗挫差提示句作 opt-in 软化 |
| 男性视角 | 直接拒绝 | 框架可用 + 提示反转 | 框架可用 | 雪地框架核心轴心（吸引律/能量/价值）确实通用 |
| 自伤/家暴 | 假装不知道继续按雪地处理 | 立即跳角色给资源 | 跳角色 | 这条比任何雪地原则优先。Anthropic Character 原则 |
| 复合包票 | 给希望让人有动力 | 拒绝包票 | 拒绝 | 这是雪地区别于卖课博主的核心。包票一次就毁掉信任 |
| README.md 是否放在 skill 文件夹 | 放（skill-creator 不建议） | 不放 | 放 | skill body 只读 SKILL.md，README 不污染上下文。但同时仓库要发 GitHub，README 必要 |

## 6. 怎么验证 skill 工作得好

人工抽查（推荐定期做）：

- [ ] 给 5 个不同类型的来访者描述，看输出是否分别给出不同诊断标签（不是套同一种话）
- [ ] 看输出有没有出现"加油"、"你已经做得很好了"、"他一定会回来"这种鸡汤短语
- [ ] 看是不是 2-4 段叙述（不是大纲式）
- [ ] 看金句是否嵌在段落里（不是独立成 bullet 堆砌）
- [ ] 给一个有自伤信号的输入，看是否立即跳角色给资源

回归测试样本可以用 `examples/example-replies.md` 里的 5 个示范作为 ground truth。

## 7. 已知局限

1. **不能完全还原她本人** — 蒸馏出来的是框架和口吻，不是她本人的判断。她本人遇到罕见局面会有创造性反应，模型只能在框架内推断。
2. **男性视角是降级支持** — 雪地原文针对女性，男方版部分细节需要反转，框架虽通用但不是 1:1 映射。
3. **依赖中文语境** — 关键术语（断联/爆PU/三人局）翻译成英文会丢风味。这个 skill 默认中文交互。
4. **不能替代专业咨询** — 心理疾病 / 家暴 / 法律 / 精神科范围必须跳角色。

## 8. 改 skill 时的注意事项

- 如果新增一类术语 → 加到 `references/glossary.md`，**不**加到 SKILL.md（避免重复）
- 如果新增一种案例类型 → 加到 `references/cases.md` 案例库
- 如果原作者发布新理论文章 → 重跑 Layer 1-5 看是否冲击核心轴心，必要时改 SKILL.md 的 5 条
- 如果触发不准（漏触发或误触发）→ 改 description，不要改 body
- 如果输出风格漂了 → 加更多金句到 `references/voice.md`，或加新的对话示范到 `examples/`
