# quicklyseek

一个可在 Codex、MiniMax Code、Claude Code、Cursor 等支持 [Agent Skills](https://agentskills.io/specification) 的工具里使用的 skill：先输出行业与公司事实版图，再把关键数字对上公告或财报，最后才对着职位描述写面试提纲。

技能标识名是 `quicklyseek`（与本仓库目录名一致，各工具要求用小写英文和连字符）。中文名是「行业研究与面试提纲」。

仓库地址：https://github.com/Jolinsk601/quicklyseek

## 本机安装

把本仓库放到个人技能目录，保证最终路径是：

`~/.agents/skills/quicklyseek/SKILL.md`

```bash
mkdir -p ~/.agents/skills
git clone https://github.com/Jolinsk601/quicklyseek.git ~/.agents/skills/quicklyseek
```

装好后新开一轮会话，用 `/skills` 查看是否出现。Codex 里也可以用 `$quicklyseek` 显式调用；MiniMax Code 里用 `/quicklyseek`。

这一份拷贝，[Codex](https://learn.chatgpt.com/docs/build-skills)、[MiniMax Code](https://github.com/MiniMax-AI/mcode-stack) 和 Cursor 都会从 `~/.agents/skills/` 读到。

在 Codex 里也可以让 `$skill-installer` 从本仓库安装。

### Claude Code

Claude Code 默认读的是 `~/.claude/skills/`，建议再做一个符号链接：

```bash
mkdir -p ~/.claude/skills
ln -s ~/.agents/skills/quicklyseek ~/.claude/skills/quicklyseek
```

### 只给某个项目用

把同一个文件夹拷到项目里的 `.agents/skills/quicklyseek/` 即可。Claude Code 项目目录则是 `.claude/skills/`。

## 用完之后

直接说要了解哪个行业、哪家公司、哪个岗位；有职位描述就一起贴上。
