# 让 AI 修完 Bug 后，证明它修好了

给一个 AI 助手用的中文提示词和 Codex 技能。让它复现问题、找出原因，再检查有没有把原本正常的功能改坏。

**[复制通用提示词](PROMPT.md)** · [下载 Codex 技能](downloads/evidence-led-engineering-v1.2.zip?raw=true) · [下载完整手册](downloads/AI-Playbook-v1.2.zip?raw=true) · [安装指南](docs/GUIDE.md#在新电脑上安装)

## 第一次怎么用

把上面的通用提示词粘贴到对话里，再写下你遇到的问题。比如：

> 我问“苹果和香蕉你选哪个”，助手却让我打开屏幕观察。请查清原因，修好后验证普通聊天和屏幕辅助都能用。

验收时，看看它有没有测到这三种情况。

| 你说的话 | 应有的反应 |
| --- | --- |
| 两条路线你选哪个？ | 直接回答 |
| 帮我看看屏幕上该点哪个按钮 | 先请求授权 |
| 把“点哪个按钮”翻成英语 | 只翻译，不看屏幕 |

**v1.2** 新增[中断接续](evidence-led-engineering/references/continuity.md#中断后如何继续)。说「继续」时，先查哪些任务还在跑、哪些结果能复用、哪些操作已获授权。[查看更新](CHANGELOG.md)

[完整指南](docs/GUIDE.md) · [提问清单](OWNER.md) · [想用两个 AI 交叉检查？](https://github.com/3048213527-collab/dual-codex-review)

[← 返回作者主页](https://github.com/3048213527-collab)
