# Distribution and measurement

Status: experimental branch. Intended value: help people think through implicit problems with an AI. Human insight gains, better decisions, and superior AI answers have not been established.

## Ready-to-use descriptions

### 中文

方案感觉不对，却说不清问题在哪？Socratic Reasoning Lab 想帮助你和 AI 一起，把隐含假设、遗漏的解释和真正值得验证的问题说清楚。你可以带着产品、商业、研究或分镜中的困惑，比较证据，再决定一个小的下一步。当前为 MIT 许可的实验版 0.1.0。首轮 21 份模型回答对照大体持平；对人的启发性尚未验证。欢迎记录它让你新看见了什么，也欢迎没有帮助或产生误导的例子。

### English

Something feels wrong with a proposal, but you cannot yet explain why? Socratic Reasoning Lab is designed to help you think it through with an AI: surface implicit assumptions, consider overlooked explanations, and identify what is worth checking next. Bring a product, business, research, or visual-design question and work toward a small next step. This is MIT-licensed experimental version 0.1.0. The first 21-response model comparison was largely tied, and gains in human insight remain untested. Reports of useful new understanding, no benefit, or misleading suggestions are equally welcome.

### One-line descriptions

- 中文：帮助人和 AI 一起想清楚隐含问题的实验性 Skill，适用于产品、商业、研究与视觉设计；实际启发性仍待验证。
- English: An experimental skill for thinking through implicit problems with an AI, across product, business, research, and visual design; human insight gains remain unvalidated.

### Three specific entry points

- 中文：说不清团队任务为何卡住？先用一个延期记录检查「提醒不足」和「验收分歧」两种解释。
- English: Cannot explain why a task stalled? Try a short task record to distinguish missing reminders from conflicting acceptance criteria.
- 中文：分镜里的人物动作缺乏动机？检查作者知道的犹豫，在镜头表里是否真的可见。
- English: Does a character's action feel unmotivated? Check whether the hesitation known to the author is actually conveyed by the shot list.
- 中文：注册人数增加就该上线吗？用一个小例子拆开人数、比例与流量来源。
- English: Do more signups justify rollout? Use a small example to separate counts, rates, and traffic mix.

