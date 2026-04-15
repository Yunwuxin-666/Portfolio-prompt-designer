# Portfolio Prompt Output Structure

Use this reference whenever `portfolio-prompt-designer` is asked to generate a portfolio website prompt. The prompt should be saved as Markdown by default unless the user explicitly asks for chat-only output.

## Required Output Headings

Every prompt must use these headings in this exact order:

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

Keep these headings in English uppercase so the structure matches high-precision frontend prompt samples.

## 1. OPENING BUILD BRIEF

Write a direct build instruction. Include:

- Site type: single-page portfolio, personal brand site, creator homepage, or multi-section landing page.
- Person or brand represented: role, domain, audience, and differentiation.
- Default stack when unspecified: React + Vite + Tailwind CSS + shadcn/ui + Framer Motion / motion + lucide-react.
- A clear aesthetic direction with specific traits.
- Explicit anti-goals, such as avoiding generic freelancer portfolios, startup SaaS layouts, vague self-promotion, or copied reference compositions.

## 2. FONTS

Specify:

- Google Fonts or locally available font recommendations.
- Heading font, body font, and optional mono/accent font.
- Tailwind fontFamily naming if relevant.
- Why the pairing fits the person's identity and site tone.
- Avoid overused generic font choices unless the user requests them.

## 3. COLOR THEME

Provide CSS custom properties in HSL format when possible. Include:

- `--background`
- `--foreground`
- `--card`
- `--card-foreground`
- `--primary`
- `--primary-foreground`
- `--secondary`
- `--secondary-foreground`
- `--muted`
- `--muted-foreground`
- `--accent`
- `--accent-foreground`
- `--border`
- `--input`
- `--ring`
- `--radius`
- Additional variables for glass, grain, glow, noise, shadows, or project media treatments when useful.

The palette must support the selected aesthetic and the user's personal direction. Do not reuse the sample's liquid-glass blue palette unless it actually fits.

## 4. CORE VISUAL EFFECTS

Define the main visual system. This section replaces or generalizes sample sections such as `LIQUID GLASS CSS`.

Include:

- Named effect classes or systems, such as `editorial-panel`, `project-glass`, `kinetic-caption`, `grain-overlay`, `image-hover-reveal`, or `timeline-thread`.
- CSS-level behavior when important: background, blur, borders, shadows, blend modes, pseudo-elements, masks, hover states.
- Where each effect is used.
- The reason the effect supports the portfolio identity.

Use detailed CSS snippets only for core reusable effects. Do not output full app code.

## 5. ASSETS & MEDIA URLS

List expected assets and how to use them:

- Portrait or avatar
- Project thumbnails
- Case study images
- Short video loops or GIFs
- Logo or mark
- Background textures
- Reference-image-derived mood notes
- Placeholder guidance when assets are missing

If the user provides reference images, summarize the translated visual language here. Do not instruct the builder to copy the reference image.

## 6. SECTION-BY-SECTION BREAKDOWN

This is the most important section. For each section, include:

- Section name
- Purpose
- Layout
- Copy direction or exact starter copy
- Visual treatment
- Interaction and motion
- Responsive behavior

Default portfolio sections:

1. `NAVBAR`
2. `HERO SECTION`
3. `IDENTITY / POSITIONING`
4. `SELECTED WORKS`
5. `PROJECT DETAIL CARDS`
6. `METHOD / PROCESS`
7. `SERVICES / COLLABORATION`
8. `ABOUT`
9. `TESTIMONIALS / PROOF`
10. `CTA + FOOTER`

Adjust section names if the user's portfolio has a different purpose, but keep the same level of detail.

## 7. KEY DEPENDENCIES

Use a JSON-like dependency block when the stack is React-based. Default recommendations:

```json
{
  "motion": "^12.x",
  "lucide-react": "^0.x",
  "react-router-dom": "^6.x"
}
```

Add `hls.js`, Three.js, GSAP, Lenis, or other libraries only when the prompt actually requires them. Explain important icon choices and media dependencies.

## 8. OVERALL PAGE STRUCTURE

Provide a component tree or page skeleton, for example:

```html
<div className="bg-background text-foreground">
  <Navbar />
  <Hero />
  <Identity />
  <SelectedWorks />
  <ProjectDetails />
  <Process />
  <Services />
  <About />
  <Proof />
  <CtaFooter />
</div>
```

The structure should help another agent understand component boundaries, not serve as final implementation code.

## 9. ANIMATION PATTERNS

Specify motion rules:

- Page load sequence
- Hero heading reveal
- Scroll-triggered reveals
- Project card hover behavior
- Image or video transitions
- CTA micro-interactions
- Reduced-motion fallback

Tie animation to the aesthetic direction. Avoid random micro-interactions.

## 10. DESIGN PATTERNS USED THROUGHOUT

Define reusable design rules:

- Section badges
- Section headings
- Body text
- Project cards
- Buttons and CTAs
- Image containers
- Dividers and borders
- Spacing rhythm
- Mobile behavior
- Accessibility expectations

These rules should make the generated site feel cohesive even across many sections.

## 11. QUALITY CHECKLIST

End with a checklist that verifies:

- The prompt reflects the user's personal identity and audience.
- The design direction is specific, not generic.
- Reference images are translated, not copied.
- Each section has layout, content, visual, interaction, and responsive details.
- Fonts, colors, visual effects, assets, dependencies, structure, animations, and design patterns are present.
- The prompt is ready for a frontend coding agent to build from.
- The output does not include full implementation code unless explicitly requested.

## Hard Constraints

- Do not omit required headings.
- Do not output generic "modern portfolio" language without concrete design decisions.
- Do not directly copy reference layouts, brands, or protected visual identities.
- Do not default to direct code output.
- Do not leave vague placeholders if the user provided enough information to infer a strong direction.

## Saving Recommendation

Always save the generated prompt as Markdown unless the user explicitly asks for chat-only output:

```text
portfolio-prompts/YYYY-MM-DD-subject-style-purpose.md
```

For prompts tied to a specific implementation project, save it at the project root:

```text
PROMPT.md
```

A reusable Markdown prompt may optionally include a short metadata block before the actual prompt:

```markdown
# AI Designer Portfolio Prompt

## Source

- Skill: portfolio-prompt-designer
- Date: YYYY-MM-DD
- Input type: Reference image + natural language
- Goal: Generate a portfolio website prompt

## Prompt

OPENING BUILD BRIEF
...
```

Keep the actual prompt headings unchanged after `## Prompt`.

After writing the Markdown file, respond with the saved file path and a short note. Do not paste the full prompt in chat unless requested.
