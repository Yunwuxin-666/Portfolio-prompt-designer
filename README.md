# portfolio-prompt-designer

A Codex skill for generating high-precision portfolio website prompts from natural language, personal profiles, project notes, and reference images.

This skill is designed for portfolio sites, personal brand sites, creator homepages, AI designer showcases, educator profiles, and consultant pages. It does not generate implementation code by default. Its main job is to output a structured prompt that can later be handed to a frontend coding agent.

## What This Skill Does

- Accepts natural language, identity notes, project materials, and reference images
- Extracts positioning, audience, and differentiation
- Translates visual references into reusable design-language rules
- Outputs a fixed high-precision prompt structure
- Saves prompts as Markdown by default for editing and reuse

## Output Structure

Every generated prompt uses this exact heading order:

1. `OPENING BUILD BRIEF`
2. `FONTS`
3. `COLOR THEME`
4. `CORE VISUAL EFFECTS`
5. `ASSETS & MEDIA URLS`
6. `SECTION-BY-SECTION BREAKDOWN`
7. `KEY DEPENDENCIES`
8. `OVERALL PAGE STRUCTURE`
9. `ANIMATION PATTERNS`
10. `DESIGN PATTERNS USED THROUGHOUT`
11. `QUALITY CHECKLIST`

See [references/prompt-structure.md](./references/prompt-structure.md) for the detailed writing rules.

## Repository Structure

```text
portfolio-prompt-designer/
├── SKILL.md
├── README.md
├── LICENSE
├── .gitignore
├── agents/
│   └── openai.yaml
└── references/
    └── prompt-structure.md
```

## Install

Copy this folder into your local Codex skills directory:

```text
$CODEX_HOME/skills/portfolio-prompt-designer
```

On Windows, a common path is:

```text
C:\Users\<YourUser>\.codex\skills\portfolio-prompt-designer
```

## How To Use

Example prompt:

```text
Use $portfolio-prompt-designer to create a high-precision portfolio website prompt from my personal direction, projects, or reference images.
```

Example requests:

- "参考这张图，给我输出一个 AI 设计师作品集网站提示词"
- "基于我的个人经历和项目案例，生成一份高精度 portfolio prompt"
- "帮我把这个作品集方向整理成 markdown prompt，方便后续做前端页面"

## Recommended Workflow

1. Feed the skill your natural language direction, personal profile, projects, and reference images.
2. Let the skill generate a structured Markdown prompt.
3. Save the result into:

```text
portfolio-prompts/YYYY-MM-DD-subject-style-purpose.md
```

or into a specific project as:

```text
PROMPT.md
```

4. Pass that prompt to a frontend coding skill or coding agent.

## Validation

If you have a local Codex skill system installed, you can validate the skill with:

```text
python C:\Users\13536425505\.codex\skills\.system\skill-creator\scripts\quick_validate.py C:\Users\13536425505\.codex\skills\portfolio-prompt-designer
```

## Notes

- This skill outputs prompts, not final React, HTML, or CSS code.
- Reference images are used as design-language input, not as layouts to copy.
- The generated prompt is intentionally Markdown-first so it is easy to edit, version, and reuse.