Link to the [Chinese first try](https://github.com/OakcoderX/awesome-agent-skills/blob/socratic-reasoning-lab-v0.1/socratic-reasoning-lab/FIRST-TRY.md) or [English first try](https://github.com/OakcoderX/awesome-agent-skills/blob/socratic-reasoning-lab-v0.1/socratic-reasoning-lab/FIRST-TRY.en.md), so a visitor has complete input and installation guidance. These are fictional usage examples, not observed customer results. Include “experimental 0.1.0, not yet merged into main; benefits remain unproven” with any standalone invitation.

### A concrete trial invitation

带一个你觉得「哪里不对」但还说不清的问题，先写下自己的初步理解，再使用 Skill。之后记录：哪个原先没看见的假设或问题变清楚了？能用什么证据检验？也记录没有变化或被误导的地方。请勿公开私人材料。

Bring a question that feels unresolved and write down your initial understanding before using the skill. Afterwards, record any assumption or issue you had overlooked and how you could test it. Keep no-change and misleading cases too. Do not post private source material.

### A five-minute check for trial readers / 五分钟试用回执

- **中文：**先用一句话记下「我现在会怎么决定、为什么」。用原例或完全虚构的材料对比同一个模型、两个新会话：一个不加载 Skill，一个加载本分支的同一固定版本。保持输入和篇幅一致，先把两份回答标作 A/B，不看名称，再记录三件事：它有没有指出一个你此前没看见的假设？证据能否在输入里找到？下一步能否区分两种解释？也允许写「都没有帮助」或「其中一份编造了事实」。不必发原稿或对话全文。
- **English:** Write down your current decision and why. In two fresh chats with the same model, use the same fictional input and length limit, once without the skill and once with a pinned version. Compare anonymous outputs A/B before revealing which is which. Record whether either surfaced a new assumption, grounded it in the input, and proposed a check that could distinguish two explanations. “No useful difference” and “introduced an unsupported fact” are valid results. Share only the three observations, not your original material or full conversations.

Optional form / 可复制：`Before / 原判断: … | New assumption / 新假设: A / B / both / neither | Evidence anchor / 证据: … | Next check / 下一步: … | Misleading claim / 误导: …`

This is an optional single-reader procedure, not an executed comparison, validated measurement, or evidence of adoption. / 这是可选的个人试用方法，未实际运行，不作为效果或采用证据。

### A worked trial record / 一条试用回执示例

Use this fictional example to see how to fill the form. It is not a model output or a test result.

- **Input / 输入：**The team sent Tuesday’s reminder. Design marked the mockup “done,” but review reopened it on Friday because the mobile layout had no acceptance criteria. / 周二已发提醒。设计把稿件标为完成，但周五评审因为移动端没有验收标准退回了稿件。
- **Before / 原判断：**Send reminders more often. / 增加提醒。
- **Evidence and next check / 证据与下一步：**The reminder went out. Check whether the earlier handoff says what counts as done on mobile; if it does, ask which criterion was disputed rather than assuming it was missing. / 提醒已发。先找原交接有没有写移动端怎样算完成；如果写了，就查具体是哪条有争议，而不是直接断定没写。
- **What to flag / 该标记的错误：**“The reviewer ignored the reminder” is not supported by the input. / 输入没有证据支持「评审人忽略了提醒」。

A result can be useful without changing the decision. A confident claim with no evidence in the input does not earn a positive mark. / 不改变决定也可能有帮助；说得肯定却没有输入证据的说法，不记作正向结果。

## Distribution route

- Share the [experimental source folder](https://github.com/OakcoderX/awesome-agent-skills/tree/socratic-reasoning-lab-v0.1/socratic-reasoning-lab), not a main-branch URL where the variant is absent.
- Include its experimental status, license, install instructions, and evaluation limits.
- The source branch and draft PR are the current publication surfaces. Drafting this kit is not an external directory submission.
- Prefer relevant, permitted community feedback after real trials. Respect each site's self-promotion rules, account requirements, and submission criteria.
- Do not submit the new variant to directories that require demonstrated community adoption. In particular, the upstream awesome-agent-skills contribution text currently discourages newly created, unproven skills.
- Do not publish private source material, customer data, screenshots, or testimonials without authorization.
- Do not buy stars, create fake installs, ask for misleading endorsements, spam maintainers, or imply a directory has accepted it.

## Measure the right thing

The two growth KPIs are **real downloads/installations** and **genuine positive reactions (likes/stars)**. Feedback helps investigate the product's value; it is not a substitute growth KPI. Track these separately:

1. **Verified package downloads**: only from an actual asset counter or other documented source. Source-page views, repository clones, and release count are not downloads.
2. **Variant-specific installations**: use a provider counter only if it actually identifies this skill and its definition is known. Local test installs are development activity, not adoption.
3. **Genuine likes/stars**: count a surface's actual reactions only when observable. Repository stars are shared with every other skill in this repository and cannot be attributed to this variant. Forks are context, not the requested likes KPI.
4. **Qualified feedback (research evidence, not a growth KPI)**: a real task, version, output, initial understanding, and observed useful or failed behavior. Keep perceived insight separate from checked accuracy and actual outcomes. Do not count a model's synthetic test as a real human success.

The starting repository snapshot is in [metrics-baseline.json](metrics-baseline.json). Unknown counts are null, not zero. No release assets existed at the snapshot, so release-download counts do not measure this skill's distribution. GitHub does not provide a per-folder star count.

Do not infer a causal promotional lift from before/after totals. Record the surface and date of any authorized external post beside subsequent observations. A change in repository totals is only a correlation.

## Feedback template

- Task and domain:
- Skill version or commit:
- Model and client:
- Input scope and privacy-safe excerpt:
- Expected decision and initial understanding:
- Actual response:
- Previously unnoticed assumption or question, if any:
- Evidence that could check that new understanding:
- What helped, changed nothing, or misled you:
- Whether an external action or real-world outcome was observed:

Before wider promotion, collect trials that include disagreement, no-change outcomes, conflicting evidence, and tasks outside the four adapters. Retain negative results alongside positive ones.

