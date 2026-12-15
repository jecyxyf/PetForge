# PetForge

PetForge 能从文字、图片或视频中提取画风，整理成可反复使用的档案。你可以让它写一份详细的绘画提示词，也可以画单张插画、创作系列图或修改已有作品。

## 快速上手

安装后，试着说一句话。

> 用水彩画一座海边灯塔，表现傍晚刚亮灯的瞬间。

你已经选定水彩。PetForge 会自己安排构图、视角、光线和细节，把完整提示词存到项目里，发给你看。你可以说「让光束朝左穿过海雾」，看过新版后再说「按这版画」。

**画图前有两次确认。**

| 你来决定 | PetForge 会做什么 |
| --- | --- |
| 用哪种画风 | 直接指定画法或已有档案就算选定。提供画风参考时，先给你看提炼出的画法。没指定时，列出现有画风供你选。 |
| 按哪版提示词画 | 给你已保存的全文和文件链接。等你明确同意才动笔，试画也一样。系列图可以一次确认整组，也可以只选几个编号。 |

同一组图共用一种画风时，只需选一次。换画风时重新选。想先看有哪些画风，可以说「用 PetForge 列出已有画风」。仓库附带 [slamdunk](skills/petforge/styles/slamdunk.md)，以本机实际安装的[画风库](skills/petforge/styles/)为准。

## 更多用法

| 想做什么 | 可以这样说 |
| --- | --- |
| 只写提示词 | 用彩铅画一条雨后的小巷，只给我完整提示词。 |
| 比较参考图 | 找出这三张图片共同的画法，只做分析。 |
| 从视频提取画风 | 用这两段视频的近景看线条，远景看配色，提炼共同画风，保存为“夏日”。 |
| 用文字建档 | 保存“春日水彩”。浅棕细线勾边，薄薄铺色，亮处留出纸白。 |
| 补充画法 | 给“春日水彩”补充短毛猫的画法，背毛顺着脊背分成小束。 |
| 画系列图 | 用“春日水彩”画同一只狐狸出门、避雨和回家的三幅插画。 |
| 局部修图 | 沿用原画风，只修正狐狸爪子和伞柄相接的地方，其他部分保留。 |

[画风分析十二问](skills/petforge/style-analysis.md)帮你找出换个题材仍能沿用的画法。[画面设计十二问](skills/petforge/prompt-design.md)用来把一句话变成具体的画面。问题都由 AI 自己回答，你只需说清想法和特别在意的细节。

## 出图后

PetForge 会逐张查看原图，核对你的要求，也检查容易漏掉的地方。比如两人合搬一个箱子，除了看箱子是否离地，还要看两人是否都托住了它。正常被箱角挡住的手指可以保留。

只处理出错的图。如果只画错一处，工具支持时会优先修那一处，再对照原图检查其他地方有没有被改动。适合用原文重画时会自动重试。需要改写提示词时，会先让你确认新版本。

每幅图连同重画和修图最多尝试 3 次。仍有问题时会标明“未通过验收”，指出最接近要求的候选图还有哪些偏差。工具报错或无法看图时会停下说明原因。

## 文件在哪里

画风档案保存在技能的 `styles/` 下。作品默认放在当前项目的 `petforge/actors/`，也可以指定项目。下例是成功出图后的目录。

```text
petforge/actors/
└── 2026_12_15_23_29_19_419_海边灯塔/
    ├── 2026_12_15_23_29_19_419_海边灯塔.md
    └── 2026_12_15_23_29_19_419_海边灯塔.png
```

每幅作品单独存放。只要提示词时只有 `.md`，出图后同目录多一张选定的 `.png`。交付后再改图或重画会另建目录，保留原作。

## 安装

在支持从 GitHub 安装技能的工具里，粘贴仓库地址。

```text
https://github.com/jecyxyf/PetForge
```

也可以把下面这句话发给能安装技能的 AI 助手。

```text
请从 https://github.com/jecyxyf/PetForge 安装 petforge 技能，自动识别当前工具，安装后列出可用画风。
```

安装需要能访问仓库、支持自定义技能并有目录写入权限。分析图片或视频需要能查看相应素材。没有生图工具也能用文字建档、编写提示词。

### 自动安装与验证

收到安装请求后，助手按以下步骤操作。仅浏览仓库时无需安装。

1. 识别当前工具实际读取的技能目录，包括共享目录。默认安装到用户目录，仅供当前项目使用时选项目目录。已安装且完整就直接验证，遇到同名冲突或本地修改时保留原文件，尤其是自定义画风。
2. 优先用工具自带的安装器，只安装 [main 分支的 skills/petforge/](https://github.com/jecyxyf/PetForge/tree/main/skills/petforge) 整个目录。没有安装器时可选下列方法。
3. 检查 [SKILL.md](skills/petforge/SKILL.md) 声明了 `name: petforge`，两份「十二问」和 `styles/` 都能读取。刷新技能列表，调用 PetForge 列出画风，与实际档案核对。空库应显示“暂无画风”。报告路径和结果，目录不可读、缺少权限或须重启才能验证时说明情况。

### 用 Skills CLI 安装

有 Git、Node.js 22.20 或更高版本和 `npx` 时，可用 [Skills CLI](https://github.com/vercel-labs/skills/blob/main/docs/commands.md#skills-add)。以下以 Codex 为例，仅安装到当前项目时在项目根目录运行并去掉 `-g`。

```sh
npx --yes skills add https://github.com/jecyxyf/PetForge --skill petforge -g --copy -y -a codex
```

其他工具请将末尾的 `codex` 换成对应标识。Claude Code 用 `claude-code`，Gemini CLI 用 `gemini-cli`，OpenCode 用 `opencode`，Cursor 用 `cursor`。更多工具见[支持列表](https://github.com/vercel-labs/skills/blob/main/docs/agents.md)。

### 手动安装

通过 Git 或[下载 ZIP](https://github.com/jecyxyf/PetForge/archive/refs/heads/main.zip) 获取源码，将 `skills/petforge/` 完整复制到当前工具识别的技能目录。确认入口为 `<技能目录>/petforge/SKILL.md`。

支持[共享技能目录](https://agentskills.io/client-implementation/adding-skills-support)的工具可用 `~/.agents/skills/`。[Claude Code](https://code.claude.com/docs/en/skills) 的个人技能目录为 `~/.claude/skills/`。其他工具按实际配置选择。

## 许可证

[MIT](LICENSE)
