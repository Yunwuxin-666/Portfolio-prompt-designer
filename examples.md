# Example Use Cases

## Example 1: Natural Language Only

Input:

```text
为一个 AI 设计师 / AIGC 讲师生成作品集网站提示词，风格需要克制、专业、未来感，但不能像 SaaS 落地页。
```

Expected behavior:

- Define identity, audience, and offer
- Choose a specific aesthetic direction
- Output the full 11-part prompt structure
- Save the prompt as Markdown by default

## Example 2: Reference Image Driven

Input:

```text
参考这张网站截图的设计语言，帮我输出一个作品集网站 prompt。不要照抄排版，只转译风格和视觉系统。
```

Expected behavior:

- Analyze composition, color, typography, spacing, and visual rhythm
- Translate design language into site rules
- Avoid direct duplication
- Produce the fixed prompt format

## Example 3: Mixed Input

Input:

```text
我是 AI 设计师，主要做 AIGC 课程、品牌视觉和前端设计。我想做一个兼顾讲师身份和项目展示的 portfolio。参考图偏 editorial 和 futuristic。请输出 Markdown prompt。
```

Expected behavior:

- Combine identity, services, and reference-driven style
- Build a suitable information architecture
- Produce a prompt usable by a frontend coding agent

