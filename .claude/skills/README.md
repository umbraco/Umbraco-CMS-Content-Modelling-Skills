# `.claude/skills`

This directory holds **project-local Claude Code skills** used to *author, validate and
maintain* the skills that ship in this marketplace — not the published skills themselves.
Nothing here ships in a plugin.

The published skills live in the plugin: `plugins/content-modelling/skills/`.

## What's here

Each of these answers a different question, and none of them covers for another:

| Skill | Answers |
|-------|---------|
| `umbraco-skill-author` | How should this skill be **shaped**? House conventions, authoring steps, templates, and the conformance checklist. Start here. |
| `umbraco-skill-evaluator` | Does Claude actually **do** the modelling work right when the skill is loaded? The with-skill vs. baseline eval loop. |
| `umbraco-skill-reviewer` | Is a skill PR **ready to merge**? Reviews it against the others, fixes it on the PR branch, verifies, and summarises. Works through the `for-ai-review` queue. |

```
.claude/skills/
├── umbraco-skill-author/
│   ├── SKILL.md
│   ├── references/          # authoring-steps, conformance-checklist, reviewer-house-rules
│   └── templates/
├── umbraco-skill-evaluator/
│   ├── SKILL.md
│   ├── agents/              # grader
│   ├── references/
│   ├── scripts/
│   └── eval-viewer/
└── umbraco-skill-reviewer/
    ├── SKILL.md
    ├── references/          # review, fix-and-push, verify, batch
    └── scripts/             # review-queue, setup-review-worktree, push-review
```

The contribution bar these enforce is summarised in [`AGENTS.md`](../../AGENTS.md#contributing-a-skill).

## What goes here

Add any other repo-authoring helper skills here too — validators, analyzers, generators.
Keep skills meant for end users in the plugin's `skills/` folder instead.
