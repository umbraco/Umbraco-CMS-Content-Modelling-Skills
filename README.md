# Umbraco CMS Content Modelling Skills Marketplace

> **Experimental Beta:** This project is an exploration of what's possible with Skills for Umbraco. It's evolving as we learn what works best.

An opinionated collection of skills that help developers create the content structures for Umbraco
sites: document types, element types, data types, compositions, blocks and content structure.

| Plugin | Focus |
|--------|-------|
| `umbraco-cms-content-modelling-skills` | Document types, element types, data types, compositions, content structure |

Looking for site build-out, templates, controllers or delivery? Those skills live in the sibling
[Umbraco CMS Implementation Skills](https://github.com/umbraco/Umbraco-CMS-Implementation-Skills)
marketplace.

## Skills

Every skill works **requirements-first**: it reads the site, writes the change as a markdown
requirements doc, stops for your approval, applies it through the
[Umbraco Developer MCP](https://docs.umbraco.com/umbraco-in-ai/mcp/cms-developer-mcp) (or hands you a
backoffice walkthrough), then reads the result back. Two hub skills hold the shared rules and
workflow; the others link into them. The [plugin guide](plugins/content-modelling/README.md) explains
how they fit together.

| Skill | What it does |
|-------|--------------|
| `umbraco-content-model-conventions` | The rule book: names, aliases, tree, tabs and sorts, compositions, icons, allowed children, templates |
| `umbraco-content-requirements-documentation` | The requirements doc format, the six-step change workflow, apply via MCP or manually, verify, and the requirements linter |
| `umbraco-add-page` | One page: its document type, template, SEO composition and parent, plus any block, block area or data type it needs, in one changeset |
| `umbraco-add-document-type` | The schema of one document type, never a template: a plain type visitors never land on, or the schema of a page, data folder or site settings when another skill calls it |
| `umbraco-add-listing-page` | A listing page, its item type, the collection view and both templates |
| `umbraco-add-composition` | One single-concern composition (SEO, sharing, page details) applied to the right types |
| `umbraco-add-element-type` | One element type: a content element, a repeater item, a settings model or a settings composition |
| `umbraco-add-block` | One block: the content element, with a settings element when it has style options, a repeater's items, placed in an existing block area |
| `umbraco-configure-block-editor` | A Block Grid per placement or a Block List per repeater, and the property that uses it |
| `umbraco-add-data-type` | Reuse or create a data type, pick the editor, name and file it |
| `umbraco-add-data-folder` | Shared content that is not a page (authors, categories) and the picker pages use |
| `umbraco-add-site-settings` | The `siteSettings` singleton at the content root |
| `umbraco-change-document-type` | Change a type that already exists, saying which changes lose content |
| `umbraco-review-content-model` | Audit a model against the conventions and report, ranked by severity; changes nothing |

## Quick Start

Add the marketplace:
```bash
/plugin marketplace add umbraco/Umbraco-CMS-Content-Modelling-Skills
```

Install the plugin:
```bash
/plugin install umbraco-cms-content-modelling-skills@umbraco-cms-content-modelling-marketplace
```

For the skills to apply changes for you, connect the
[Umbraco Developer MCP](https://docs.umbraco.com/umbraco-in-ai/mcp/cms-developer-mcp) to your Umbraco
17+ site. Without it, the skills give you a backoffice walkthrough instead.

> **Moving from the implementation marketplace?** These skills used to ship in
> `umbraco-cms-implementation-marketplace`. The plugin name is unchanged; uninstall it from the old
> marketplace and install it from this one.

---

## Install for Other Editors (Cursor, GitHub Copilot, Windsurf, and more)

These skills use the open [SKILL.md](https://agentskills.io/home) format, supported natively by multiple AI coding tools. Install them into any supported editor using the [Vercel Skills CLI](https://github.com/vercel-labs/skills).

Most supported editors read skills from a **shared `.agents/skills/` directory** rather
than an editor-specific one, so one install typically covers your whole team — see
[Where skills get installed](#where-skills-get-installed).

> **Note:** The `-a` flag targets a specific editor. Without it, the CLI installs once
> into the shared `.agents/skills/` directory and symlinks `.claude/skills/` to it — it
> does *not* copy the skills into every agent's directory.

Install all skills for your editor:
```bash
# For Cursor
npx skills add umbraco/Umbraco-CMS-Content-Modelling-Skills --skill '*' -a cursor

# For GitHub Copilot
npx skills add umbraco/Umbraco-CMS-Content-Modelling-Skills --skill '*' -a github-copilot

# For Devin CLI
npx skills add umbraco/Umbraco-CMS-Content-Modelling-Skills --skill '*' -a devin

# For Devin Desktop (formerly Windsurf)
npx skills add umbraco/Umbraco-CMS-Content-Modelling-Skills --skill '*' -a windsurf
```

### Where skills get installed

`.agents/skills/` is the **recommended** portable, cross-agent location. Devin,
Devin Desktop/Windsurf, Cursor, GitHub Copilot, Codex, Gemini CLI, OpenCode and
many others can discover skills there. You generally don't need a per-agent copy:

```
your-project/
└── .agents/
    └── skills/
        ├── umbraco-add-page/SKILL.md
        └── umbraco-add-block/SKILL.md
```

| Editor | Minimum Version | Installs to |
|--------|----------------|-------------|
| **Cursor** | 2.4+ (January 2026) | `.agents/skills/` |
| **GitHub Copilot** (VS Code) | VS Code 1.109+ (January 2026) | `.agents/skills/` |
| **GitHub Copilot** (Coding Agent) | Supported | `.agents/skills/` |
| **Codex / Gemini CLI / OpenCode** | Current | `.agents/skills/` |
| **Claude Code** | Current (use Quick Start above) | `.claude/skills/` |
| **Devin CLI** | Current | `.agents/skills/` |
| **Devin Desktop (formerly Windsurf)** | Current | `.agents/skills/` |

**Claude Code exception.** `-a claude-code` writes to `.claude/skills/`; Devin,
Devin Desktop (formerly Windsurf), and the other agents in the table use the
shared `.agents/skills/` location.

If you omit `-a`, the CLI uses its detected agents or prompts for selection; the
shared location is `.agents/skills/`.

Cursor additionally reads `.cursor/skills/`, `.claude/skills/` and `.codex/skills/`, so
skills already installed for another agent are usually picked up without reinstalling.

Editors load skills **on-demand** — they read only each skill's `name` and `description`
up front, then load the full `SKILL.md` when it matches what you're working on. That is
why a skill's `description` matters: it is the only text the agent sees when deciding
whether the skill is relevant.

Skills are installed as **copies**, pinned in a `skills-lock.json`. To pick up changes
after this repo is updated:

```bash
npx skills update
```

VS Code users who would rather track this repo live than hold copies can clone it once
and point [`chat.agentSkillsLocations`](https://code.visualstudio.com/docs/agent-customization/agent-skills)
at the checkout instead.

---

## Contributing

See [AGENTS.md](AGENTS.md) for the conventions, the authoring skills and the validation gates. All
tooling is Node with no dependencies:

```bash
node --test scripts/*.test.mjs .claude/skills/*/*/*.test.mjs
node scripts/validate-skills.mjs --check-index
node scripts/check-skill-links.mjs
node scripts/check-skill-frontmatter.mjs
```

## License

[MIT](LICENSE)
