# Flowmance skills

Five agent skills from Flowmance, for Claude Code, Claude, Cursor and other clients that read the Agent Skills format
(a folder with a `SKILL.md`).

Most design skills teach an agent taste. Ours teach it what we learned by doing the work: pasting 1,000+ sections into
real Webflow and Framer projects, publishing them, and comparing each one frame by frame with the live template until
the motion matched. These skills give your agent that knowledge. It can find the right section and drop it into a
Next.js, React, Astro or HTML project through the Flowmance MCP with its fonts and animation intact. It can paste into
Webflow or Framer without losing the motion, and fix it when it's gone. It can rebrand a template without breaking its
CMS or interactions, pick a template that really fits your project, and turn Webflow interactions into clean GSAP code.
Free to install. They work best with Sections and the Flowmance MCP, included with All Access and Lifetime.

## The skills

| Skill | What it does | Needs |
|---|---|---|
| `flowmance-sections-via-mcp` | Find a section and add it to a Next.js / React / Astro / HTML project, with fonts and motion working | Flowmance MCP + key |
| `flowmance-paste-and-keep-motion` | Paste a section into Webflow or Framer and keep its animation; fix lost motion and fonts | A Flowmance account (MCP optional) |
| `flowmance-customize-template` | Rebrand a template or section (colours, fonts, logo, copy, images, CMS) without breaking motion or CMS | None (MCP optional, for DESIGN.md) |
| `flowmance-pick-a-template` | Short interview, then 2-3 template picks with demo, platform and plan | Flowmance MCP (search works without a key) |
| `flowmance-webflow-to-code` | Convert Webflow IX2 / IX3 interactions to GSAP + ScrollTrigger in HTML, Next.js or Astro | None |

## Install

**All five, Claude Code plugin marketplace**
```bash
claude plugin marketplace add Flowmance/skills
claude plugin install flowmance-skills@flowmance
```

**One skill at a time (any client that supports `npx skills`)**
```bash
npx skills add https://github.com/Flowmance/skills --skill flowmance-sections-via-mcp
npx skills add https://github.com/Flowmance/skills --skill flowmance-paste-and-keep-motion
npx skills add https://github.com/Flowmance/skills --skill flowmance-customize-template
npx skills add https://github.com/Flowmance/skills --skill flowmance-pick-a-template
npx skills add https://github.com/Flowmance/skills --skill flowmance-webflow-to-code
```

**By hand (Claude Code)**: copy a skill's folder from `skills/` into `~/.claude/skills/` (all projects) or `.claude/skills/` (one
project). **Claude.ai / Claude Desktop**: Settings > Capabilities > Skills > upload the skill's folder as a zip.

**Connect the MCP** (for the first and fourth skill): create a key at flowmance.com/account (MCP keys), then:
```bash
claude mcp add --transport http flowmance https://www.flowmance.com/api/mcp --header "Authorization: Bearer <your key>"
```
Cursor and Claude Desktop setup: flowmance.com/mcp.

## Rules every skill follows

- **Licence**: sections and templates are used under your plan. Free items with a free account: one end product. All
  Access and Lifetime: unlimited personal and client projects. Never resold, redistributed or published as a kit.
- **Notices**: Flowmance doesn't require a credit; the skills keep every third-party notice (fonts, icons, libraries).
- **Rate limits**: the MCP allows 60 calls a minute per key, and `get_section` 50 a day on a free account, 500 on a paid
  plan. The skills search once, fetch only what you picked, and stop on a limit message.
- **Keys**: never printed, logged or committed.

## Licence of these skills

MIT (see [LICENSE](LICENSE)). The skills are free to use, change and share. Flowmance sections and templates themselves are licensed by your Flowmance plan, not by this licence.
