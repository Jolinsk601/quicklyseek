# quicklyseek · 行业研究与面试提纲

一个遵循 [Agent Skills](https://agentskills.io/specification) 开放标准的 skill，可在 Codex、Claude Code、Cursor、MiniMax Code 等支持该标准的 AI 工具中使用。

它把「快速了解一个陌生行业，并准备相关面试」拆成三步：

1. **事实版图**：行业价值链、主要玩家、目标公司的业务与营收构成、近年战略侧重点
2. **核对清单**：把关键数字对上年报、中报等官方披露，逐项标注「已核对 / 未核对 / 来源矛盾」
3. **面试提纲**：结合职位描述，整理高频问题、追问要点和「为什么是我们」素材

## 示例输出

[字节跳动 · AIGC 智能产品经理（商业化）](./examples/bytedance-aigc-pm/)：一份完整的三步输出。

- 竞品的数字核对到了官方财报，字节的非官方数字逐项标注为「来源矛盾」或「未核对」。
- 最后给出面试时不要说死的「避坑清单」。

## 为什么这样设计

- **AI 容易编造数字**：大模型生成的营收、占比经常看起来很精确，实际没有出处。所以把「核对」单独作为一步，要求每个数字带来源和统计时期，没有来源就写「未披露」。
- **先有事实，再写话术**：如果在事实没核实时就写面试回答，错误会被直接带进面试。所以提纲必须在核对之后才生成，并且和事实版图分开输出。
- **按输入决定输出**：只想了解行业的用户不需要面试提纲；没提供个人经历时，不替用户编经历。
- **不确定就标出来**：查不到的、来源矛盾的，单独列成「避坑清单」，提醒面试时不要说死。

## 安装

把本仓库放到个人技能目录，保证最终路径是 `~/.agents/skills/quicklyseek/SKILL.md`：

```bash
mkdir -p ~/.agents/skills
git clone https://github.com/Jolinsk601/quicklyseek.git ~/.agents/skills/quicklyseek
```

[Codex](https://learn.chatgpt.com/docs/build-skills)、[Cursor](https://cursor.com/docs/context/skills) 和 [MiniMax Code](https://github.com/MiniMax-AI/mcode-stack) 都会从 `~/.agents/skills/` 读取。Codex 里也可以让 `$skill-installer` 从本仓库安装。

### Claude Code

Claude Code 默认读取 `~/.claude/skills/`，可以加一个符号链接：

```bash
mkdir -p ~/.claude/skills
ln -s ~/.agents/skills/quicklyseek ~/.claude/skills/quicklyseek
```

### 只给某个项目用

把整个文件夹拷到项目里的 `.agents/skills/quicklyseek/`（Claude Code 用 `.claude/skills/quicklyseek/`）。

## 使用方法

安装后新开一个会话，用 `/skills` 确认已加载。可以直接用自然语言触发，也可以显式调用（Codex：`$quicklyseek`；Claude Code、MiniMax Code：`/quicklyseek`）。

示例：

```text
我下周要面试某某公司的 AI 产品经理，这是职位描述：……
我之前做过 ××，帮我把这个行业和公司研究清楚，再准备面试提纲。
```

```text
我对储能行业完全不了解，帮我快速梳理一下行业全貌和主要玩家。
```

建议使用带联网检索的模型；没有联网时，输出会标注「未联网核实」。

## License

[MIT](./LICENSE)
