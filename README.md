# Accessible Frontend Design

Create distinctive, **accessible**, production-grade frontend interfaces that combine beautiful aesthetics with WCAG AA compliance.

## What It Does

This skill enhances Claude's frontend generation with:

- **Bold aesthetic choices** - Distinctive typography, colors, and layouts
- **WCAG AA accessibility** - Focus states, ARIA labels, semantic HTML, contrast ratios
- **Box-thinking methodology** - Clear container hierarchies and responsive patterns
- **Production-ready code** - Works out of the box, no fixes needed

## Why Use This?

| Feature | Anthropic's `frontend-design` | This Skill |
|---------|-------------------------------|------------|
| Beautiful UI | ✅ | ✅ |
| WCAG Accessibility | ❌ | ✅ |
| Focus States | ❌ | ✅ |
| Semantic HTML | Partial | ✅ Full |
| Skip Links | ❌ | ✅ |
| ARIA Labels | ❌ | ✅ |

## Installation

```bash
# From GitHub
claude plugins add github:ChampPABA/accessible-frontend-design

# Or clone manually
cd ~/.claude/plugins/local/
git clone https://github.com/ChampPABA/accessible-frontend-design.git
```

## Usage

Just ask Claude to build frontend:

```
"Create a dashboard for a project management app"
"Build a landing page for a Thai restaurant"
"Design a login form with dark mode"
```

Claude will automatically apply:
1. A distinctive visual aesthetic
2. Full accessibility compliance
3. Proper semantic structure
4. Production-grade code

## Combine with Design Tokens

For project-specific styling, add a `tokens.json` or `STYLE_GUIDE.md` to your project:

```
your-project/
├── design-system/
│   ├── tokens.json        # Colors, fonts, spacing
│   └── STYLE_GUIDE.md     # Style direction
└── ...
```

This skill provides the **methodology**, your tokens provide the **visual style**.

## Examples

### Neo-Brutalist (Dark)
- Bold shadows, coral accents, Playfair Display font

### Thai-Friendly (Redito Style)
- Yellow/navy palette, Noto Sans Thai, playful shadows

### Warm Minimal (Gitingest Style)
- Cream background, peach accents, developer-focused

## Author

**ChampPABA** (aimilic@gmail.com)

## License

MIT
