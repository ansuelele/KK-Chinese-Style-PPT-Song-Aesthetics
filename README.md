# KK中国风PPT生成系统：宋代美学版

> 输入一个主题，即可让多智能体生成宋代美学风格的 PPTX、PDF、网页 PPT 三件套。

![KK中国风PPT生成系统：宋代美学版](assets/hero.png)

## 这是什么

**KK中国风PPT生成系统：宋代美学版** 是一个面向多智能体的中国风 PPT 生成系统包。它不是单一提示词，也不是单一 Agent，而是一套可以被 ChatGPT、Codex、Claude Code、OpenClaw、Kimi、豆包、千问、元宝、Minimax 等智能体调用的生成流程。

默认目标是一次性交付：

- `deck.pptx`：可编辑演示文稿
- `deck.pdf`：稳定锁版文件
- `web/index.html`：网页 PPT
- `notes.md`：逐页说明、图像提示词、字体与跑版提示

当当前智能体无法生成全部文件时，系统会自动降级，至少输出完整逐页制作包、版式说明和图像提示词。

## 快速开始

复制下面这段话给任意智能体：

```text
请使用 KK中国风PPT生成系统：宋代美学版，为我制作一套 PPT。

主题：宋代茶文化
受众：高中生
页数：12 页
语言：中文
用途：课堂展示
交付：优先生成 PPTX、PDF、网页 PPT 三件套
图片：优先使用 ChatGPT Images 2.0；如果不支持，就使用当前智能体可用的最佳图像模型；如果不能生成图片，就输出完整图像提示词

请先判断当前环境能力，再选择最完整的交付路径。如果无法生成文件，不要停止任务，请输出完整逐页制作包。
```

也可以直接使用 [`universal-prompt.md`](universal-prompt.md) 作为完整通用提示词。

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
  A["输入主题与需求"] --> B["判断智能体能力"]
  B --> C["生成叙事结构"]
  C --> D["建立宋代美学视觉系统"]
  D --> E["生成页面文案与版式"]
  E --> F["生成或输出图像提示词"]
  F --> G["交付 PPTX + PDF + 网页 PPT"]
  G --> H["自检与降级说明"]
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

- 支持文件生成、代码执行或本地工作区的智能体
- 支持生成 PPTX、PDF、HTML 的智能体
- 支持图像生成的智能体
- 只能输出文字的普通 Chatbot

不同能力下的交付方式：

| 当前能力 | 交付结果 |
|---|---|
| 能生成文件、图片、网页 | PPTX + PDF + 网页 PPT + notes.md |
| 能生成文件，不能生成图片 | PPTX + PDF + 网页 PPT + 图片提示词 |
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

- PPTX 用于编辑，可能受字体和软件影响发生细微跑版。
- PDF 用于锁版展示，是最终视觉校准版本。
- 网页 PPT 用于高表现力预览和在线演示。
- 生成图像时优先使用 ChatGPT Images 2.0；不支持时使用当前智能体可用的最佳图像模型。
- 若使用历史文物、博物馆图像或外部素材，请自行确认版权与引用规范。

