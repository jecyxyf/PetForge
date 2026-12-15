# PetForge

PetForge 能从文字、图片或视频里提取画法，整理成可复用的画风档案。你可以只要绘画提示词，也可以让它画一张图或一组风格一致的插画。

**画风由你决定。** 比如说「用水彩画一座海边灯塔」，就已经选定了水彩。只说「画一座海边灯塔」时，PetForge 会等你确认画风再画。构图、视角、光线等细节由 AI 补全。

## 安装

在支持**从 GitHub 安装技能**的工具里，把下面的地址粘贴到安装入口即可。

```text
https://github.com/jecyxyf/PetForge
```

如果只有普通聊天框，单发链接可能只会打开仓库。可以直接发这句话。

```text
请从 https://github.com/jecyxyf/PetForge 安装 petforge 技能，自动识别当前工具，安装后列出可用画风。
```

安装需要能访问仓库、支持自定义技能，并有权限写入技能目录。分析图片或视频需要能查看相应素材。没有生图工具时，仍能用文字创建画风、编写提示词。

安装后说「用 PetForge 列出已有画风」。新安装的[画风库](skills/petforge/styles/)为空时，会显示“暂无画风”。直接指定画法就可以开始，无需先建档。

## 试一试

| 想做什么 | 直接对 AI 说 |
| --- | --- |
| 只写提示词 | 用彩铅画一条雨后的小巷，只给我完整提示词。 |
| 创建画风 | 创建并保存“春日水彩”。用浅棕细线勾边，薄薄铺色，亮处留出纸白。 |
| 复用画风 | 用刚才保存的“春日水彩”画一株向日葵。 |
| 补充已有画风 | 给“春日水彩”补充短毛猫的画法。背部毛发顺着脊背分成小束。 |
| 分析参考图 | 从这两张图里找出共同的画法，只做分析。 |
| 从视频提取画法 | 看这段视频，用 00:00:12 的近景看线条，00:01:25 的远景看配色，整理成画风草稿。 |
| 先看提示词 | 用剪纸风画一只狐狸和一只兔子喝茶，先让我看提示词。 |
| 画系列图 | 用钢笔淡彩给狐狸、蘑菇和小机器人各画一张插画。 |

## 哪些情况需要确认画风

| 你的要求 | PetForge 会怎么做 |
| --- | --- |
| 直接指定画法或已有档案 | 视为已确认，按要求继续 |
| 提供画风参考图或视频 | 提炼画法，给你看摘要，等你确认后再画 |
| 没有指定画风 | 列出已有画风供你选择。只有一种也会问，空库时可以描述画法、提供素材或听取建议 |
| 让 AI 选画风 | 先推荐一种画法，等你确认 |
| 指定的档案找不到 | 告诉你原因，等你提供档案或重新选择 |
| 同一批次沿用同一画风 | 只确认一次。中途换画风时，重新确定要用的画法 |

确认前不会生成图片，包括样图。上次用过的画风不会自动用于新任务。只要求分析或写提示词时，确认画风后也不会生图。

## 两份「十二问」怎么用

[技能入口](skills/petforge/SKILL.md)根据任务选择文档。两份文档里的问题都由 AI 自行回答。

- [画风分析十二问](skills/petforge/style-analysis.md)用于提取画风。换掉主体后仍然成立的画法会写进固定画风段，缺少依据的内容标为“待补充”。要求保存时，每套画风单独放在 `styles/<画风名>.md`。
- [画面设计十二问](skills/petforge/prompt-design.md)用于构思画面。AI 保留你指定的主体、数量、画幅和画面文字，自行补全其余细节，为每幅画写一份可独立使用的提示词。

系列图复用同一段画风。同一角色换动作时，保留它的辨识特征。换成不同主体时，各自设计外观。单张图的临时要求只用于该图。

## 给 AI 助手的自动安装说明

当用户通过安装入口提交仓库地址，或在对话中要求安装时，请自动识别当前工具，完成安装和验证。仅浏览或评审仓库时无需安装。

**技能名** `petforge` · **来源** [main 分支的 skills/petforge/](https://github.com/jecyxyf/PetForge/tree/main/skills/petforge) · **入口** [SKILL.md](skills/petforge/SKILL.md)

1. **确定位置。** 默认安装到当前工具的用户技能目录。用户指定仅供当前项目使用时，改用项目技能目录。检查工具实际读取的目录，包括共享目录。已安装且文件完整时直接验证，遇到同名冲突或本地改动时保留原文件，尤其是 `styles/` 下的自定义画风。
2. **安装整个技能目录。** 优先用工具自带的安装器，指定本仓库和子目录 `skills/petforge`。没有原生安装器时，选用下方一种方法。只安装这一份技能，无需复制仓库根目录的其他文件。
3. **验证结果。** 检查安装目录内的 [SKILL.md](skills/petforge/SKILL.md) 是否声明了 `name: petforge`，并确认 [style-analysis.md](skills/petforge/style-analysis.md)、[prompt-design.md](skills/petforge/prompt-design.md) 和 [styles/](skills/petforge/styles/) 都能读取。刷新技能列表，调用 PetForge 列出画风，逐一对照目录中实际的 `.md` 文件。没有画风文件时应返回“暂无画风”。目录缺失或不可读时说明问题。报告安装路径和检查结果。若需要重启或新会话才能识别，请说明尚待验证。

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

没有 Node.js 或 CLI 未收录当前工具时，可用 Git 或 [下载仓库 ZIP](https://github.com/jecyxyf/PetForge/archive/refs/heads/main.zip) 获取源码。将 `skills/petforge/` 完整复制到当前工具识别的技能目录，最终路径应为 `<技能目录>/petforge/SKILL.md`。保留同级的 `style-analysis.md`、`prompt-design.md` 和 `styles/`。

支持 [Agent Skills 共享目录](https://agentskills.io/client-implementation/adding-skills-support) 的工具可使用 `~/.agents/skills/`。[Claude Code](https://code.claude.com/docs/en/skills) 的个人技能目录为 `~/.claude/skills/`。其他工具按实际配置选择。无法确认可用目录或没有写入权限时，说明具体原因。

## 许可证

[MIT](LICENSE)
