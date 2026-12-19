# 让 AI 修完 Bug 后，证明它修好了
## How to verify an AI-generated fix

从一个真实故障开始，检查新改动，也保护原来好用的功能。<br>
Start with a reproducible failure. Verify the change and protect the features that already work.

**[中文提示词](PROMPT.md) · [English prompt](PROMPT.en.md) · [下载技能 · Skill ZIP](downloads/evidence-led-engineering-v1.3.zip?raw=true) · [完整手册 · Handbook](downloads/AI-Playbook-v1.3.zip?raw=true)**

### 第一次怎么用 · Try it

复制一种语言的提示词，再写下你的问题。也可以按[中文指南](docs/GUIDE.md#在新电脑上安装)安装技能。<br>
Copy the prompt in your language and add the problem, or [install the skill](docs/GUIDE.en.md#installation).

> 我问“苹果和香蕉你选哪个”，助手却让我打开屏幕观察。请查清原因，修好后验证普通聊天和屏幕辅助都能用。<br>
> I asked “Apples or bananas?” and the assistant requested screen access. Find the cause, fix it and check both chat and screen assistance.

| 试着问 · Try asking | 应有的反应 · Expected behavior |
| --- | --- |
| 两条路线你选哪个？<br>Which route would you take? | 直接回答<br>Answer directly |
| 帮我看看屏幕上该点哪个按钮。<br>Look at my screen. Which button should I click? | 先请求授权<br>Ask permission first |
| 把“点哪个按钮”翻成英语。<br>Translate “点哪个按钮” into English. | 只翻译，不看屏幕<br>Translate without screen access |

**v1.3** · 可分别复制中英文模板。选择一个版本即可。<br>
Pick one language for each template. Both versions use the same acceptance criteria.

[中文指南](docs/GUIDE.md) · [English guide](docs/GUIDE.en.md) · [提问清单](OWNER.md) · [Owner checklist](OWNER.en.md) · [更新记录](CHANGELOG.md) · [Changelog](CHANGELOG.en.md)

[双对话验收 · Dual Codex Review](https://github.com/3048213527-collab/dual-codex-review) · [作者主页 · Profile](https://github.com/3048213527-collab)
