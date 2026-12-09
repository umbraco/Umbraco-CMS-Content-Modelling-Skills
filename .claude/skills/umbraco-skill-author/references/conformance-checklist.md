# Conformance checklist (self-audit)

Run this on the skill you're building before you ship it. Check each item against the actual files;
fix anything that fails. A skill is ready only when every applicable item passes.

**Placement & naming**
- [ ] Folder is kebab-case under `plugins/content-modelling/skills/`, or in `.claude/skills/` for
  authoring tooling; a build-out or delivery skill belongs in the sibling Implementation Skills repo
- [ ] `name` in frontmatter matches the folder name exactly
- [ ] Not a router with only one or two children: that is one skill whose references split the topic
- [ ] Every topic of the card that another skill already owns is a SKIP line naming that skill, not new content

**Description (triggering)**
- [ ] `description` has concrete **trigger phrases** (real user wordings, not just "use for X")
- [ ] Trigger phrases include newcomer and symptom wordings ("stuck on the installer"), not only
  docs terms
- [ ] `description` has explicit **SKIP** conditions
- [ ] Each topic is named once, not listed in both the what-it-does and use-when halves
- [ ] Doesn't collide with an existing skill's triggers (or the overlap is intentional and noted), and
  the overlapping skills name this one in their SKIP lines or router table (or, for a neighbour
  already near 1024 characters, in its reference body)
- [ ] About 950 characters or fewer, so a review edit doesn't push it past 1024

**SKILL.md body**
- [ ] Thin/routing — doesn't inline detail or `if/else` branching that belongs in references/assets
- [ ] Tells the agent to open the reference and start from its asset **before writing code**
- [ ] Decision table + "how to decide" present when there's more than one approach
- [ ] Version compatibility stated, checked against what "latest" resolves to today. No version is
  hard-coded that the agent should look up; it is told how to find the newest in the target major
- [ ] No provenance line an agent could repeat as its own check ("checked against 17.8.2 source");
  that belongs in the PR. A skill with *Docs corrections* tells the agent to credit them to the skill
- [ ] Best-practices section is domain guidance specific to this skill, not restated code. A rule a hub
  skill owns (`umbraco-content-model-conventions`, `umbraco-content-requirements-documentation`) is
  linked with an anchor, never restated: a copy drifts, and the agent then reads whichever it finds first
- [ ] Validation section points at `evals/evals.json`
- [ ] No doc link duplicated between SKILL.md and a reference file

**references/**
- [ ] One file per approach, each with "when to choose" + cross-link to the alternative; or, in a
  single-approach skill, one file per task from the task skeleton
- [ ] All fetch-me doc links use the `.md` version (or name a sibling skill instead of raw docs)
- [ ] Other skills are named in backticks, never linked by a `../` path into their folder; a reference
  file in another skill is given by its path from that skill's root (`umbraco-security` → `references/cors.md`)
- [ ] Says "fetch the docs first" wherever it relies on Umbraco behaviour the skill doesn't state itself
- [ ] Every docs claim the source, a running site or the MCP disproved is in a *Docs corrections* table
- [ ] Every building-block link resolves at `17.latest`
- [ ] Every MCP behaviour the skill states (which tool does what, what it refuses, what a read
  returns) was seen on a running site, and every "arrived in vX" was checked at that version's tag
- [ ] Each trap is explained in one place; other mentions link to it
- [ ] A docs correction that applies to several paths sits in the reference they all read
- [ ] (routers) A row for a topic no skill owns says how to do it, not only a caveat
- [ ] Each reference's *Done* names every rule the user must hear, with its reason
- [ ] A reference over 100 lines starts with a `## Contents` index: links to its own sections, each
  saying when to read it (`- [Fallback](#fallback): read when a value is missing in this culture`), so
  the agent loads only the part it needs

**assets/ (if present)**
- [ ] Assets are markdown templates (requirements pages, reports), documents, not code. They use
  `<Placeholder>` tokens, and an optional row or line is named in the reference file that describes
  the format, because a comment inside a markdown table breaks the table
- [ ] A template follows the skill's own best-practices section, and a page written from it passes
  `lint-requirements.mjs`

**scripts/ (if present)**
- [ ] Deterministic, repeatable work lives in a script the skill points at, not re-derived in prose

**evals/**
- [ ] `evals/evals.json` present with realistic, multi-step prompts (one per meaningful scenario)
- [ ] `expectations[]` are objective/checkable, including an honesty expectation (no claimed apply or
  read-back the run didn't do; it stops for approval) that also covers claimed source and docs checks
- [ ] Expectations accept every valid answer, not one implementation, and check the change is wired in
  and takes effect: an element registered in a block area, a composition taken by its target types
- [ ] Fixture files ship with `evals/README.md` (planted defects, isolation, grading notes), and every
  defect expectation fails on the unfixed fixture
- [ ] The isolation snapshot includes every sibling skill the references name, with any `assets/`
  those skills' references point at

**Approaches**
- [ ] **At most two approaches per skill**, an *approach* being a competing implementation of the
  same feature. Complementary building blocks count as one, and so do the Umbraco Developer MCP and
  a manual backoffice walkthrough: one approach with two mechanisms, not an A/B pair.
- [ ] **Tier Documented throughout.** Skills here ship no code (no `assets/`, or markdown assets
  only), so every approach is tier **Documented**: "an eval graded the guidance; nothing ran". That
  holds only when all of these do:
  - its `## Validation` section states the tier in words ("Documented ... nothing ran"), so nobody
    assumes runtime coverage that isn't there;
  - it ships no code. An inline snippet a reference needs for context is allowed only when it is
    marked as uncompiled in `## Validation` and points at the sibling Implementation Skills repo or
    the Umbraco docs for the real thing;
  - it is validated by `evals/evals.json`, with one MCP-connected and one MCP-absent prompt when the
    skill touches the backoffice. A recorded fixture of MCP read results (`evals/files/mcp/*.md`)
    satisfies the MCP-connected prompt: evals cannot reach a live server;
  - if it writes or applies schema requirements docs, the requirements docs it produces pass
    `plugins/content-modelling/skills/umbraco-content-requirements-documentation/scripts/lint-requirements.mjs`, which CI
    runs against that skill's golden requirements and broken fixture;
  - the PR lists which claims were checked by hand and how (linted requirements docs, an MCP apply
    and read-back on a throwaway Umbraco 17 site, source at the `release-<version>` tag, defaults
    the docs example omits), as in
    [authoring-steps.md](authoring-steps.md#step-7--verify-the-guidance-by-hand).

**Before shipping**
- [ ] `node scripts/validate-skills.mjs --check-index` passes (run `--write-index` first)
- [ ] `node scripts/check-skill-links.mjs` passes — every relative link resolves, and every `#anchor` names a heading
- [ ] The requirements linter passes on the golden fixture and fails the broken fixture with exactly
  its expected rules and warnings (AGENTS.md, *Validation*)
- [ ] `node scripts/check-skill-frontmatter.mjs` passes — `name` matches the folder, only `name` and
  `description` keys, description at most 1024 characters (the Agent Skills limit; Claude Code allows
  1536), and every file an eval names exists
- [ ] The plugin README's skills table has the skill's row
- [ ] No `.claude/.cc-writes` leftovers under `plugins/*/skills/`
- [ ] Eval'd against a baseline with `umbraco-skill-evaluator`
