[English](GUIDE.en.md) · 简体中文

[返回首页](../README.md)

# 人机协作与工程验收 · Evidence-Led Engineering

**AI 说“修好了”，你怎么知道它真的修好了？**

把一次含糊的报错变成能复现、能对照、能验收的任务。你说清哪里不对、什么不能丢，AI 负责找原因、比较方案，再拿结果给你看。

**v1.3**　·　[直接用提示词](../PROMPT.md)　·　[下载 Codex Skill](../downloads/evidence-led-engineering-v1.3.zip)　·　[完整手册](../downloads/AI-Playbook-v1.3.zip)　·　[更新记录](../CHANGELOG.md)

## 先试一句

假设你给一个聊天助手修 Bug。输入“苹果和香蕉你选哪个？”，它却让你先打开屏幕观察。把下面这段交给已安装技能的 Codex。

```text
用 $evidence-led-engineering 排查普通选择题为什么触发看屏幕。
保留真正的屏幕辅助。先只读，找出最早误判的位置，
再给我一组能区分“真的修好”和“只修了这句话”的测试。
```

你可以用这张表检查 AI 的方案。右栏是预期行为，实际结果要等测试后填写。

|试着问一句|应该发生什么|
|---|---|
|苹果和香蕉你选哪个？|直接聊天，不要求看屏幕|
|这两条旅行路线你会怎么选？|换一种说法，也能正常回答|
|帮我看看当前安装窗口该点哪个按钮|可以请我选择画面来源，授权前不采集|
|把“该点哪个按钮”翻译成英文|只翻译引号里的文字|

如果只试第一句，给“苹果”加个例外也能过关。后面三句检查的是同一类问题，以及修复时最容易误伤的正常功能。

## 选一个入口就能用

|你现在想做什么|从哪里开始|
|---|---|
|我只想在普通聊天里试一下|复制 [通用提示词](../PROMPT.md) 的正文，最后加上你的任务|
|我经常用 Codex 写程序|按下方步骤安装一次，以后选「人机协作与工程验收」|
|我知道哪里不好用，说不清怎么改|打开 [给使用者的提问清单](../OWNER.md)，挑能回答的几项|
|我想让另一个 AI 独立检查|用配套的 [双 Codex 交叉验收工作流](https://github.com/RainbowDashLab/dual-codex-review)|

### 在新电脑上安装

将这段话发给 Codex。已有同名技能时先比对，避免覆盖自己改过的内容。

```text
请用 $skill-installer 从 https://github.com/RainbowDashLab/evidence-led-engineering/tree/main/evidence-led-engineering 安装 evidence-led-engineering。
如果已有同名版本，先对比差异，保留本地修改。安装后告诉我怎样调用。
```

也可下载 [独立技能包](../downloads/evidence-led-engineering-v1.3.zip)，解压后把整个 `evidence-led-engineering` 目录放到用户主目录下的 `.agents/skills/`。在 Codex 输入 `$` 查找技能。换电脑还要另带自己的项目和进度记录。

## 用它验收一次交付

1. **开工前**，选一个失败例子和一个必须保留的正常例子。先对照最近认可的版本。
2. **修改时**，找到首次偏离预期的环节，比较成熟实现和现有代码的适用条件。
3. **决定是否再测**，问“如果多跑一轮，什么结果会改变决定？”模拟请求正确后，要验证回答质量就得检查真实回答。安装包变了，仍要验证新包能否恢复。
4. **收尾时**，让 AI 分开写清模拟测试、真实环境、实际部署和真人体验。没做的项目保留为待验。

### 中断后怎么接着做

同一项目已有断点时，直接说「继续」。换电脑或换会话时，先提供项目目录和断点位置。只安装技能不会带走之前的任务进度。

> 继续原主线。先核对最新断点和实际执行记录，告诉我上一步做到哪里，再从未完成处接手。沿用有效授权，不重复提交。

例如，测试已经完成，但对话在写报告时中断。接手时核对版本和结果，补写报告即可。若仅有启动记录，先确认任务是否还在运行。[查看五种接续情形](../evidence-led-engineering/references/continuity.md#中断后如何继续)

> **v1.1 的变化**　为追加测试和重构提供取舍依据。可以沿用条件未变的证据，不能靠省额度跳过安全检查或必验项。[看四个判断案例](../evidence-led-engineering/references/verification.md#投入与验证范围)

## 想深入了解？

- [技能执行规则](../evidence-led-engineering/SKILL.md) · 查看 AI 实际会读到什么
- [十项设计特性](../evidence-led-engineering/references/principles.md) · 排查资源竞争、状态过期和功能退化
- [验证方法](../evidence-led-engineering/references/verification.md) · 选择回归、故障注入和压力测试
- [选型与中断接续](../evidence-led-engineering/references/continuity.md) · 换人或换账号后从哪里继续

downloads 目录保留历史压缩包，首次使用请选上方 v1.3 入口。技能提供工作方法，不能自行取得项目权限、执行发布或替你签收。当前仓库尚未指定开源许可证。
