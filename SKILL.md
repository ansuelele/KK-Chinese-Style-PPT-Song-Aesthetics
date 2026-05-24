---
name: kk-chinese-style-ppt-song-aesthetics
description: Generate KK Chinese-style Song Dynasty aesthetics presentation decks using full-slide 16:9 visual pages, preferably created with ChatGPT Images 2.0, then packaged as PPTX, PDF, and web PPT. Use when the user asks for a Song aesthetics PPT, Chinese style PPT, full-page image deck, PPTX/PDF/web three-piece delivery, or a multi-agent prompt/skill for Chinese aesthetic presentations.
---

# KK中国风PPT生成系统：宋代美学版

Use this skill to create Song Dynasty aesthetics presentations. The default mode is **full-slide image generation**: each slide is a complete 16:9 visual page generated with ChatGPT Images 2.0, then packaged into PPTX, PDF, and web PPT.

Do not default to generating background images and overlaying ordinary text boxes. That breaks the intended visual quality. Only use editable text mode when the user explicitly requests editable text.

## Core Workflow

1. Read the user's topic, audience, page count, language, use case, and delivery needs.
2. If details are missing, use defaults: Chinese, 16:9, 12 to 15 pages, Song aesthetics, presentation use.
3. Build the story arc and page outline first.
4. For every page, write:
   - page title
   - short copy that should appear on the page
   - visual composition
   - full-slide image prompt
5. Use ChatGPT Images 2.0 first to generate each complete 16:9 slide image.
6. Package the generated page images into:
   - `deck.pptx`
   - `deck.pdf`
   - `web/index.html`
   - `notes.md`
7. If ChatGPT Images 2.0 is unavailable, output complete per-slide image prompts and continue with the richest reproducible delivery.

## Delivery Rule

The primary PPTX is image-based: one complete page image per slide.

Use editable text only as an optional alternate output named clearly, such as `editable-draft.pptx`, when requested.

## References

Load only the files needed for the task:

- `references/style-system.md`: Song aesthetics visual system, palette, mood, forbidden styles.
- `references/layouts.md`: Full-slide layout patterns and page composition rules.
- `references/image-prompts.md`: Full-slide ChatGPT Images 2.0 prompt rules.
- `references/delivery-rules.md`: Image-based PPTX, PDF, web PPT packaging and downgrade logic.
- `references/compatibility.md`: Multi-agent compatibility behavior.

## Defaults

- Product name: KK中国风PPT生成系统：宋代美学版
- Series name: KK中国风PPT生成系统
- Output ratio: 16:9
- Language: Chinese unless requested otherwise
- Page count: 12 to 15 unless requested otherwise
- Image model: ChatGPT Images 2.0 first
- Main output: full-slide image PPTX + PDF + web PPT
- Tone: restrained, elegant, scholarly, tactile, museum-like

## Quality Bar

The deck must feel like full-page Song aesthetics visual design, not generic ancient China style and not a PPT with text pasted over pictures.

Avoid cheap guochao, excessive red and gold, dragon/cloud ornament overload, fake calligraphy, full-screen ink backgrounds with white text, and ordinary blue/black text boxes.

