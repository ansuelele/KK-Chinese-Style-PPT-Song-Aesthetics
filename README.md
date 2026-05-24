[README.md](https://github.com/user-attachments/files/28193399/README.md)
# KK中国风PPT生成系统：宋代美学版

> 一个面向多智能体的中国风 PPT 生成系统包，用于生成宋代美学风格的 PPTX、PDF、网页 PPT 三件套。

![KK中国风PPT生成系统：宋代美学版](assets/hero.png)

## 这是什么

**KK中国风PPT生成系统：宋代美学版** 不是单一提示词，也不是一个在线生成网页，而是一套可以交给 AI 智能体读取和执行的 **PPT 生成系统包**。

它包含：

- `SKILL.md`：给 Codex、Claude Code、OpenClaw 等智能体使用的执行入口
- `universal-prompt.md`：给普通 AI 工具复制使用的通用提示词
- `references/`：宋代美学风格系统、版式规则、图像提示词、交付协议
- `examples/`：示例视觉图，用来校准风格方向
- `assets/`：GitHub 展示和品牌视觉素材

系统默认目标是一次性交付：

- `deck.pptx`：可编辑演示文稿
- `deck.pdf`：稳定锁版文件
- `web/index.html`：网页 PPT
- `notes.md`：逐页说明、图像提示词、字体与跑版提示

如果当前智能体无法生成全部文件，它也不应该停止，而是自动降级，至少输出完整逐页制作包、版式说明和图像提示词。

## 推荐用法

### 方式一：把本仓库交给支持读取 GitHub 的智能体

这是最推荐的方式。适合 Codex、Claude Code、OpenClaw，以及其他可以读取 GitHub 仓库、运行代码或生成文件的 AI 智能体。

把下面这段话发给你的智能体：

```text
请读取这个 GitHub 仓库：
https://github.com/ansuelele/KK-Chinese-Style-PPT-Song-Aesthetics

请使用仓库中的 SKILL.md、universal-prompt.md 和 references/ 规则，为我生成一套「宋代茶文化」主题 PPT。

要求：
- 风格：KK中国风PPT生成系统：宋代美学版
- 页数：12 页
- 语言：中文
- 受众：高中生
- 用途：课堂展示
- 交付：PPTX、PDF、网页 PPT 三件套
- 图片：优先使用 ChatGPT Images 2.0；如果不支持，就使用当前智能体可用的最佳图像模型；如果不能生成图片，就输出完整图像提示词

请先判断当前环境能力，再选择最完整的交付路径。如果无法生成某种文件，请自动降级，但不要中断任务。
```

### 方式二：在 Codex / Claude Code 中作为 Skill 使用

适合希望直接生成文件的用户。

让智能体读取本仓库根目录的 `SKILL.md`，并按 `references/` 中的规则执行。推荐生成目录：

```text
output/
  deck.pptx
  deck.pdf
  web/
    index.html
    assets/
      images/
  notes.md
```

### 方式三：普通 AI 工具复制通用提示词

适合 ChatGPT、Claude、Kimi、豆包、通义千问、腾讯元宝、Minimax 等普通对话式 AI 工具。

如果你的 AI 工具不能读取 GitHub 仓库，就打开 [`universal-prompt.md`](universal-prompt.md)，复制完整内容，再补充你的主题、受众、页数和用途。

这种方式是降级入口。它可以生成内容方案、版式说明和图像提示词；是否能直接生成 PPTX、PDF、网页 PPT，取决于你使用的 AI 工具能力。

## 它不是只靠一段提示词

本项目的重点不是“复制一段 prompt”。真正的核心是：

- 一套宋代美学视觉系统
- 一套页面版式规则
- 一套图片生成规范
- 一套 PPTX / PDF / 网页 PPT 三件套交付协议
- 一套多智能体能力降级机制
- 一组可用于校准风格的示例图

提示词只是入口，仓库里的规则和示例才是系统主体。

## 效果预览

以下示例来自“建盏与宋代茶文化”视觉方向，展示系统希望达到的气质：克制、暗光、器物、质感、留白、题跋感。

| 封面 | 建盏 |
|---|---|
| ![封面](examples/jianshan-tenmoku/09.png) | ![建盏](examples/jianshan-tenmoku/01.png) |

| 地理 | 铁胎 |
|---|---|
| ![建窑地理](examples/jianshan-tenmoku/02.png) | ![铁胎](examples/jianshan-tenmoku/03.png) |

| 兔毫 | 油滴 |
|---|---|
| ![兔毫](examples/jianshan-tenmoku/04.png) | ![油滴](examples/jianshan-tenmoku/05.png) |

| 曜变 | 斗茶 |
|---|---|
| ![曜变](examples/jianshan-tenmoku/06.png) | ![斗茶](examples/jianshan-tenmoku/07.png) |

## 工作流程

```mermaid
flowchart LR
  A["输入主题与需求"] --> B["读取仓库规则"]
  B --> C["判断智能体能力"]
  C --> D["生成叙事结构"]
  D --> E["建立宋代美学视觉系统"]
  E --> F["生成页面文案与版式"]
  F --> G["生成图片或图像提示词"]
  G --> H["交付 PPTX + PDF + 网页 PPT"]
  H --> I["自检与降级说明"]
```

## 目录说明

```text
.
├─ README.md
├─ universal-prompt.md
├─ SKILL.md
├─ references/
│  ├─ compatibility.md
│  ├─ delivery-rules.md
│  ├─ image-prompts.md
│  ├─ layouts.md
│  └─ style-system.md
├─ assets/
│  └─ hero.png
└─ examples/
   └─ jianshan-tenmoku/
      ├─ 01.png
      ├─ 02.png
      └─ ...
```

## 适配对象

适合使用：

- 支持读取 GitHub 仓库的智能体
- 支持文件生成、代码执行或本地工作区的智能体
- 支持生成 PPTX、PDF、HTML 的智能体
- 支持图像生成的智能体
- 只能输出文字的普通 Chatbot

不同能力下的交付方式：

| 当前能力 | 交付结果 |
|---|---|
| 能读取仓库、生成文件、生成图片、生成网页 | PPTX + PDF + 网页 PPT + notes.md |
| 能读取仓库、生成文件，不能生成图片 | PPTX + PDF + 网页 PPT + 图片提示词 |
| 能写代码，不能直接生成 PPT | 生成脚本 + HTML 预览 + 制作说明 |
| 只能文字输出 | 逐页内容 + 版式说明 + 图像提示词 + 交付清单 |

## 宋代美学方向

本系统强调：

- 留白、低声量、高质感
- 器物、纸张、墨色、青瓷、暗金、窑火
- 册页、长卷、题跋、展陈、文人案头
- 中文标题短、慢、稳
- 图片不自带文字，不自带页码，不抢正文结构

避免：

- 廉价国潮风
- 大红大金堆叠
- 龙纹、祥云、宫廷纹样滥用
- 满屏水墨背景加白字
- 假书法字体堆砌
- 过度装饰边框

## 系列计划

这是 **KK中国风PPT生成系统** 的第一套风格包。后续可以扩展为：

- KK中国风PPT生成系统：宋代美学版
- KK中国风PPT生成系统：敦煌美学版
- KK中国风PPT生成系统：唐风华彩版
- KK中国风PPT生成系统：水墨山水版
- KK中国风PPT生成系统：明式雅集版
- KK中国风PPT生成系统：博物馆展陈版
- KK中国风PPT生成系统：新中式商业版

每个风格包可以复用同一套核心交付协议：能力自检、三件套交付、图像降级、版式自检、系列化 README。

## 使用提醒

- 本仓库本身不是在线生成器，需要交给 AI 智能体读取或复制提示词使用。
- PPTX 用于编辑，可能受字体和软件影响发生细微跑版。
- PDF 用于锁版展示，是最终视觉校准版本。
- 网页 PPT 用于高表现力预览和在线演示。
- 生成图像时优先使用 ChatGPT Images 2.0；不支持时使用当前智能体可用的最佳图像模型。
- 若使用历史文物、博物馆图像或外部素材，请自行确认版权与引用规范。

