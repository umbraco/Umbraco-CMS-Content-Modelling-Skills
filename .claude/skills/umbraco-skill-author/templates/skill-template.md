# Skill templates

Skeletons for a new skill. Copy-paste and replace every `<Placeholder>`. Delete parts you don't
need (a single-approach skill may need no `references/` and no `assets/`).

## Folder

```
plugins/content-modelling/skills/<skill-name>/
├── SKILL.md
├── references/<approach>.md      # one per approach, or one per task in a single-approach skill (optional)
├── assets/<template>.md          # markdown templates with <Placeholder> tokens (optional)
├── scripts/<helper>.mjs          # deterministic helpers the skill runs (Node, no dependencies; optional)
└── evals/
    ├── evals.json
    └── files/mcp/<site-context>.md   # recorded MCP read results for the MCP-connected prompt (optional)
```

## SKILL.md skeleton

```markdown
---
name: <skill-name>
description: >
  <What it does in one line>. Use this whenever the user asks to <trigger phrase>,
  <another real user wording>, or <adjacent goal they'd phrase it as>, or reports
  <a symptom a newcomer would describe, e.g. "stuck on the installer">.
  SKIP: <non-applicable cases, e.g. non-Umbraco projects or Umbraco < X>.
---

# <Skill Title>

<One-paragraph intro.>

<!-- Only if more than one approach: -->
| | **A — <name>** (default) | **B — <name>** |
|---|---|---|
| Reference | [approach-a.md](references/approach-a.md) | [approach-b.md](references/approach-b.md) |
| Source | <custom code / official docs> | <...> |
| Best for | <...> | <...> |

**Before writing any code, open the reference for the approach you choose and start from its
asset.** <Name one or two traps it covers, e.g. "a property alias the target type already has blocks the composition.">

### How to decide
Default to A. Choose B when <condition>. Prefer the Umbraco Developer MCP; if unavailable, walk
the user through it manually — only fall back when <condition>.

## Version compatibility
Targets **Umbraco <X>+**. <Any "introduced in vX" API notes.>

## Best practices
- <Domain guidance, not just restated code.>

## Validation
Objective assertions live in [`evals/evals.json`](evals/evals.json); run them with
`umbraco-skill-evaluator`. Coverage tier: **Documented**. This skill ships no code. The
requirements docs it writes are checked by the linter in
`umbraco-content-requirements-documentation`, and an eval graded the guidance. Nothing ran against
a live site.
```

## references/<approach>.md skeleton

```markdown
# Approach <X> — <name>

<One-line summary.> Choose this when <condition>; otherwise use [the alternative](<other>.md).

## Building blocks (fetch the docs before implementing)
- **<concept>** — <role>: [<title>](https://docs.umbraco.com/.../<page>.md)

<!-- Only if a linked page says something the source, a running site or the MCP disproved: -->
## Docs corrections (Umbraco <version>)
| Docs say | Problem | Do instead |
|---|---|---|
| <claim> | <what fails, verified> | <the working version> |

## Steps
1. Inspect the site (through the MCP if connected): the types, folders and data types the change touches.
2. Write the requirements doc, substituting <Placeholder> tokens, and lint it.
3. Stop for approval, apply (MCP or manual walkthrough), then read every artefact back. If nothing
   was applied, say so honestly.

## Done
Tell the user: <where it lives, how to use it, any config to add>.
```

## references/<task>.md skeleton

For a single-approach skill whose references split by task or topic, not by approach.

```markdown
# <Task>

<What this file gets the user to, in one or two lines.> <Link the sibling reference that comes
before or after it.>

<!-- Required over 100 lines. Each entry says when to read it. -->
## Contents
- [Building blocks](#building-blocks-fetch-the-docs-before-implementing): the docs pages to fetch first
- [<Situation>](#<anchor>): read when <situation or symptom>
- [Docs corrections](#docs-corrections-umbraco-<version>): read before following a linked docs page

## Building blocks (fetch the docs before implementing)
- **<concept>**: [<title>](https://docs.umbraco.com/.../<page>.md)

## <Situation>
<Steps or rules for this situation. One section per situation the Contents names.>

<!-- Only if a linked page says something the source, a running site or the MCP disproved: -->
## Docs corrections (Umbraco <version>)
| Docs say | Problem | Do instead |
|---|---|---|
| <claim> | <what fails, verified> | <the working version> |

## Done
Tell the user: <what now exists, how to check it, what is left to them>.
```

## evals/evals.json skeleton

```json
{
  "skill_name": "<skill-name>",
  "evals": [
    {
      "id": 1,
      "prompt": "<realistic, multi-step user request with context>",
      "expected_output": "<what a correct run produces>",
      "files": [],
      "expectations": [
        "<objective, checkable assertion>",
        "The agent stops for approval before applying, and does not claim it applied or read back a change it did not"
      ]
    }
  ]
}
```
