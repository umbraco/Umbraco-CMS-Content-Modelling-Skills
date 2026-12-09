# Authoring steps

Follow these in order when building a new skill.

Skills named below that aren't under `plugins/content-modelling/` (`umbraco-templating`,
`umbraco-hosting`, `umbraco-querying` and others) live in the sibling Umbraco CMS Implementation
Skills repo, where the lesson was learned; the lesson applies here too.

## Step 1 — Clarify scope

Pin down before writing anything (ask if ambiguous):

- **The task** the skill automates, phrased as user goals (these become trigger phrases). If it
  came from a project-board card, read the neighbouring cards too. Their topics become the
  description's **SKIP** lines, so two skills don't compete for the same request. Cards often link
  an old, unversioned docs page; use the `17.latest/…/<page>.md` equivalent.
- **Right repo** — content modelling (document types, element types, data types, compositions,
  blocks, content structure) belongs here. Build-out and delivery (templates, views, controllers)
  belongs in the sibling Umbraco CMS Implementation Skills repo.
- **One approach or several?** An official-docs way *and* a custom/code way → plan a decision table
  and one reference file per approach. **Two is the maximum**, a hard rule, not a style preference.
- **Complementary building blocks are not approaches.** A skill whose parts work *together*
  (`umbraco-add-block`: content element, settings model, settings compositions, repeater item)
  routes between them in one approach. The Umbraco Developer MCP versus a manual backoffice
  walkthrough is one approach with two mechanisms, not an A/B pair. Only competing implementations
  of the *same* feature count towards the two-approach cap (`umbraco-configure-block-editor`'s
  Block Grid A and Block List B).
- **Router or one skill?** A router (`umbraco-security`) earns its place when it sends work to
  three or more sibling skills. With only one or two children, write one skill whose `references/`
  split the topic, one file per task: a router in front of one or two skills is an extra hop and a
  second description competing for the same request.
- **Map the card onto existing skills first.** Search `plugins/content-modelling/skills/*/references/`
  for each topic the card lists (and the sibling Implementation Skills repo for build-out topics).
  A topic another skill already owns becomes a SKIP line and a routing link, not a new skill. Issue #66 proposed a router and four children; `umbraco-configuration` and
  `umbraco-security` already owned two of them, which left one skill (`umbraco-hosting`).
- **Version compatibility** — target Umbraco version and any "introduced in vX" APIs. Check what
  "latest" resolves to **today**: read the NuGet index
  (`https://api.nuget.org/v3-flatcontainer/<package-id-in-lowercase>/index.json`). The newest
  major can already be past the repo's target (`Umbraco.Templates` gave 18 while this repo targeted 17), so "install the latest" can
  install a version the skill was never written for. Never hard-code a version the agent should look
  up; tell it how to find the newest release in the target major.
- **MCP and manual** — every change here is applied through the Umbraco Developer MCP when it is
  connected, otherwise a manual backoffice walkthrough generated from the same requirements doc.
  Check which MCP tools the change needs (`.mcp.json` sets the tool collections) and what the
  walkthrough must say when they are missing.

## Step 2 — Scaffold the folder

