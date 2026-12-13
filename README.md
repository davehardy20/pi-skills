# pi-skills

Local Pi skills package for Dave's workflow.

## Skills

### Engineering

- `code-review` — reviews changes on independent Standards and Seeds-backed
  Intent axes, then returns actionable findings directly to the parent agent
  without writing review outcomes back to Seeds.
- `pr-review-comment` — reads feedback from the configured reviewer using
  `~/.pi/agent/pr-review-policy.json`, checks all unresolved threads, implements
  authorized required fixes, and reports validation and fixed-thread resolution.
- `crap4ts` — CRAP metric (originally Change Risk Analysis and Prediction,
  later reframed as Change Risk Anti-Patterns;
  `CC² × (1 − coverage)³ + CC`) for JavaScript/TypeScript: runs the target
  project's Istanbul coverage, extracts cyclomatic complexity via the
  TypeScript compiler API, and reports the worst functions first with a
  `--fail-over` quality-gate exit code. Lineage: crap4j → crap4clj →
  crap4go → crap4java → crap4ts.
- `email-archive` — searches Dave's digest archive (Hermes HTTP API on the
  LAN) with FTS5 for CVEs, actors, tools, and keywords across the talkback,
  hn-security, sec-ai-news, github-trending, vuln-watch, ai-sec-research,
  and threat-intel digests; read-only over HTTP.
- `opsec-framework-doc` — creates structured OpSec procedure documents from
  notes, research, existing Markdown, and script-heavy procedures, with
  archive/history safety and TypeScript document-management helpers.
- `pi-kev-oracle` — consults the local Pi-Kev decision model (self-hosted,
  :8012) for typed probabilistic judgments: noul yes/no, one-of-a-set
  choices, ordered scores. Fail-closed endpoint resolution; hosted Jev is an
  explicit opt-in. Procedure detail in its `REFERENCE.md`.
- `pr` — drafts or improves PR descriptions with Summary, Evidence, and
  Merge Danger sections. Writing aid only: no new gate or PR automation;
  visuals are optional and existing review/publication rules still apply.
- `retro` — manual-only, read-only coding-session retrospectives. Loads
  `writing-for-agents`, reports evidence-backed environment improvements,
  and offers approved follow-ups through Seeds without automatic mutations.
- `post-merge` — runs PR post-merge closeout for Pi/Seeds repos, including
  merge verification, local branch updates, Seeds follow-up handling, and
  cleanup reporting.
- `seeds-architecture-review` — adapts architecture deepening reviews into a Seeds-native workflow with:
  - local supplemental guides for language, deepening, HTML reports, and interface design;
  - optional `ask_user` checkpoints;
  - candidate-specific Seeds plans;
  - validation, review, and PR-first closeout;
  - post-outcome Mulch only when justified.
- `seeds-issue-audit` — audits open Seeds issues using verified completion
  evidence, reports uncertainty by default, and requires explicit authorization
  before closing high-confidence findings.
- `thermo-nuclear-code-quality-review` — runs an intentionally strict
  maintainability review for abstraction quality, file sprawl, spaghetti
  branching, and missed simplification opportunities.
- `typesafe-ai` — vendored verbatim from the upstream TypeSafe AI skills
  package (MIT): build software with small units of AI intelligence (System
  One models, including Jev) used like programming primitives. The live
  TypeSafe docs remain the source of truth.

### Productivity

- `teach` — builds stateful learning workspaces with missions, trusted
  resources, short HTML lessons, references, and learning records.
- `writing-for-agents` — reference for agent-facing skills, steering files,
  and documents, with Pi-native skill mechanics. Used by `retro`; the existing
  `writing-great-skills` reference remains unchanged.
- `writing-great-skills` — explains the vocabulary and principles for writing
  predictable, maintainable Pi skills.

### Writing

- `humanizer` — removes common AI-writing patterns while preserving meaning,
  tone, and voice.

## Attribution

