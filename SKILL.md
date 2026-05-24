---
name: kk-chinese-style-ppt-song-aesthetics
description: Generate Chinese-style presentation decks in KK's Song Dynasty aesthetics system. Use when the user asks to create, plan, or package a Song aesthetics PPT, Chinese style PPT, Song dynasty visual deck, PPTX/PDF/web presentation three-piece delivery, or a multi-agent prompt/skill for Chinese aesthetic presentations.
---

# KK中国风PPT生成系统：宋代美学版

Use this skill to create Song Dynasty aesthetics presentation systems and decks. Prioritize a three-piece delivery: PPTX, PDF, and web PPT.

## Core Workflow

1. Read the user's topic, audience, page count, language, use case, and delivery needs.
2. If details are missing, use defaults: Chinese, 16:9, 12 to 15 pages, Song aesthetics, presentation use.
3. Check available capabilities: PPTX generation, PDF export, HTML/web deck generation, image generation, local file writing, code execution.
4. Produce the richest possible delivery:
   - `deck.pptx`
   - `deck.pdf`
   - `web/index.html`
   - `notes.md`
5. If the environment cannot generate all formats, downgrade without stopping and provide a reproducible making package.
6. Use ChatGPT Images 2.0 first for images when available. If unavailable, use the best available image model. If no image generation is available, output image prompts.

## References

Load only the files needed for the task:

- `references/style-system.md`: Song aesthetics visual system, palette, mood, forbidden styles.
- `references/layouts.md`: Page layout patterns for covers, chapter pages, content pages, comparisons, closings.
- `references/image-prompts.md`: Image generation rules and reusable prompt patterns.
- `references/delivery-rules.md`: PPTX, PDF, web PPT delivery rules and downgrade logic.
- `references/compatibility.md`: Multi-agent compatibility behavior.

## Defaults

- Product name: KK中国风PPT生成系统：宋代美学版
- Series name: KK中国风PPT生成系统
- Output ratio: 16:9
- Language: Chinese unless requested otherwise
- Page count: 12 to 15 unless requested otherwise
- Tone: restrained, elegant, scholarly, tactile, museum-like

## Quality Bar

The deck must feel like Song aesthetics, not generic ancient China style. Avoid cheap guochao, excessive red and gold, dragon/cloud ornament overload, fake calligraphy, and full-screen ink backgrounds with white text.

Every page needs one clear idea, disciplined typography, image-to-layout fit, and enough breathing room.

