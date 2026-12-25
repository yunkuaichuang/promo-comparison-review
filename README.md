# promo-comparison-review

Comparison reviews that set selection criteria first, apply them evenly, and conclude by audience.

## What it does

Comparison reviews that set selection criteria first, apply them evenly, and conclude by audience. It is a writing skill for AI assistants: give it your product, evidence, platform, and audience, and it produces a draft that leads with reader value, shows real process, states limits honestly, and discloses any promotional relationship.

## 中文说明

先立选型标准再逐个套用、按人群给结论的测评稿写法，避免陪跑式横评。

适合掘金、B站、头条、知乎等平台；读者正在几个同类工具或方案之间选型时用。

## Structure / 行文结构

1. 先写选择难题：读者到底卡在哪
2. 先立 3–5 条选型标准，并说明为什么是这几条
3. 逐个套用同一模板：定位 / 适用场景 / 实测结果 / 缺点
4. 按人群或阶段给结论，不给一个万能冠军
5. 写清自己产品的位置并披露利益关系，未亲测的明确标注

## Example / 示例

Prompt:

```text
帮我对比三类写作工具，标准是选题来源、成稿质量、发布衔接，我只亲测过其中一类。
```

Output (excerpt):

> 先立标准：选题来源、成稿质量、发布衔接。通用对话工具强在自由，弱在没有选题流；垂直工具强在流程完整，弱在适用面窄。按阶段选：找选题时看来源，成稿时看质量与出处，发布时看格式衔接。披露：其中一类是我自己做的，未亲测的已标注未亲测。

## Usage / 用法

Copy `SKILL.md` into your AI assistant's skills directory, or paste its contents as instructions before asking for a draft. Provide: what you are promoting, a one-line positioning (for whom, solving what), real evidence (your own test process, comparisons, or data with sources), the target platform, and the audience.

把 `SKILL.md` 放进你的 AI 助手技能目录，或在请求写稿前把内容作为指令粘贴进去。需要提供：推广对象、一句话定位（给谁、解决什么）、真实证据（自测过程、对照或标注来源的数据）、目标平台、目标人群。

## Rules / 规则

- No fabricated cases, reviews, or numbers; label every figure with its source.
- No promises of virality, follower growth, or income; state limits and downsides.
- Disclose promotional relationships and follow each platform's marketing and AI-content rules.
- 不编造案例、好评与数据；数字标注来源。
- 不承诺爆款、涨粉与收益；缺点与边界照写。
- 披露利益关系，遵守各平台营销与 AI 内容规则。

## License

Apache-2.0

---

Part of the open skill library maintained at [yunkuaichuang.com](https://yunkuaichuang.com?utm_source=github&utm_medium=readme&utm_campaign=promo-comparison-review).
