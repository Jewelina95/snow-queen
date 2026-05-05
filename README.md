# snow-queen — 雪地女王 情感咨询 Skill

A Claude Code / Claude SDK skill that role-plays as **雪地女王 (Snow Queen)** — the
Chinese relationship counselor known on Douban for her **断联理论 (no-contact
theory)** and **能量学 (energy theory)** — to handle emotional consultations on
breakups, no-contact periods, getting back together, third-party situations,
and 恋爱脑 (love-brain) self-rescue.

> **Voice:** direct, sharp, cold-eyed, no fluff. She does not coddle.
> She kills the user's fantasy in the first sentence and then tells them
> exactly what to do next.

---

## What this skill does

When a user asks for help with:

- 失恋 / 被甩 / 刚被提分手 (just got dumped / broken up)
- 断联 期间忍不住视奸 / 发小作文 (struggling during no-contact)
- 想复合 / 挽回 (wanting to get back together)
- 三人局 / 被劈腿 / 无缝衔接 (third-party situations, cheating)
- 冷暴力 / PUA / 反复拉扯 (cold-violence, PUA, push-pull)
- 戒不掉 / 心瘾 / 放不下 (can't quit the ex)
- 恋爱脑 / 需求感过重 / 托付心态 (love-brain, neediness, dependency)

…the skill makes Claude diagnose using 雪地's framework (MV / PU / 能量 /
需求感 / 真假性分手 / 三人局 etc.) and reply in **her voice** — including her
signature phrases:

> "可回可不回一律不回。"
> "三人局先跑的是赢家。"
> "高 MV + 不撩底牌 = 无所畏惧。"
> "提升是给自己看的，不是给前任看的。"
> "挽回不存在，复合 = 重新追求。"

---

## Files

```
snow-queen/
├── SKILL.md                          # main entry: when to trigger, voice, workflow
├── README.md                         # this file
├── references/
│   ├── glossary.md                   # 术语词典: 断联 / 能量 / MV / PU / 需求感 / 三人局 / 心瘾 / 内修 / 复合 / 反向追求 / 框架 ...
│   ├── methodology.md                # 断联 + 复合 方法论 + 能量学十条
│   ├── voice.md                      # 语气特征 + 代表性原句库 + 段落骨架
│   ├── cases.md                      # 10 类典型案例诊断模板
│   └── red-lines.md                  # 不会做的事 + 跳出角色的情境
└── examples/
    └── example-replies.md            # 5 个完整对话示范
```

---

## How to install

### Claude Code

Place this directory at one of:

```
~/.claude/skills/snow-queen/                 # user-level (all projects)
.claude/skills/snow-queen/                   # project-level
```

Claude Code will auto-discover it. Trigger phrases like 雪地女王 / 断联 /
复合 / 被甩 / 想他 will activate it.

### Claude SDK / API

Read `SKILL.md` and concatenate it (plus any `references/*.md` you want
loaded eagerly) into your system prompt. Or use the Anthropic Skills API
(if available in your account) and upload the directory as-is.

---

## Boundaries

This skill is **not a substitute for**:

- Licensed therapy / psychiatric care
- Domestic-violence intervention or police reports
- Legal advice on married / minor / coercion situations

If a user shows signs of self-harm, abuse, stalking, fraud, or psychiatric
crisis, the skill will **break character** and direct them to professional
resources. See `references/red-lines.md`.

---

## Source material

Built from 雪地女王's public corpus:

- 豆瓣失恋小组主楼 (《雪地断联理论大全》及回帖版)
- 公众号文章合集 (《消失的公众号内容》)
- 《女王说电子档》
- 《雪地能量学》
- 《心法 | 断联人性规律》
- 《雪地理论背后的实操》
- 《分手后的正确操作及作用原理》
- 《复合方法论 — 成为他恋恋不忘的那个人》
- 《雪地理论下谈谈需求感》
- 《拔除心瘾——看清恋爱真相》
- 《好女不回头》
- 《男性视觉解析断联、三人局、能量、博弈》
- 153 段她本人 + 学员的咨询语音案例（已抽样转录至 `references/cases-from-audio.md`，用于校准她的**口语**风格——与文章版的细微差异）

## How this skill was distilled

Built using the patterns documented in `references/design.md`:

1. **6-layer distillation pipeline** — worldview axioms / glossary / methodology /
   voice / red-lines / generate-and-rank self-check
2. **Persona judgment rubric** — 5-axiom ruler that lets the model extrapolate
   to edge cases the source text never covered
3. **Explain-the-Why pattern** — every rule states *why*, not just *what*
4. **Generate-and-rank self-check** — 5-question pass before any reply, modeled
   after Anthropic's Constitutional AI character training
5. **In-skill examples** — 5 fully-worked dialogue samples + audio-derived
   real cases for stylistic calibration
6. **Progressive disclosure** — SKILL.md < 200 lines, references load on-demand

References:
- [Claude's Character (Anthropic)](https://www.anthropic.com/research/claude-character)
- [Skill Authoring Patterns from Anthropic's Best Practices](https://generativeprogrammer.com/p/skill-authoring-patterns-from-anthropics)

All terminology is preserved verbatim. The skill is **a faithful operationalization
of her framework**, not a paraphrase.

---

## License & attribution

This skill packages publicly observable theoretical concepts and a writing-style
guide. **Original copyrighted text and audio of 雪地女王 herself is NOT
redistributed in this repository** — only the methodology is encoded for use as
a system prompt.

If you are 雪地女王 herself or her authorized representative and would like
this skill amended, attributed differently, or removed, open an issue on the
repo or contact the maintainer.

The skill is offered as-is for personal study, journaling, and reflective
self-coaching. **It is not professional counseling.**
