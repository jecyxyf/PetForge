# PetForge

PetForge 能从图片里提取画风，也能按文字描述创建画风。保存一次，就能反复使用。你可以用它写提示词、画单张图或一组图，也能根据原图或提示词改图。

## 安装

在支持**从 GitHub 安装技能**的工具里，把下面的地址粘贴到安装入口即可。

```text
https://github.com/jecyxyf/PetForge
```

如果只有普通聊天框，单发链接可能只会打开仓库。可以直接发这句话。

```text
请从 https://github.com/jecyxyf/PetForge 安装 petforge 技能，自动识别当前工具，安装后列出可用画风。
```

安装需要能访问仓库、支持自定义技能，并有权限写入技能目录。用图片采集画风时，工具要能看图。没有生图工具也能用文字创建画风、编写和保存提示词。

安装后说「用 PetForge 列出已有画风」。能读取技能和模板，列出的画风与 `styles/` 里的 `.md` 文件一致，就可以开始用。画风库可以为空。

## 试一试

| 想做什么 | 直接对 AI 说 |
| --- | --- |
| 用文字创建画风 | 创建“春日水彩”。用浅棕细线勾边，水彩薄薄铺色，亮处留出纸白。 |
| 用图片创建画风 | 看这两张参考图，找出共同的画法，叫“林间绘本”。 |
| 只写提示词 | 用春日水彩写一份向日葵的提示词，保存就好，不用画图。 |
| 多个角色画在一起 | 用春日水彩画一张狐狸和兔子一起喝茶的插画。 |
| 同一角色换动作 | 沿用这只灰猫，画站立和趴下两张图，项圈和窗台保持不变。 |
| 不同主体用同一画风 | 用春日水彩，给狐狸、蘑菇和小机器人各画一张，先看提示词概要。 |
| 改图 | 把原图里卡片上的“早安”改成“晚安”，其他地方不变。 |

创建画风时，先看草稿。确认名称和内容后，画风会保存到技能目录的 [styles/](skills/petforge/styles/) 下。遇到同名画风时，可以换名或确认替换。

## 画图和保存

- **只看预览**时不写文件。**只要提示词**时保存提示词，不画图。
- **要画图**时先看整组的画风、张数、每张图的内容和参考图用途。确认后才保存提示词并开始画。单张也一样。
- 同一角色可以用第一张合格的图作参考。换成不同主体时，只沿用画风和指定的共同点。工具不能用参考图时，改用文字描述。

每张图在指定项目下单独建一个文件夹。没指定项目就用当前项目。改图和重画也会建新文件夹，原图和原提示词都会保留。

```text
petforge/actors/<画面名>_<毫秒时间戳>/
├── prompt—<毫秒时间戳>.md
└── image.png
```

文件夹和提示词文件用同一个 13 位毫秒时间戳。提示词有五章，分别是画风、细节、用户追加、正向提示词和逆向提示词。生图后，文件开头会记录结果、模型、尺寸和能查到的设置。查不到的写“未知”。

生图失败或图片不合要求时，保留提示词并说明原因。其余能画的图继续画。重画前会先问你。

## 给 AI 助手的自动安装说明

当用户通过安装入口提交仓库地址，或在对话中要求安装时，请自动识别当前工具，完成安装和验证。仅浏览或评审仓库时无需安装。

**技能名** `petforge` · **来源** [main 分支的 skills/petforge/](https://github.com/jecyxyf/PetForge/tree/main/skills/petforge) · **入口** [SKILL.md](skills/petforge/SKILL.md)

1. **确定位置。** 默认安装到当前工具的用户技能目录。用户指定仅供当前项目使用时，改用项目技能目录。检查工具实际读取的目录，包括共享目录。已安装且文件完整时直接验证，遇到同名冲突或本地改动时保留原文件，尤其是 `styles/` 下的自定义画风。
2. **安装整个技能目录。** 优先用工具自带的安装器，指定本仓库和子目录 `skills/petforge`。没有原生安装器时，选用下方一种方法。只安装这一份技能，无需复制仓库根目录的其他文件。
3. **验证结果。** 检查安装目录内的 `SKILL.md` 是否声明了 `name: petforge`，并确认模板文件 [templates/style.md](skills/petforge/templates/style.md) 和画风目录 [styles/](skills/petforge/styles/) 都能读取。刷新技能列表，调用 PetForge 列出画风，逐一对照目录中实际的 `.md` 文件。没有画风文件时应返回“暂无画风”。目录缺失或不可读时说明问题。报告安装路径和检查结果。若需要重启或新会话才能识别，请说明尚待验证。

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
