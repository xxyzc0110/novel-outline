# novel-outline

一个给 AI Agent 用的**小说大纲 Skill**：把一句设定扩成可执行的卷纲、章纲、人物弧光和伏笔台账，也能给已有大纲做体检。

不是"帮你写大纲的提示词"，而是一套带判定标准的工作方法：每章必须填满"欲望 / 阻碍 / 转折 / 代价 / 状态变化"，缺一项就算空壳。

## 它解决什么问题

- 大纲写成事件流水账，一写正文就卡
- 中段塌方、越写越水，不知道怎么救
- 反派像纸片，主角胜利没有代价
- 伏笔埋了收不回，结尾像赶工
- 人物弧光只写在人物小传里，没进情节

## 安装

把整个目录放进你的 Agent 的 skills 目录（目录名保持 `novel-outline`）：

| 环境 | 路径 |
| --- | --- |
| Claude Code | `~/.claude/skills/novel-outline/` |
| 项目级 | `<项目>/.claude/skills/novel-outline/` |
| 豆包 / 其他支持 SKILL.md 的 Agent | 各自的 user skills 目录 |

```bash
git clone https://github.com/xxyzc0110/novel-outline.git ~/.claude/skills/novel-outline
```

## 触发方式

说出这类需求即可自动命中：写大纲、列章纲、拆卷、故事结构、主线支线、人物弧光、伏笔表、大纲体检、故事框架。

也可以直接点名：

```
用 novel-outline 帮我把这个设定写成 30 万字的大纲
用 novel-outline 体检一下我这份大纲，哪里会写不下去
```

## 两种模式

- **引导模式（默认）**：先问 6 个决定性变量（题材、欲望与倒计时、对手、结局、体量、硬设定），再动笔。
- **快速模式**：你说"直接出""别问了"，它先声明 3 条假设，然后直接给完整大纲。

## 目录

```
novel-outline/
├── SKILL.md                             # 触发条件、工作流、反模式、交付格式
├── references/
│   ├── structure-models.md              # 三幕/七点/十五节拍/英雄旅程/起承转合与选型表
│   ├── character-and-conflict.md        # 欲望-需求-恐惧-谎言、对手四层、配角功能位、信息差
│   ├── pacing-and-foreshadowing.md      # 张力曲线、章末钩子八型、伏笔台账、中段塌方修法
│   ├── diagnostics.md                   # 36 分体检表、12 项硬检查、病灶修法对照
│   └── examples.md                      # 悬疑/言情/奇幻三段"烂大纲→修好"
└── assets/
    ├── outline-template.md              # 大纲文档骨架
    └── chapter-grid.csv                 # 章纲字段表（Excel 可直接打开）
```

## 设计取向

- 只给通用方法论，不绑定网文或短剧的套路库，任何题材都能用。
- 强调**代价**与**状态变化**：删掉任何一章后故事仍通顺，说明那章是注水。
- 反 AI 腔：抽象名词、无代价胜利、对手降智、均匀节奏，出现在大纲里就算不合格。

## License

MIT
