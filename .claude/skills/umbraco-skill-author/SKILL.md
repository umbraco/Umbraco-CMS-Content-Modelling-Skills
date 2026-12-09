---
name: umbraco-skill-author
description: >
  A framework for authoring Umbraco skills in THIS marketplace: how to structure, scaffold, write,
  and audit a skill so it matches the house conventions. Use this whenever the user wants to start
  or build a new skill for the Umbraco marketplace, e.g. "make a new skill for X", "how should I
  structure this skill", "turn these docs into a skill", "scaffold a skill", or "get this skill
  ready to ship". Covers authoring, not evaluation: for the eval loop use `umbraco-skill-evaluator`.
  SKIP: non-skill work, and general skill-building unrelated to this Umbraco marketplace (use the
  generic skill-creator for those).
---

# Umbraco Skill Author

The shape of every skill: a **thin** SKILL.md that routes, detail in `references/`, markdown
templates in `assets/`, deterministic helpers in `scripts/`, and objective assertions in
`evals/evals.json`.

**Shape example:** [`umbraco-add-composition`](../../../plugins/content-modelling/skills/umbraco-add-composition)
is the reference skill: a steps table that routes into `references/`, the MCP-or-manual decision,
a *Used by another skill* section, and a `## Validation` section that states tier **Documented**.
When in doubt, open it and copy its shape.

## How to use this

1. **Build** — walk [`references/authoring-steps.md`](references/authoring-steps.md).
   Copy-paste skeletons are in [`templates/skill-template.md`](templates/skill-template.md).
2. **Check it applies** — the requirements docs the skill produces pass the requirements linter, and
   the change applies and reads back through the Umbraco Developer MCP on a running Umbraco 17 site
   ([Step 7](references/authoring-steps.md#step-7--verify-the-guidance-by-hand) of authoring-steps).
3. **Audit** — before shipping, self-check against
   [`references/conformance-checklist.md`](references/conformance-checklist.md).
4. **Hand off** — pass the finished skill to `umbraco-skill-evaluator` to run with-skill vs.
   baseline and prove it earns its keep, then iterate from the results.
5. **Ship** — [Step 9](references/authoring-steps.md#step-9--ship) of authoring-steps.

Steps 2 and 4 answer different questions and neither covers for the other: the linter and the MCP
read-back prove the guidance produces a **valid change that applies**, the evals grade whether
Claude **follows** it. A skill can pass one and fail the other.

## Core principles (what the checklist enforces)

- **Thin SKILL.md.** It routes; it doesn't teach everything. Push detail, per-approach steps, and
  `if/else`-style branching into `references/` or `assets/`, in separate files, not inline. A router
  only works if the agent follows it, so SKILL.md must tell the agent to open the reference and
  start from its asset **before writing code**. Weaker models otherwise read SKILL.md alone and
  never see the traps the references cover. Adding that one line took Haiku from 56% to 100% on
  `umbraco-templating`'s evals (in the sibling Implementation Skills repo).
- **Docs are the source of truth, but verify them.** Don't reproduce Umbraco behaviour from memory;
  link the docs and tell the agent to fetch them first. The docs also carry claims that don't hold
  on the pinned version. When the source, a running site or the MCP disproves one, record it in the
  reference's *Docs corrections* table. Never forward a claim you haven't checked.
- **`.md` doc links.** Fetch-me doc links point at the `.md` page (e.g. `.../composing.md`), or name
  a sibling skill instead of raw docs — the `.md` endpoint is what the agent can actually fetch as
  source, and pointing at a sibling skill keeps discovery progressive (lazy-loading) rather than
  dumping everything up front.
- **Name other skills; never link them.** Write the name in backticks (`umbraco-security`), not a
  `../umbraco-security/...` link. To send the agent to one of that skill's reference files, give
  its path from that skill's root: `umbraco-security` → `references/cors.md`. Skills are installed on their own, in whatever folder the user's
  agent uses, so a path into another skill's folder can lead nowhere; the agent finds a skill by its
  name. Links within the skill are fine.
- **Don't duplicate.** A doc link in a reference file isn't repeated in SKILL.md — a fact stated in
  two places drifts out of sync, and the copy the agent reads is then a coin toss.
- **Prefer a script over prose for deterministic work.** If a step is a fixed, repeatable operation
  (scaffolding, validation, a lint check), bundle it in `scripts/` and point at it, rather than
  asking the agent to re-derive it every run. This is also what lets the conformance checklist be
  enforced by a deterministic CI check on the PR, not just a self-audit.
- **Build honesty.** Never claim a verified build, or a check against the source or docs, that you didn't run.
- **Right place.** Published content-modelling skills → `plugins/content-modelling/skills/`;
  authoring tooling → `.claude/skills/`. Build-out and delivery skills (templates, views,
  controllers) belong in the sibling Umbraco CMS Implementation Skills repo, not here.
