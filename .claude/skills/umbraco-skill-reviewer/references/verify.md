# Stage 3 — Verify

Run these from the PR worktree's root after your fixes (and after merging `main`, if you did); `scripts/`
below is the repo's, not this skill's. Report each as
run and passed, run and failed (with the output), or not run (and why). Never in between.

## Always

```bash
node scripts/validate-skills.mjs --check-index     # run --write-index first if the index is stale
node scripts/check-skill-links.mjs                 # relative links and #anchors under plugins/
node scripts/check-skill-frontmatter.mjs
node --test scripts/*.test.mjs .claude/skills/*/*/*.test.mjs
```

Then the requirements linter, exactly as `.github/workflows/validate-skills.yml` runs it: the golden
fixture must pass, and the broken fixtures must fail with exactly the rules in their
`expected-rules.txt` and `expected-warnings.txt` (AGENTS.md, *Validation*).

- **Run it in your fresh worktree; don't rely on the author's pass.**
- **Prove the linter can fail when it matters**: if the PR changed a lint rule or a fixture, break
  the golden fixture once in a scratch copy, see the rule fire, and revert. Otherwise the author's
  "shown to fail" claim stands.

## Apply and read back, when the skill's claims need a running site

If the PR changes what the skill tells the agent to apply (an MCP tool, a field it sets, the order
of a changeset), and a contributor-provided Umbraco 17 site is available, apply a requirements doc
the skill produces through the Umbraco Developer MCP (`.mcp.json`) and read every artefact back.

- Use a **throwaway** site, never one with content someone needs.
- A step the MCP refuses, or a read-back that differs from the requirements doc, is a finding even
  when the eval passed: evals run against a recorded fixture, not the live server.
- If no site is available, say so in the summary: the apply step was not run.

## When to run evals

Only when something is off. The red flags:

- the PR reports no eval results, or leaves a model out (a benchmark that records its model as
  `<model-name>` counts as leaving it out);
- with-skill scores below 100%, or the baseline matches or beats it;
- your fixes changed what the skill **teaches** (advice, a template, an asset), not just wording;
- you changed `evals.json` expectations or fixtures;
- the PR description's eval claims don't match the files (an expectation it mentions doesn't exist,
  a tier it claims isn't true).

Otherwise the author's reported results stand, and the summary says you didn't re-run them. A
baseline that ties with-skill on a strong model (common on Sonnet) isn't a reason to re-run
with-skill, since that can't change the tie: note it for the human as an eval that may not
discriminate.

When you do run them, keep it cheap: with `umbraco-skill-evaluator`, run **with-skill only**, on the
evals your change touches, Haiku first (weak models expose a router that isn't followed). Run
baselines only if the PR has none, which doubles the runs on a first review. Use `evals.json` as it
is: don't stop to ask about the prompts, as the evaluator's step 1 suggests, since reviews run on
their own. With no baseline, ignore the benchmark's delta: it compares against nothing.

- **Which evals a change touches.** An eval whose expectations or fixture you changed; every eval a
  changed reference or asset is used in; and **every** eval when you changed what `SKILL.md`
  teaches or routes to. Adding only the "open the reference and start from its asset" line isn't a
  teaching change: it makes the agent read more, not differently, so on its own it doesn't call for
  evals the PR already reports as passing.
- **Skip should-not-trigger evals** (a prompt the skill should *not* handle): a with-skill run loads
  the skill by force, so it can't test triggering. Say you skipped them and why.
- **Follow the skill's own `evals/README.md`** when it has one, for the fixture, the run prompt and
  the grading artefacts, and the expectations name them. With no README, each run writes its reply
  to `outputs/answer.md` and its requirements doc under `outputs/` at the path the prompt names, and
  is graded from those and `lint.txt`.
- **What each run must be told:**
  - the snapshot's `references/` and `assets/` are part of the skill (a run told only "don't read
    anything else" decided they were off limits and answered from memory);
  - its answer and transcript files are **required inputs for grading**, not optional reports
    (subagents are told not to write report files, and some skipped them and still said "done"); use
    the file names the skill's README gives, exactly;
  - what it must not read: the skill's `evals/` (snapshot the skill without it, but give the run
    the `evals/files/` the eval names as input) and the Umbraco source.
- **Keep the eval workspace in your scratchpad**, never in the repo or the worktree, even if the
  skill's README says to put it at the repo root.
- **An interrupted run counts as not run.** Don't grade partial output; start it again or report it
  as not run.
- **Give each grader the exact path to write `grading.json` to.** Without it, graders have saved it in
  the eval's folder instead of the run's.
- **Check every `grading.json` before you believe it**: it parses (a grader has written invalid
  JSON), the number of graded expectations equals the number in `evals.json`, the texts match, and
  the summary matches the individual verdicts (graders have reported 9/9 over ten passes, and saved
  the file one folder too high). Check anything the grader couldn't (a file left unchanged, for example)
  yourself, with a diff.
- **A single failed expectation is not yet a regression.** Read the run, then:
  - **your harness caused it**: fix the harness and re-run;
  - **the skill has a real gap**: fix the skill and re-run that eval;
  - **noise**: re-run that eval once and compare with the PR's reported results;
  - **the expectation is stricter than the behaviour** (it fails the same way twice, for a reason
    unrelated to your changes): leave it for the human, with the evidence. If your own fix made it
    fail (for example, new advice the expectation didn't allow for), correct the expectation and
    re-grade the same run.

  Grade every re-run the same way as the first (a Haiku grader) and report both runs. A weak model
  that keeps skipping an explanation step the skill already asks for is worth reporting, not
  re-running.

## Traps

- **zsh isn't bash.** It doesn't split unquoted variables (`${opt:+--flag $opt}` arrives as one
  argument, and `for a in "x 1"; do set -- $a` doesn't split either), and `echo =====` fails (`=` expansion). Write anything with loops
  or argument lists as a `bash` script, with arguments in arrays.
- **One site, one reviewer.** `.mcp.json` points at one `UMBRACO_BASE_URL`; parallel reviewers
  applying changes to the same site overwrite each other's read-backs. Give each its own site, or
  apply one PR at a time.
- **Never trust a read-back you didn't see.** Confirm the MCP answered from the site you meant
  (its base URL) before reporting an apply as run.
- **"No such X" after an exception you caused** is your harness, not the PR: a usage error, a wrong
  path, an argument split wrong. Rule that out before you report a finding.
