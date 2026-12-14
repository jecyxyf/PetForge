# PetForge

用文字或参考图创建画风，让不同角色看起来出自同一套插画。PetForge 可以写提示词、画多角色同框图，也可以批量生成同画风的系列图。

## 安装

在支持**从 GitHub 安装技能**的工具里，把下面的地址粘贴到安装入口即可。

```text
https://github.com/jecyxyf/PetForge
```

如果只有普通聊天框，单发链接可能只会打开仓库。可以直接发这句话。

```text
请从 https://github.com/jecyxyf/PetForge 安装 petforge 技能，自动识别当前工具，安装后列出可用画风。
```

工具需要能访问仓库、支持自定义技能，并有权限写入技能目录。只有生成图片时才需要生图能力。

## 试一试

| 想做什么 | 直接对 AI 说 |
| --- | --- |
| 检查安装 | 用 PetForge 列出已安装的画风。 |
| 创建画风 | 把这两张参考图的共同画法整理成一套风格，叫“春日水彩”。 |
| 多角色同框 | 用哆啦A梦画风，画一张狐狸和兔子一起喝茶的插画。 |
| 批量绘制 | 用同一套画风，给狐狸、蘑菇和小机器人各画一张，先看提示词概要。 |

确认提示词后才会生图。每张图的提示词和成图分别保存为 `prompt.md` 和 `image.png`，位于当前项目的 `petforge/actors/<画面名>_<时间戳>/`。

## 给 AI 助手的自动安装说明

当用户通过安装入口提交仓库地址，或在对话中要求安装时，请自动识别当前工具，完成安装和验证。仅浏览或评审仓库时无需安装。

**技能名** `petforge` · **来源** [main 分支的 skills/petforge/](https://github.com/jecyxyf/PetForge/tree/main/skills/petforge) · **入口** [SKILL.md](skills/petforge/SKILL.md)

1. **确定位置。** 默认安装到当前工具的用户技能目录。用户指定仅供当前项目使用时，改用项目技能目录。检查工具实际读取的目录，包括共享目录。已安装且文件完整时直接验证，遇到同名冲突或本地改动时保留原文件，尤其是 `styles/` 下的自定义画风。
2. **安装整个技能目录。** 优先用工具自带的安装器，指定本仓库和子目录 `skills/petforge`。没有原生安装器时，选用下方一种方法。只安装这一份技能，无需复制仓库根目录的其他文件。
3. **验证结果。** 确认安装目录内的 `SKILL.md` 声明了 `name: petforge`，能读取 [templates/style.md](skills/petforge/templates/style.md) 和 [styles/](skills/petforge/styles/) 下的画风文件。刷新技能列表，调用 PetForge 列出画风，应能看到“哆啦A梦”。报告实际路径和验证结果。若需要重启或新会话才能识别，请说明尚待验证。

### 方法一 · 使用 Skills CLI

有 Git、Node.js 22.20 或更高版本和 `npx` 时，可用 [Skills CLI](https://github.com/vercel-labs/skills/blob/main/docs/commands.md#skills-add) 非交互安装。以下以 Codex 为例，**执行前将最后的 `codex` 换成当前工具的标识**。仅安装到当前项目时，在项目根目录运行并去掉 `-g`。

```sh
npx --yes skills add https://github.com/jecyxyf/PetForge --skill petforge -g --copy -y -a codex
```

| 当前工具 | 标识 |
| --- | --- |
| Codex | `codex` |
| Claude Code | `claude-code` |
| Gemini CLI | `gemini-cli` |
| OpenCode | `opencode` |
| Cursor | `cursor` |

其他工具可查阅 [Skills CLI 支持列表](https://github.com/vercel-labs/skills/blob/main/docs/agents.md)。不同工具可能共用同一个目录，避免重复安装。

### 方法二 · 直接复制技能目录

没有 Node.js 或 CLI 未收录当前工具时，可用 Git 或 [下载仓库 ZIP](https://github.com/jecyxyf/PetForge/archive/refs/heads/main.zip) 获取源码。将 `skills/petforge/` 完整复制到当前工具识别的技能目录，最终路径应为 `<技能目录>/petforge/SKILL.md`。保留同级的 `templates/` 和 `styles/`。

支持 [Agent Skills 共享目录](https://agentskills.io/client-implementation/adding-skills-support) 的工具可使用 `~/.agents/skills/`。[Claude Code](https://code.claude.com/docs/en/skills) 的个人技能目录为 `~/.claude/skills/`。其他工具按实际配置选择。无法确认可用目录或没有写入权限时，说明具体原因。

## 许可证

[MIT](LICENSE)
