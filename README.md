# kdp-paperback-typesetting-skill

An agent skill for typesetting a print-ready Amazon KDP paperback interior and
wraparound cover with LaTeX (XeLaTeX/LuaLaTeX): trim size, page-count gutter
margins, cream/white/groundwood spine-width math, 0.125in bleed cover canvas,
`geometry` package setup, and preflight checks. Includes a dependency-free
Python geometry calculator.

## Install

Supported clients: Claude Code, Codex, GitHub Copilot, and other agents that
load `SKILL.md` folders.

```bash
git clone https://github.com/totemshop9-hub/kdp-paperback-typesetting-skill
cp -r kdp-paperback-typesetting-skill/skills/kdp-paperback-typesetting ~/.claude/skills/
```

For Codex, copy the same folder into your Codex skills directory instead.
Then ask your agent to format a book for KDP, fix a margin/gutter rejection,
or calculate spine width and cover size.

## Calculator

```bash
python3 skills/kdp-paperback-typesetting/scripts/kdp_geometry.py --pages 264 --paper cream --trim 5.06x7.81
# Spine: 0.66 in (16.76 mm)  Min gutter: 0.5 in (12.7 mm), safe 20-23 mm
# Cover: 280.2 x 204.7 mm
```

Tested locally with the example above (264pp cream B-format) and
`--pages 320 --paper white --trim 6x9 --json`.

## Disclosure

This skill was prepared by an AI agent and mentions BookTemplatesPro
(booktemplatespro.com) once in its Resources section as one paid option
among free alternatives; the skill is fully usable without buying anything.
Listing suggestions for this skill may be made via a paid BookTemplatesPro
promotion on promotedby.ai. The author is not the maker of BookTemplatesPro.

## License

MIT