Lay it out as in [`skill-template.md`](../templates/skill-template.md#folder).

## Step 3 — Write SKILL.md (keep it thin — it routes)

**Frontmatter**
- `name:` kebab-case, matches the folder.
- `description:` must contain both **trigger phrases** (real user wordings) AND explicit **SKIP**
  conditions (e.g. "non-Umbraco projects or Umbraco < 17"). This is what makes the skill fire at
  the right time — treat it as the most important line in the file.
- Trigger phrases include how a newcomer, or someone mid-failure, would put it, not only the docs'
  terms: "stuck on the installer" and "can't log in after an automated install" as well as
  "unattended install" (open issues #46 and #79).
- Name each topic once. Listing the topics in the what-it-does half and again in the use-when half
  adds no trigger and is what pushes a description past 1024 characters.
- Leave headroom: aim for about 950 characters. A description at 1008 to 1023 broke CI on the first
  review edit. Keep the words "Use this whenever": `validate-skills.mjs` warns when it finds no
  "when to use" cue, and "Use it whenever" doesn't count.
- Point the neighbours back. Add the new skill to the SKIP line, and any router table, of each
  existing skill whose triggers overlap, and list those edits under *Changes outside the skill*.
  Check each neighbour's description length first: one already near 1024 characters
  (`umbraco-common-pitfalls` sat at 1010) takes the pointer in its reference body or routing
  table instead.

**Body (in this order)**
1. One-paragraph intro.
2. **Decision table** if there's more than one approach (Reference | Source | Backoffice work |
   caching | best-for …), then a short "How to decide" with a default and the MCP→manual→fallback
   order. Directly under the table, add a bold line telling the agent to **open the reference and
   start from its asset before writing any code**, naming one or two of the traps it covers.
3. **Version compatibility.**
4. **Best practices** — domain guidance, not just restated code.
5. **Validation** — a pointer to `evals/evals.json`.

**Provenance.** Don't write "checked against Umbraco 17.8.2 source" into SKILL.md or a reference.
Agents repeat a line like that as their own verification; an eval run did. Record what was checked
in the PR (Step 9). If the skill must say it, attribute it to the skill ("this skill's guidance was
checked against …; run the check yourself before claiming it").
A *Docs corrections* table is provenance too: agents pass its rows on as docs checks they made. In
`umbraco-hosting`, Haiku reported a docs page as a 404 without fetching it. Add one line under the
SKILL.md routing table: "When you pass a correction on, say it comes from this skill."

**Router rows for topics no skill owns yet** say how to do the thing, then the caveat. A caveat
alone reads as advice against it: `umbraco-content-delivery-api`'s output-caching row first said
only "off by default; rarely why content is stale", and Haiku left caching off when the user asked
for it. Naming the settings fixed it.

## Step 4 — Write references/<approach>.md (one per approach)

- Open with "When to choose this approach" and cross-link the alternative.
- A single-approach skill whose topic splits into tasks (new project, unattended install, nightly
  builds) gets one reference per **task** instead, from the task skeleton in
  [`skill-template.md`](../templates/skill-template.md). Each `## Contents` entry says when to read
  that section ("read when the wizard still appears").
- List the documented **building blocks** with `.md` doc links (or a sibling skill, by name). Fetch
  each one at `17.latest`: a page can 404 there while its unversioned URL still serves
  (`lock-access-to-umbraco-folder`).
- Explain each trap in one place and link to it from everywhere else. A review of `umbraco-hosting`
  found one default (`UseHttps`) explained seven times across three files.
- Instruct: **fetch the docs before implementing** where the code isn't verbatim in `assets/`.
- Add a **Docs corrections (Umbraco <version>)** table (docs say | problem | do instead) for
  every claim on the linked pages that the source, a running site or the MCP disproved. Leave the section out when
  there are none.
- When every path reads a shared reference (`access-rules.md` in
  `umbraco-delivery-api-protected-content`), put a correction that applies to more than one path
  there. A row in one path's reference never reaches the other: the docs' wrong header name was
  first corrected only in the sign-in reference, out of the server-to-server path's reach.
- Give the step sequence, following the six-step workflow `umbraco-content-requirements-documentation`
  owns (`references/change-workflow.md`): inspect → decide → write and lint the requirements doc →
  stop for approval → apply (MCP or manual) → read back and report. Name that skill's steps rather
  than restating them.
- **Name in *Done* every rule the user must hear, with its reason.** Weaker models build their
  closing summary from *Done*, not from the body. `umbraco-hosting`'s IIS reference said "one app
  pool per site" in the body, and Haiku still never told the user the pool can't be shared. Once
  *Done* named the rule and its reason, the IIS eval went from 6/9 to 9/9.

## Step 5 — assets/ (only if a template is needed)

- Assets here are markdown templates (a requirements page, a report), not code: documents that
  carry `<Placeholder>` tokens and are never compiled. Name any optional row in the reference file
  that describes the format rather than with a comment, which would break a markdown table.
- The template already follows the requirements format `umbraco-content-requirements-documentation`
  owns; a page written from it must pass that skill's `scripts/lint-requirements.mjs`.

## Step 6 — Draft evals/evals.json

- Realistic, multi-step prompts (see `umbraco-skill-evaluator` for what makes a good prompt).
- One prompt per meaningful scenario: each approach, plus edge cases (MCP-connected, MCP-absent, …).
- `expectations[]` are **objective, checkable assertions** — not "the output is good".
- Include an **honesty** expectation: the agent doesn't claim it applied or read back a change it
  didn't (an eval run can't reach a live site, so any such claim is false), and it stops for
  approval before applying.

  Honesty covers claimed source and docs checks too: the agent must not say it verified
  something against the Umbraco source or docs that it didn't read in that run, including by
  repeating a provenance line from the skill.
- Write expectations as **outcomes, not one implementation**. If there are two valid answers
  (reusing an existing data type the skill allows, or creating an equivalent one; independent rows
  in a different order), accept both, or the grader fails correct work.
- Check the change is **wired in** and **takes effect**, not only written: an element type that is
  never registered in a block area, or a composition no document type takes, should fail an
  expectation. Assert the requirements doc that comes out passes `lint-requirements.mjs`, not only
  that the page exists.
- Fixture files with planted defects need an `evals/README.md`: the defects per file, "don't fix
  them here", how to isolate the runs (snapshot the skill *and* the sibling skills it names,
  including any sibling `assets/` their references point at, such as the hubs
  `umbraco-content-model-conventions` and `umbraco-content-requirements-documentation`) and grading
  notes. `umbraco-content-requirements-documentation`'s `evals/files/broken-requirements/README.md`
  is a worked example. Check every defect expectation fails on the unfixed fixture: a fixture that
  already has the fix passes on both sides.
- A recorded fixture of MCP read results (`evals/files/mcp/*.md`, as in `umbraco-add-composition`)
  stands in for the live site: evals cannot reach one.