`pr`, `retro`, and `writing-for-agents` are adapted from Matt Pocock's
MIT-licensed [Skills For Real Engineers](https://github.com/mattpocock/skills).
Each includes an `ATTRIBUTION.md` with the upstream MIT notice. `pr` also
preserves Dex Horthy / Humanlayer's `show-me` credits in its `CREDITS.md`.

`seeds-architecture-review` is inspired by
[Matt Pocock's Skills For Real Engineers](https://github.com/mattpocock/skills),
especially his `improve-codebase-architecture` and `grill-with-docs` skills.
This package adapts those ideas into Dave's Seeds-first Pi workflow and does not
vendor or depend on the original skills.

`teach` is adapted from Matt Pocock's MIT-licensed `teach` skill in
[Skills For Real Engineers](https://github.com/mattpocock/skills). This package
preserves the stateful teaching workspace model and adapts it for Pi workflows.

`writing-great-skills` is adapted from Matt Pocock's MIT-licensed
`writing-great-skills` skill in
[Skills For Real Engineers](https://github.com/mattpocock/skills). This package
keeps the skill name and its disclosed glossary reference. See
`skills/productivity/writing-great-skills/ATTRIBUTION.md` for the bundled MIT
notice.

`code-review` is adapted from Matt Pocock's MIT-licensed `code-review` skill
in [Skills For Real Engineers](https://github.com/mattpocock/skills). It replaces
the generic spec axis with read-only Seeds-backed Intent review and preserves
the upstream MIT notice in `skills/engineering/code-review/ATTRIBUTION.md`.

`seeds-issue-audit` is adapted from Jaymin West's MIT-licensed
`seeds-issue-audit` skill. It replaces raw tracker/Git commands with Pi safe
wrappers and preserves the upstream MIT notice in
`skills/engineering/seeds-issue-audit/ATTRIBUTION.md`.

`humanizer` is based on
[Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing),
maintained by WikiProject AI Cleanup.

`humanizer` and `thermo-nuclear-code-quality-review` were ported from Dave's
local `~/.pi/agent/skills/` directory into this package so `pi install
/Users/dave/tools/pi-skills` can manage them together.

`crap4ts` independently implements the CRAP formula developed by Alberto
Savoia and Bob Evans for crap4j, modeled on Robert C. Martin's later
language-specific ports (`crap4clj`, `crap4go`, and `crap4java`). See
`skills/engineering/crap4ts/ATTRIBUTION.md` for the full lineage and formula
source.

`typesafe-ai` is vendored verbatim from the upstream MIT-licensed
`typesafe-ai/skills` repository; only its local metadata block is original.
Upstream remains the source of truth and should be re-vendored rather than
forked.

`opsec-framework-doc` was ported from Dave's OpenCode skill in
`~/Desktop/opsec-framework-doc`. The Pi port preserves the template, sample
script references, and workflow behavior while splitting long guidance into
progressive-disclosure references.

## Install locally

From any Pi session:

```bash
pi install /Users/dave/tools/pi-skills
```

Or load temporarily for one run:

```bash
pi -e /Users/dave/tools/pi-skills
```

Pi discovers skills through the package manifest:

```json
{
  "pi": {
    "skills": ["./skills"]
  }
}
```

## Use

Invoke directly:

```text
/skill:seeds-architecture-review review the checkout flow architecture
```

```text
/skill:code-review review this branch against its active Seeds issue
```

```text
/skill:teach help me learn Rust for building internal CLIs
```

```text
/skill:writing-great-skills help me review this skill's information hierarchy
```

```text
/skill:pr draft this branch's PR description from its diff and validation results
```

```text
/skill:retro review this coding session for environment improvements
```

```text
/skill:writing-for-agents review this AGENTS.md for clear context pointers
```

```text
/skill:post-merge PR 123 was merged; close out the Seeds work
```

```text
/skill:pr-review-comment PR 120 has review feedback; read it and implement required fixes
```

```text
/skill:opsec-framework-doc create an OpSec guide from these engagement notes
```

```text
/skill:crap4ts run a CRAP report on src/ and pick the riskiest function
```

Or ask naturally for skill-covered work. `seeds-architecture-review` is intended for repository work
where an agent should inspect Seeds, produce candidate reports, use decision checkpoints, create a
candidate-specific Seeds plan, and open a PR before treating implementation as complete.

## Expected target-repo mutations

The package skills are conservative about writes:

- `pr` returns a draft body only; the caller owns any PR creation/update and
  existing publication gates. `retro` returns recommendations only; changes
  to code, trackers, global instructions, or Mulch need a separate approved workflow.
- `code-review` reads Seeds and repository evidence but never mutates them; its
  findings return to the parent agent, which owns remediation and validation.

- `seeds-architecture-review` does not edit implementation code during exploration/reporting;
  `CONTEXT.md` is glossary-only, ADRs are offered only for durable trade-offs, Seeds becomes the
  execution state after candidate selection, and PR-first closeout applies.
- `opsec-framework-doc` may create or update Markdown documentation, copy originals into
  timestamped `archive/` paths before merge/overwrite/amend operations, extract code blocks into
  documented script files, and update Document History. It treats bundled sample scripts as
  reference assets and defaults to syntax/static validation rather than execution.
- Mulch is recorded only after a validated successful outcome.
- Repository implementation work should happen on a feature branch with PR-first closeout when the
  repository supports it.

## Validation

This package has no runtime dependencies. Basic local checks:

```bash
npm run validate:skills
npm test
npm run typecheck
```

`validate:skills` parses `package.json`, checks skill frontmatter names/descriptions, enforces
unique skill names, and verifies local Markdown links. The TypeScript helper tests use Vitest.

Pi safe-runner equivalents:

- `run_vitest test/opsec-document-manager.test.ts`;
- `run_typecheck` with `tsconfig.json`;
- `run_biome src test skills/engineering/opsec-framework-doc/scripts/document-manager.ts`.

Mutation gate (Stryker, scoped via `stryker.config.json`):

```bash
npm run mutation
```

Reports land in `reports/mutation/` (gitignored); the run exits non-zero if
the mutation score drops below the `thresholds.break` floor set in
`stryker.config.json` — read the current value there rather than here, so
this README cannot drift from the config.

## CI

Pull requests run `.github/workflows/pr-checks-node.yml` ("PR checks /
Node"): capability detection, install, typecheck, tests, `validate:skills`,
plus an advisory secret scan. The dependency audit runs after installation,
using the generated local lockfile,
and blocks high or critical advisories. This package retains its documented
untracked-lock policy; exact tested Stryker/Vitest versions and narrow patched
transitive overrides are in `package.json`. The host maintenance report queues
reviewed updates rather than enabling lockfile-based proposal automation here.
The "Typecheck and test" check is required on `main` via the repository ruleset.
