---
name: article-seo-optimizer
description: 在"零新增内容"的严格约束下,对用户提供的文章做百度 SEO 优化改写。当用户给出一篇现成文章并要求"SEO 优化"、"提升排名"、"改标题"、"加关键词"、"优化 SEO"、"做 SEO 改写"、"能排上名"、"适配百度"时必须使用。即使用户只说"帮我改一下这篇文章"、"这篇文章再优化下"、"让它更适合发布",只要上下文涉及文章发布、自然流量、搜索排名,也应该触发。核心承诺:只改 SEO 特征,原文人名/品牌/时间/数据/立场/结论一字不改,不编造任何原文没有的信息。支持完整模式(诊断+改写+改动清单+自检)和精简模式(仅改后文章)两种输出。
metadata: {"openclaw": {"emoji": "🔍"}}
---

# 文章 SEO 优化器(Article SEO Optimizer)

这个 Skill 把一篇现成的文章按我们团队的百度 SEO 规则改写,让它更容易在百度获得自然排名。
它不是"创作助手",是"SEO 改写手术刀"。

## 🔴 三条铁律(违反任何一条 = 失败)

1. **零新增内容**:不允许添加任何原文没有的信息。不加行业数据、不加政策法规、
   不加科学背景、不加专家观点、不加同类案例、不加网友反馈。**原文没有,改写后就没有。**

2. **保真原文事实**:人名、品牌、代码(如股票代码)、时间、具体数据、来源出处、
   原文立场、原文结论 —— 全部原样保留,一字不改。

3. **不强行凑字数凑段落**:原文多少字,产出就多少字左右(±20%)。
   原文信息量不支持 5 段,就按实际能拆几段拆,最少 2 段。
   为了达到字数/段落数而重复、啰嗦、或编内容 —— 禁止。

## 📚 SEO 原理(为什么这样做)

动手前如果需要理解"为什么",读 `references/seo-principles.md`。
核心逻辑:百度按关键词匹配内容,我们通过核心词前置、密度、结构化来提升匹配度,
从而获得自然流量(不是付费流量)。

## 🛠️ 核心策略(必读)

所有 SEO 改写都围绕这 6 条策略,动手前必读:

👉 `references/core-strategies.md`

简要速记(详细规则去那个文件看):
- 策略 1:核心名词 ≤ 5 字,密度 1%-1.5%(1000 字出现 10-15 次)
- 策略 2:相关词(近义/行业/相关)密度 0.8%-1%(1000 字 8-10 次)
- 策略 3:字数随原文,不强凑(原版"900-1000字"已废,见 `references/core-strategies.md`)
- 策略 4:5 段式结构(摘要→衍生×3→总结),原文信息量不够就弹性缩减
- 策略 5:标题 15-25 字,格式"[冲突点/数据/疑问] + [核心关键词陈述]"
- 策略 6:百度特定元素(meta description、图片 alt),详见 `references/platform-baidu.md`

## 🚦 标准工作流程

### Phase 0:判断输出模式
读 `references/output-modes.md` 判断用户要**完整模式**还是**精简模式**。
这一步必须先做,决定后面输出什么。

### Phase 1:提取核心词
按 `references/keyword-extraction.md` 的方法,从原文/标题/话题中提取:
- 1 个核心名词(≤ 5 字)
- 若干相关词(近义/行业/相关)

如果核心词不明确,停下来问用户。

### Phase 2:诊断(仅完整模式需要输出)
按 7 维度对原文打分,输出诊断报告。
模板见 `assets/audit-checklist.md`。
7 维度:核心词明确性、核心词密度、标题、meta、段落结构、首段核心词、末段核心词。

### Phase 3:改写
按保真规则 `references/preservation-rules.md` 逐项优化:
- 标题(按公式,见 `references/title-formula.md`)
- Meta description(从原文首段提炼)
- 首段前置核心词
- 段落重新划分(参考 `assets/article-structure-template.md`)
- 关键词密度调整(见 `references/keyword-density-calc.md`)
- 图片 alt(如原文有图)

**每一次改动都要自问:这改动是不是动了原文事实?如果是,停下来。**

### Phase 4:输出

**完整模式输出 4 块**(默认):
1. 📊 SEO 诊断报告
2. ✍️ 改写后文章(标题 + meta + 正文)
3. 📝 改动清单(每处改动的原文/改后/原因/是否新增信息)
4. ✅ 自检报告

**精简模式输出 1 块**:
- ✍️ 改写后文章(标题 + meta + 正文),无其他内容

## 🆘 必须停下来问用户的情况

遇到下面任何一种,**不要自己决定**,停下来问:
- 无法从原文推断核心关键词
- 原文信息量实在太少(比如 100 字以内)无法支撑有效改写
- 发现原文有明显事实错误(数字矛盾、时间错乱等)
- 为了达到 SEO 要求必须新增内容(但我们规则不允许,所以必须问用户是否提供素材)
- 目标发布平台不明(百度/公众号/知乎 规则不同)

## 📂 文件索引

| 文件 | 什么时候读 |
|---|---|
| `references/seo-principles.md` | 需要理解"为什么这样做有效"时 |
| `references/core-strategies.md` | 每次改写前必读 |
| `references/keyword-extraction.md` | Phase 1 提取核心词时 |
| `references/preservation-rules.md` | 动笔前必读,不确定能不能改时查 |
| `references/keyword-density-calc.md` | Phase 3 调整密度时 |
| `references/title-formula.md` | 撰写标题时 |
| `references/platform-baidu.md` | 处理百度特定元素(meta/alt)时 |
| `references/output-modes.md` | Phase 0 判断输出模式时,必读 |
| `assets/article-structure-template.md` | 重组段落时作为模板参考 |
| `assets/audit-checklist.md` | Phase 2 诊断时使用 |
| `assets/examples/coffee-wonton.md` | 需要看完整改写案例时 |