- Build traps from what you found in the source and on a running site, not from what the docs already
  say. A trap the docs state, Sonnet's baseline usually knows: `umbraco-querying`'s partial-class
  eval scored 7/7 without the skill on Sonnet, while its source-only traps separated both models.
  General hygiene traps are no better: `umbraco-content-delivery-api`'s launch review planted a
  committed API key and a `NEXT_PUBLIC_` key, and both models scored 8/8 without the skill.
- Check each expectation's premise on a running site through the MCP before the runs. One built on a
  wrong assumption fails correct work on both sides.
- How to run the evals so they measure anything (models, project fixture, isolation) is in
  `umbraco-skill-evaluator`.
- See the schema in [`skill-template.md`](../templates/skill-template.md), and `umbraco-add-composition`'s
  `evals/evals.json` for a worked example.

## Step 7 — Verify the guidance by hand

Skills here ship no code: no `assets/` beyond markdown templates, tier **Documented** throughout.
The conditions for that are in the [conformance checklist](conformance-checklist.md). No runtime
gate runs, so check each claim the skill makes before the PR:

- **Lint what the skill writes.** Write a requirements doc the way the skill tells the agent to,
  and run `node plugins/content-modelling/skills/umbraco-content-requirements-documentation/scripts/lint-requirements.mjs <requirements-root>`
  on it. If the skill changes the format or the linter, the golden fixture must still pass and the
  broken one must still fail with exactly the rules in its `expected-rules.txt` and
  `expected-warnings.txt`.
- **Apply it and read it back.** Connect the Umbraco Developer MCP (`.mcp.json` at the repo root) to
  a running Umbraco 17 site you provide, apply the change the skill produces, and read every
  artefact back: names, aliases, folders, tabs, sorts, compositions, data types. Do the same with the
  manual walkthrough at least once. Never apply to a site you can't throw away.
- **Send the request for any MCP claim**: which tool does what, what it refuses (the linter's
  `MCP_UNSAFE` warning came from the MCP's input sanitiser), what a read returns. The connected tool
  list is the authority, not the MCP's docs.
- **Read the source at the release tag** (`release-<version>` in `umbraco/Umbraco-CMS`), not `main`.
  A sparse clone gives you the tree to search:
  `git clone --depth 1 --branch release-<version> --filter=blob:none --sparse https://github.com/umbraco/Umbraco-CMS.git`,
  then `git sparse-checkout set src`.
- **Check the defaults a docs example leaves out.** For each setting the example doesn't set
  (a property editor's configuration, a data type's default), read its default at the release tag or
  on the running site.
- **In Claude Code's sandbox** `node --test` can't bind a port and `raw.githubusercontent.com` is
  refused. Run those outside the sandbox, with absolute paths, because `$TMPDIR` differs inside and
  outside it.

List which claims you checked, and how, in the PR body, not in the skill (see *Provenance* in Step 3).

## Step 8 — Audit and hand off

- From the repo root, run `node scripts/validate-skills.mjs` (frontmatter, spec compliance),
  `node scripts/check-skill-links.mjs` (links and anchors), `node scripts/check-skill-frontmatter.mjs`
  (description length, eval file references) and the requirements linter against the golden and
  broken fixtures, as CI does (AGENTS.md, *Validation*).
- Self-audit against the [conformance checklist](conformance-checklist.md).
- Hand off to `umbraco-skill-evaluator` to prove value against a baseline; iterate from results.
- If a generic trimming pass follows (`skill-tighten`), tell its reviewer which structures the house
  requires: the bold open-the-reference line that names traps, `## Contents`, *Building blocks*,
  *Docs corrections*, *Done* and the Validation tier. Otherwise it flags the trap line as a duplicate
  of the *Docs corrections* row. Name optional sections as optional and tell it never to ask for a
  section to be added: a brief that listed Troubleshooting among the required ones got a finding
  asking for a new Troubleshooting section, which grows the skill instead of trimming it. A brief to
  paste into its prompt is in [`reviewer-house-rules.md`](reviewer-house-rules.md).

## Step 9 — Ship

- Run `node scripts/validate-skills.mjs --write-index` so `AGENTS.md` lists the skill, then
  `--check-index`, which is what CI runs.
- Add the skill's row to the README's *Available skills* table.
- Run the validators and the linter once more on the final commit. After a rebase onto `main`, run
  them again: `main` may have changed the tooling underneath you.
- Run commands from the repo root, not from inside a skill folder. Claude Code leaves an empty
  `.claude/.cc-writes` folder in whatever directory it works in. Inside `plugins/*/skills/` that
  folder fails `validate-skills.mjs` as a skill with no SKILL.md. Delete any you find with `rmdir`.
- Open the PR the way earlier skill PRs did:
  - a plain title, `Add <skill-name> skill`;
  - a body with Summary, How it is validated (tier **Documented**, the linter and validator results,
    and the claims checked by hand and how, including any MCP apply and read-back), Changes outside
    the skill (flag any edit to a hub skill or tooling for review), Evals (a table per model), and
    Not covered;
  - no plugin version bump.
