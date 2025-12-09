---
name: accessible-frontend-design
description: Create distinctive, accessible, production-grade frontend interfaces with WCAG AA compliance. Combines Anthropic's bold aesthetics with full accessibility support.
license: MIT
---

This skill guides creation of distinctive, production-grade frontend interfaces that avoid generic "AI slop" aesthetics while maintaining full WCAG AA accessibility. Implement real working code with exceptional attention to aesthetic details, creative choices, AND accessibility for all users.

The user provides frontend requirements: a component, page, application, or interface to build. They may include context about the purpose, audience, or technical constraints.

---

## Design Thinking

Before coding, understand the context and commit to a BOLD aesthetic direction:

- **Purpose**: What problem does this interface solve? Who uses it?
- **Tone**: Pick an extreme: brutally minimal, maximalist chaos, retro-futuristic, organic/natural, luxury/refined, playful/toy-like, editorial/magazine, brutalist/raw, art deco/geometric, soft/pastel, industrial/utilitarian, etc. There are so many flavors to choose from. Use these for inspiration but design one that is true to the aesthetic direction.
- **Accessibility**: How will keyboard users, screen reader users, and users with visual impairments interact? Plan this from the start.
- **Constraints**: Technical requirements (framework, performance, accessibility level).
- **Differentiation**: What makes this UNFORGETTABLE while remaining usable by everyone?

**CRITICAL**: Choose a clear conceptual direction and execute it with precision. Bold maximalism and refined minimalism both work - the key is intentionality, not intensity. Bold design and accessibility are NOT mutually exclusive.

Then implement working code (HTML/CSS/JS, React, Vue, etc.) that is:
- Production-grade and functional
- Visually striking and memorable
- Cohesive with a clear aesthetic point-of-view
- Meticulously refined in every detail
- Fully accessible (WCAG AA compliant)

---

## Box-Thinking Methodology

Analyze layouts as hierarchical boxes before implementation:

1. **Identify Boxes**: Every element is a box - containers, cards, buttons, text blocks
2. **Define Hierarchy**: Parent → Child relationships, nesting levels
3. **Plan Responsive Behavior**: How boxes reflow at breakpoints
4. **Consistent Spacing**: Use a base unit (4px/8px) for all margins/padding

```
┌─────────────────────────────────────┐ ← Page Container
│  ┌─────────────────────────────┐    │ ← Section
│  │  ┌─────┐ ┌─────┐ ┌─────┐    │    │ ← Cards (flex/grid)
│  │  │     │ │     │ │     │    │    │
│  │  └─────┘ └─────┘ └─────┘    │    │
│  └─────────────────────────────┘    │
└─────────────────────────────────────┘
```

---

## Frontend Aesthetics Guidelines

Focus on:

- **Typography**: Choose fonts that are beautiful, unique, and interesting. Avoid generic fonts like Arial and Inter; opt instead for distinctive choices that elevate the frontend's aesthetics; unexpected, characterful font choices. Pair a distinctive display font with a refined body font. Use proper hierarchy: h1 → h2 → h3 → p. Line height: 1.5-1.7 for body, 1.1-1.3 for headings.

- **Color & Theme**: Commit to a cohesive aesthetic. Use CSS variables for consistency. Dominant colors with sharp accents outperform timid, evenly-distributed palettes. Follow the 60-30-10 rule: 60% dominant, 30% secondary, 10% accent. Define semantic colors: `--color-success`, `--color-error`, `--color-focus`. Test all color combinations for WCAG contrast compliance (4.5:1 for normal text, 3:1 for large text).

- **Motion**: Use animations for effects and micro-interactions. Prioritize CSS-only solutions for HTML. Use Motion library for React when available. Focus on high-impact moments: one well-orchestrated page load with staggered reveals (animation-delay) creates more delight than scattered micro-interactions. Use scroll-triggering and hover states that surprise. ALWAYS respect `prefers-reduced-motion`.

- **Spatial Composition**: Unexpected layouts. Asymmetry. Overlap. Diagonal flow. Grid-breaking elements. Generous negative space OR controlled density. Use consistent spacing scale (4px, 8px, 16px, 24px, 32px, 48px, 64px).

- **Backgrounds & Visual Details**: Create atmosphere and depth rather than defaulting to solid colors. Add contextual effects and textures that match the overall aesthetic. Apply creative forms like gradient meshes, noise textures, geometric patterns, layered transparencies, dramatic shadows, decorative borders, custom cursors, and grain overlays.

---

## Accessibility Requirements (WCAG AA)

### Skip Links (MANDATORY)
```html
<a href="#main-content" class="skip-link">Skip to main content</a>
```

### Semantic HTML (MANDATORY)
```html
<header role="banner">
<nav aria-label="Main navigation">
<main id="main-content">
<article>
<section aria-labelledby="section-heading">
<footer role="contentinfo">
```

