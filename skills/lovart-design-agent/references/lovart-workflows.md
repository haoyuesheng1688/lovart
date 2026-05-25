# Lovart Workflows Reference

## Prompt Templates

### General asset generation

```text
请在 Lovart 中创建一个[资产类型]，用途是[用途/平台]。主题是[主体]，风格为[风格]，尺寸/比例为[尺寸或比例]。请保持[品牌/颜色/字体/人物/产品]一致，并把结果放在画布上，方便后续继续编辑和导出。
```

### Real layer generation

```text
请基于当前选中的图像实际生成/分离可编辑图层，不只是说明方案；把[图层清单]作为独立对象放在画布中，并用中文命名，方便单独选择、移动、编辑和导出。
```

### Refine selected asset

```text
请只修改当前选中的对象：[具体修改]。保持其他元素、构图、光影和分辨率一致。
```

### Export request

```text
请把当前画布中的最终资产整理为可导出的版本。单图导出 PNG/JPEG；多个分层对象请整理为 PSD 导出；视频导出 MP4；幻灯片导出 PPTX/PDF。
```

## References, Brand Kits, and Mentions

- Upload local images, videos, and PDFs into the input box when they are conversation references.
- Use Add to Canvas when the uploaded asset itself must be moved, edited, masked, or exported.
- Use `@` Mention to attach a specific canvas object, uploaded asset, Brand Kit, or model to the current prompt. Mention is higher priority than model preference.
- Use Brand Kit for logos, colors, fonts, photography rules, and design guidance. Keep separate Brand Kits for separate clients or brands.
- Combine Brand Kit and Assets Library mentions when both identity consistency and subject/character/product consistency matter.

## Mode and Model Choice

- Use Auto mode for broad or multi-step design agent work.
- Use direct Image Generator (`A`) for controlled image generation.
- Use direct Video Generator (`S`) for controlled video generation.
- Use Thinking Mode for brand systems, complex campaigns, layer workflows, and workflows that may become Custom Skills.
- Use Fast Mode for quick ideation, side-by-side variations, and visual exploration.
- Model preferences are soft. Use `@` Mention to lock a model more strictly.

## Canvas Operations

- Select: `V`
- Hand/pan: `H` or hold Spacebar
- Mark/Touch Edit: `M` or Ctrl+Click on Windows
- Multi-select: Shift-click or drag-select
- Quick Edit: select asset, then press `Tab`
- Layer panel: browse objects/history and toggle visibility.
- Generated Files panel: find all Agent outputs and download files.
- Mini Map: navigate large canvases.

## Export Rules

- Image: PNG or JPEG
- Video: MP4
- Slides: PDF, PPTX, or PPTX with editable text
- Layout: HTML
- Vectorized object: SVG
- Multiple selected objects: PSD

Before exporting layered work, select all intended layer objects and verify the right-side Generated Files list includes the expected named outputs.

## Verification Checklist

- The requested output is visible on the canvas.
- The right-side chat or Generated Files list shows successful completion, not an active generation timer.
- For layer tasks, each requested layer name appears as a generated file, canvas object, or visible independent layer/reference asset.
- For edits, the selected object changed while unrelated objects stayed stable.
- For exports, the chosen file format matches the selected asset type.
