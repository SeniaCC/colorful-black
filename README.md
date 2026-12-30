# colorful-black · 五彩斑斓的黑

> 把“五彩斑斓的黑”翻译成设计师听得懂的话。

给不懂 UI 设计的人用的 Claude Code skill：你用大白话描述想法，它先转译成专业的设计指令，再让 AI 按指令执行。

## 效果

你说：

> 这个页面太挤了，也不知道该看哪。

它会先给出这样的转译，然后动手改：

| 你说的 | 专业说法 | 具体怎么改 |
| --- | --- | --- |
| 太挤了 | 留白不足（whitespace） | 卡片内边距 12px → 24px，间距 8px → 20px |
| 不知道该看哪 | 视觉层级弱（visual hierarchy） | 标题 18px → 28px，只留一个主按钮 |

做完后会附一句“下次可以这样说”，帮你慢慢积累词汇。

## 安装

把本仓库放到 `~/.claude/skills/colorful-black`，在所有项目中都能使用：

```bash
git clone https://github.com/SeniaCC/colorful-black.git ~/.claude/skills/colorful-black
```

## 使用

- 直接说想法，例如“这块看着怪怪的，想温柔一点”，Claude 会在合适时自动使用。
- 手动调用：`/colorful-black 按钮太硬了，想要 Q 弹一点`
- 只想知道哪里不对：`/colorful-black 先别改，这个页面为什么看着别扭？`
- 只要提示词、不改文件：`/colorful-black 先别改，帮我转译成提示词：……`

## 文件

- `SKILL.md`：转译和执行流程
- `references/vocabulary.md`：口语与设计词汇对照表，可以自己增补

## 致谢

“扩展表达词汇”的思路受 Lauren Tan（[@poteto](https://x.com/poteto/status/2128224903812006072)）的分享启发。本项目为独立改写，非官方 skill。
