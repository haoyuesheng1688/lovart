# Lovart Usage Guide

## Core Mental Model

Lovart is best used as an AI design agent on an infinite ChatCanvas. Give it an outcome-oriented brief, let it generate assets on the canvas, then select specific objects and continue refining through natural language or toolbar tools.

## Standard Workflow

1. Open or attach to the existing Lovart page.
2. Create a New Project or use the current canvas.
3. Submit a clear brief with output type, subject, style, platform/use, aspect ratio, brand constraints, references, and editability needs.
4. Wait until generation is complete.
5. Select the generated object before asking follow-up edits.
6. Use dedicated tools for precise work:
   - Quick Edit/Tab for fast variants.
   - Touch Edit/M/Ctrl+Click for local edits.
   - Edit Elements for semantic splitting.
   - Remove BG for transparent subjects.
   - Eraser for object removal.
   - Expand for outpainting and format adaptation.
   - Move Object for repositioning.
   - Edit Text for text inside images.
7. Verify using the visible canvas plus right-side chat or Generated Files.

## Layering Workflow

For real layering, avoid accepting a written plan as completion. If Lovart explains how to layer but does not create the layers, follow up:

```text
请继续，不只是说明方案。请基于当前选中的图像实际生成/分离可编辑图层，并把每个图层作为独立对象放在画布中，方便后续单独选择、移动、编辑和导出。
```

For portrait tasks, request:

- 背景层
- 人物主体层
- 脸部皮肤层
- 头发层
- 服装层
- 配饰层
- 光影氛围层

Completion standard: each requested layer appears as an independent generated file, canvas object, or visible reference layer with a matching name.

## Brand and Reference Workflow

- Use Brand Kit for reusable logos, colors, fonts, photography rules, and design guidance.
- Keep separate Brand Kits for separate clients/brands.
- Upload one-off reference files into the input box.
- Add files directly to Canvas when they need visual manipulation.
- Use `@` Mention to attach a model, Brand Kit, uploaded asset, or canvas object to a specific request.

## Export Workflow

- Single images: PNG/JPEG.
- Videos: MP4.
- Slides: PDF/PPTX/PPTX editable text.
- Layouts: HTML.
- Vectorized logos/icons: SVG.
- Multiple selected layer objects: PSD.

For PSD export, select all desired layer objects first.
