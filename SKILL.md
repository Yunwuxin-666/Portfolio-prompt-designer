---
name: portfolio-prompt-designer
description: Use when the user wants a high-precision prompt for building a portfolio website, personal brand site, creator homepage, AI designer showcase, educator profile, consultant page, or when turning reference images, personal direction, projects, or style notes into a structured website-generation prompt. Output prompts, not implementation code.
---

# Portfolio Prompt Designer

Create high-precision portfolio website generation prompts from natural language, personal profiles, project notes, style keywords, reference images, or existing prompt examples.

This skill extends the design judgment of `frontend-design`, but the default output is a structured prompt that can be handed to a frontend coding agent or page generator. Do not directly implement the website unless the user explicitly asks for code after the prompt is produced.

## Use This Skill For

- Personal portfolio websites
- AI designer or AIGC creator showcase sites
- Educator, trainer, consultant, or freelancer personal brand sites
- Creator homepages that need a distinct visual identity
- Turning screenshots or reference images into website prompt specifications
- Converting personal direction, services, and projects into a detailed page-generation prompt

## Do Not Use This Skill For

- Enterprise websites
- E-commerce stores
- News or content portals
- Admin dashboards
- Generic SaaS landing pages
- Simple bio pages that do not need portfolio-level structure
- Direct code implementation requests, unless the user first asks for the prompt and then asks to build it

## Inputs To Accept

The user may provide one or more of:

- Natural-language goals
- Personal identity, positioning, or audience
- Project lists, case studies, service details, or social proof
- Reference images, website screenshots, moodboards, or visual inspiration
- Style keywords and design constraints
- Technical stack preferences
- Existing high-precision prompt samples

If essential personal details are missing, make reasonable assumptions and mark them inside the prompt as placeholders. Do not block on questions unless the missing detail would change the whole site direction.

## Workflow

1. Identify the input type: natural language, reference images, personal/project materials, existing prompts, or mixed input.
2. Extract the user's identity: role, domain, audience, offer, project strengths, and differentiation.
3. Define the design point of view using `frontend-design` style judgment:
   - Purpose: what the site needs to do and who it serves.
   - Tone: choose a clear aesthetic direction, not generic "premium" or "modern."
   - Constraints: framework, performance, responsiveness, accessibility, assets.
   - Differentiation: the one visual or narrative idea the visitor should remember.
4. If reference images are provided, analyze their design language and translate it into reusable website rules. Do not copy the composition directly.
5. Design the portfolio information architecture and section sequence.
6. Output the final website-generation prompt using the fixed structure in `references/prompt-structure.md`.
7. End with a `QUALITY CHECKLIST` that tests whether the prompt is specific enough to drive page design.
8. Save the generated prompt as a Markdown `.md` file unless the user explicitly asks for chat-only output.

## Reference Image Rules

When the user provides reference images, first analyze:

- Overall mood and visual personality
- Composition and spatial rhythm
- Color system and contrast
- Typography attitude
- Material, texture, lighting, and depth
- Visual focal points
- Motion or interaction implications
- Which traits can be translated into the portfolio site
- Which traits must not be copied literally

Use reference images as design-language input, not as layouts to duplicate.

## Output Rules

- Always output a high-precision prompt, not React, HTML, CSS, or implementation files.
- Use the fixed uppercase section headings from `references/prompt-structure.md`.
- Keep the structure aligned with the user's `Portfolio prompt.md` sample: brief, fonts, color theme, visual effects, media, section breakdown, dependencies, page structure, animation patterns, design patterns.
- Add `QUALITY CHECKLIST` at the end.
- Save the final prompt as a Markdown `.md` file by default, unless the user explicitly asks for chat-only output.
- Include enough detail for another AI coding tool to build the page without inventing the main design system.
- Specify layout, copy direction, visual treatment, interaction, motion, responsive behavior, and component intent for each section.
- Avoid generic portfolio language, vague self-praise, and template-like SaaS sections.
- If no stack is provided, default to React + Vite + Tailwind CSS + shadcn/ui + Framer Motion / motion + lucide-react.

## Saving And Reuse

Generated prompts should be saved as Markdown by default so the user can edit and reuse them.

Default location when working in a general workspace:

```text
portfolio-prompts/
  YYYY-MM-DD-subject-style-purpose.md
```

Default location when the prompt belongs to a specific web project:

```text
PROMPT.md
```

Examples:

```text
portfolio-prompts/2026-04-15-ai-designer-monochrome-portfolio.md
portfolio-prompts/2026-04-15-aigc-educator-editorial-portfolio.md
portfolio-site/PROMPT.md
```

Use this Markdown wrapper:

```markdown
# [Short Prompt Name]

## Source

- Skill: portfolio-prompt-designer
- Date: YYYY-MM-DD
- Input type: Reference image / natural language / mixed input
- Goal: Generate a portfolio website prompt

## Prompt

OPENING BUILD BRIEF
...
```

Keep the actual prompt headings unchanged after `## Prompt`.

After saving, tell the user the file path and give only a brief summary in chat. Do not paste the entire prompt in chat unless the user asks for it.

Use `.md` because the output is structured text that benefits from headings, code blocks, checklists, and easy reuse in coding agents. Avoid `.txt`, `.json`, `.docx`, and `.html` unless the user has a specific reason.

## Prompt Structure Reference

For the required output structure and per-section requirements, read `references/prompt-structure.md`.