### Focus States (MANDATORY)
```css
*:focus-visible {
  outline: 2px solid var(--focus-color);
  outline-offset: 2px;
}

/* Never remove focus, only enhance it */
button:focus-visible {
  outline: 2px solid var(--focus-color);
  box-shadow: 0 0 0 4px var(--focus-ring);
}
```

### ARIA Labels
```html
<button aria-label="Close modal">×</button>
<nav aria-label="Main navigation">
<input aria-describedby="password-requirements">
<div role="alert" aria-live="polite">
```

### Reduced Motion (MANDATORY)
```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }
}
```

---

## Code Quality Requirements

### Production-Ready
- No placeholder content - use realistic data
- Error states and loading states included
- Form validation with accessible error messages
- Responsive by default (mobile-first)

### Performance
- Optimize images: WebP format, lazy loading
- Critical CSS inline, non-critical deferred
- Font subsetting for custom fonts
- Use `font-display: swap` for web fonts

### Component Structure
```tsx
export function Card({ title, description, onClick }: CardProps) {
  return (
    <article
      className="card"
      tabIndex={0}
      onClick={onClick}
      onKeyDown={(e) => e.key === 'Enter' && onClick?.()}
    >
      <h3 className="card-title">{title}</h3>
      <p className="card-description">{description}</p>
    </article>
  );
}
```

---

## UI States Patterns (MANDATORY)

Every interactive component MUST handle all possible states. Plan these BEFORE implementation.

### Empty State (Zero State)

When there is no data to display, provide helpful guidance:

- Friendly illustration or icon (decorative, aria-hidden="true")
- Clear message explaining the empty state  
- Primary CTA to take action
- Never show a blank screen

### Loading State

Show progress while fetching data:

- aria-busy="true" on container during load
- aria-live="polite" for dynamic updates
- Minimum display time: 300ms (prevent flash)
- Skeleton > Spinner for content areas
- Spinner acceptable for buttons/small areas

### Success State

Confirm successful actions clearly:

- role="status" + aria-live="polite" for screen readers
- Clear confirmation message
- Visual indicator (checkmark, green color)
- Auto-dismiss after 3-5 seconds (optional)
- Suggest next action when appropriate

### Error State

Help users recover from errors:

- aria-invalid="true" on invalid inputs
- aria-describedby linking input to error message
- role="alert" for important errors (announces immediately)
- Actionable message (what went wrong + how to fix)
- Retry button when applicable
- Never just show "Error" - be specific

### Disabled State

Indicate non-interactive elements:

- Visual difference (opacity, muted colors)
- disabled attribute for native behavior
- Explain WHY it is disabled when not obvious
- cursor: not-allowed for visual hint

### State Transitions

Animate between states smoothly:

- transition: opacity 200ms ease-in-out
- Always respect prefers-reduced-motion
- State flow: Empty -> Loading -> Success/Error -> Content

---

## Design Tokens Integration

When a project has `tokens.json` or `STYLE_GUIDE.md`, apply those specific values:

```json
{
  "colors": {
    "primary": "#FFCF32",
    "secondary": "#2C3F56",
    "background": "#FFFFFF"
  },
  "fonts": {
    "heading": "Playfair Display",
    "body": "DM Sans"
  }
}
```

---

## What to NEVER Do

### Visual
- ❌ Generic AI-generated aesthetics: overused font families (Inter, Roboto, Arial, system fonts)
- ❌ Cliched color schemes (particularly purple gradients on white backgrounds)
- ❌ Predictable layouts and component patterns
- ❌ Cookie-cutter design that lacks context-specific character
- ❌ Same design for every project - VARY your choices

### Accessibility
- ❌ Remove focus outlines without replacement
- ❌ Use color alone to indicate state
- ❌ Skip heading levels (h1 → h3)
- ❌ Use div for interactive elements (use button, a)
- ❌ Forget alt text on images
- ❌ Use placeholder as label
- ❌ Auto-play media without controls
- ❌ Ignore prefers-reduced-motion

---

Interpret creatively and make unexpected choices that feel genuinely designed for the context. No design should be the same. Vary between light and dark themes, different fonts, different aesthetics. NEVER converge on common choices across generations.

**IMPORTANT**: Match implementation complexity to the aesthetic vision. Maximalist designs need elaborate code with extensive animations and effects. Minimalist or refined designs need restraint, precision, and careful attention to spacing, typography, and subtle details. Elegance comes from executing the vision well.

Remember: Claude is capable of extraordinary creative work. Don't hold back, show what can truly be created when thinking outside the box and committing fully to a distinctive vision - while ensuring EVERYONE can use it.

---

**Accessibility is not a feature, it's a requirement. Every user deserves a beautiful AND usable experience.**
