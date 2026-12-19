# Evidence-Led Engineering · 人机协作与工程验收

给 AI 一套做事方法。用它排查故障时，先复现问题，再保护原来正常的场景，最后拿修改前后的结果来验收。

**1.1 更新**　追加工作前衡量边际成本与边际收益。用[四个例子](evidence-led-engineering/references/verification.md#投入与验证范围)判断什么时候该重测、换方法或收尾。安全保护和必验项照常执行。

## 换电脑后第一次用

把下面一段交给新电脑上的 Codex，每台电脑安装一次即可。安装前可先打开 [技能说明](evidence-led-engineering/SKILL.md) 查看内容。

```text
请用 $skill-installer 从 https://github.com/3048213527-collab/evidence-led-engineering/tree/main/evidence-led-engineering 安装 evidence-led-engineering。若已有同名版本，先核对内容，不覆盖本地修改。完成后告诉我是否能调用。
```

## 每次开工

在 Codex 打开项目，发下面这句话，把括号里的内容换成自己的需求。

> 用 $evidence-led-engineering 帮我完成【目标】。保留【现有功能】，用【具体验收场景】验证。先在本地修改和测试，发布前等我确认。

技能只提供工作方法。换电脑时还需要另外带上项目文件和上次的进度记录。

## 其他用法

**普通聊天**　打开 [通用提示词](PROMPT.md)，复制全文到新对话，末尾加上自己的任务。

**Codex 用户**　下载 [独立 Skill](evidence-led-engineering-v1.1.zip)，解压后把整个 evidence-led-engineering 文件夹放进用户主目录的 .agents/skills/。在 Codex 里输入下面这句。

> 用 $evidence-led-engineering 检查为什么“苹果和香蕉你选哪个”会触发看屏幕。先只读，找出误判原因，给出能证明修好且不影响真正看屏幕需求的测试。

预期得到一组可以对照的结果。普通选择题直接进入聊天，明确要求看当前画面时才进入屏幕授权流程，用户拒绝后不采集画面。只有拿到实际测试结果才能说通过。

**想自己改这套方法**　下载 [完整手册](AI-Playbook-v1.1.zip)，包含 Skill、使用者指南和可编辑的提示词。两个包选一个即可。

## 人与 AI 的工程协作手册 · 1.1

目标明确，技术路线开放，工程底线严格，最终结果可验证。

- [我怎样提出问题](OWNER.md) 用于梳理想法、判断方案和真人验收。
- [直接复制的提示词](PROMPT.md) 适合任何助手。粘贴后补一句具体任务和权限即可。
- [Codex Skill](evidence-led-engineering/SKILL.md) 可按需调用。例：用 $evidence-led-engineering 评审这次升级为什么变慢，先只读，不改代码。另一个例子：修复误判并在隔离环境回归，不部署。
- [术语与十项原则](evidence-led-engineering/references/principles.md) · [验证方法与案例](evidence-led-engineering/references/verification.md) · [技术选型与接续](evidence-led-engineering/references/continuity.md)

对话开场示例：用户只想问两个方案更喜欢哪个，软件却要求开启屏幕。希望普通问法都能正常发送，保留真正的屏幕辅助和权限保护。你决定实现方案，先交付可复现证据和隔离修复，发布由我决定。

更新时优先增加能改变判断的案例、边界和证据。项目路径、版本、温度阈值、授权次数和具体工具留在各项目。此目录为本地资料，不包含第三方实现或任何账号授权。
