# osc2026-guide

面向 MoonBit国产开源生态大赛 OSC 2026 和月度黑客松选手的全流程 Agent skill。

还没定题，或想判断一个想法是否值得做，可以从[MoonBit 黑客松选题指南](references/project-selection.md)开始。

九月至十二月的报名截止时间、项目数、启动支持和季度评选规则见[月度黑客松参赛说明](references/2026-09-12-hackathon-research.md)。

## 安装

### 在 MoonBit365 中安装（推荐）

1. 打开 MoonBit365，点击「技能」，切换到「发现」。
2. 搜索 `osc2026-guide`，点击「安装」。看到「已安装」后，就可以在对话里使用这份指南了。

例如，在对话里输入：「使用 osc2026-guide 帮我看看这个黑客松选题是否值得做。」

你也可以在网页上浏览 [Mooncakes 技能市场](https://skills.mooncakes.io/)。

### 在其他 Agent 工具中安装

使用 `skills` CLI 安装：

```bash
npx skills@latest add Milky2018/osc2026-guide -g --skill osc2026-guide --agent universal
```

也可以手动克隆到本地 Agent skill 目录：

```bash
mkdir -p ~/.agent/skills
git clone https://github.com/Milky2018/osc2026-guide.git ~/.agent/skills/osc2026-guide
```

如果 skill 列表没有自动刷新，请重启对应工具。

## 使用

在需要了解比赛信息或检查项目时调用：

```text
使用 $osc2026-guide 介绍一下 MoonBit国产开源生态大赛和八月黑客松，我可以咨询哪些问题？
```

需要自查当前项目时可以说：

```text
使用 $osc2026-guide 检查当前仓库是否适合提交到 MoonBit国产开源生态大赛。
```

检查八月黑客松项目时可以说：

```text
使用 $osc2026-guide 检查当前仓库是否适合提交到八月黑客松。
```

调研 MoonBit 生态包或评估一个项目方向时可以说：

```text
使用 $osc2026-guide 调研 MoonBit 生态中的 agent 包，分析已有包的实现情况，并评估这个方向的独立实现空间。
```
