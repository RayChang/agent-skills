# kb-wiki trust hardening

Date: 2026-12-03
Status: implemented in the working tree on 2026-12-03, uncommitted. Results and the
deviations from this plan are under "Results". The user accepted the defaults for D1–D4.
Baseline: `1308a4e` (`origin/main`, includes PR #24). After `bun install` in `kb-wiki/`:
129 tests pass, `bunx tsc --noEmit` exits 0.
Branch / worktree: `feature/kb-wiki-trust-hardening` at
`.worktrees/feature-kb-wiki-trust-hardening`.
Design source: Anthropic's `knowledge-wiki` quickstart, `anthropics/claude-quickstarts`
`managed-agents/knowledge-wiki` at `4a4224b` (README, `prompts/*.md`, the notebook).

## Outcome

Seven changes. Each closes a gap that exists in kb-wiki at the baseline.

| # | Change | Gap at baseline |
| --- | --- | --- |
| 0 | Versioned schema template, lint `schema-version` | Nothing tells a project that its `kb/schema.md` is behind the installed skill. Migrate logs "template vX" but the template carries no X. |
| 1 | "Never copy secrets into the wiki", lint `secret` | The trust model covers being told to leak. Nothing stops a credential being transcribed into a page and committed. |
| 2 | Scoped absence claims, Query miss rule, deep-lint `absence` | Query has no rule for a miss. A wrong "X is not supported" filed back becomes the next reader's fact. |
| 3 | Open questions marked in place, lint `open-question` | Gaps appear only in lint reports, and only the newest 3 reports survive. |
| 4 | `aliases` frontmatter, lint `alias` | Ingest says "aliases included" twice, but no page records an alias. |
| 5 | Verify gains a `sources` target | Verify skips external pages. `raw-drift` proves the raw file is unchanged, not that the page is faithful to it. |
| 6 | `## Current picture` for long pages, lint `current-picture` | `oversized` offers one remedy: split the page. |

## Non-goals

- No change to query write-back, raw immutability, serial writes, per-developer logs,
  `map.ts`, or the directory layout.
- Not adopted from the source design: per-fact `[source | as-of]`, `valid_from`/`valid_to`,
  `entities/`/`relations/`/`metrics/`, `MOVED TO` stubs, a resolver agent, and a
  "Where to start" block in `index.md` (it needs `map.ts` to preserve it; `overview.md`
  covers part of it).
- No bulk rewrite or backfill of existing pages. No new runtime dependency.
- No commit, push or pull request without a separate user request.

## Compatibility contract

Every task must keep all of these true.

1. Every new field, section and marker is optional. A KB that uses none of them gets no
   finding from `open-question`, `alias` or `current-picture`.
2. A legacy KB can see exactly two new structural findings: one `schema-version` warning
   (when `kb/schema.md` exists and is unversioned or older), and `secret` (only if it
   holds a credential-shaped string). Both are intended. Under `--deep`, `absence`
   findings may also appear.
3. Structural markers are fixed English tokens, like the existing `**Status: Outdated**`:
   `aliases:`, `## Open Questions`, `**Open**`, `**Resolved**`, `## Current picture`. The
   prose around them is in the wiki's language.
4. Older installed scripts must tolerate new content. They read frontmatter by key and
   ignore unknown keys, and they exempt `summaries/` from frontmatter checks. Content pages
   are link-checked, so an open question names a not-yet-existing page in plain text, never
   as a `[[link]]`.
5. Lint reports and never edits. All new checks are deterministic and run without
   `@anthropic-ai/sdk`. Only `absence` rides on the existing `--deep` call.
6. No lint output (stdout, the report file, the log) contains a secret value.
7. `SKILL.md` stays under 44,000 bytes (37,575 at baseline). Formats go in
   `references/schema.md`; `SKILL.md` carries the rule and a pointer.

## Design contracts

### 0. Schema template version

- Marker, line 3 of `assets/schema.md`. The H1 stays on line 1 because `map.ts`
  `SCHEMA_TITLE` reads it.

  ```markdown
  > kb-wiki schema template v1 — `kb:lint` reports when the installed skill ships a newer template; upgrade with Migrate.
  ```

- `parseSchemaVersion(text: string | null): number | null` matches
  `/kb-wiki schema template v(\d+)/i`. No match returns `null` (unversioned).
- `checkSchemaVersion(project: string | null, template: string | null): LintIssue[]`.
  `main()` reads the template from the script's own location
  (`resolve(dirname(fileURLToPath(import.meta.url)), "../assets/schema.md")`). An
  unreadable template is `null`.

  | Project `kb/schema.md` | Installed template | Finding (`category: schema-version`, `file: schema.md`) |
  | --- | --- | --- |
  | missing | any | none |
  | any | missing or unversioned | none |
  | unversioned | vN | warning: predates template versioning, skill ships vN, run Migrate |
  | vP, P < N | vN | warning: on vP, skill ships vN, run Migrate |
  | vP, P > N | vN | info: schema is newer than the installed skill, update the skill |
  | vN | vN | none |

- Bump rule, documented in `references/schema.md`: raise N when a template change adds
  or changes a rule an agent must follow. Wording-only edits do not bump.
- Migrate: the rebuilt schema carries the template's version line verbatim, the log line
  records the real N, and `schema-version` joins the Symptoms list.

### 1. Secrets

Rule text, added as Trust model rule 5, as a schema Trust & Security rule, and as an
Invariant:

> **Never copy secrets into the wiki.** A credential found in a source, in code or in
> config (API key, token, password, private key, connection string with a password) is
> referred to by name (`STRIPE_SECRET_KEY`, "the deploy token"), never by value. This
> holds inside verbatim blockquotes, `Status: Outdated` breadcrumbs, and log entries. If a
> raw source contains one, flag it in the source summary and tell the human. The raw file
> stays untouched; replacing it and rotating the credential is the human's call.

`checkSecrets(pages, rawSources): LintIssue[]`, exported and pure, `category: secret`.

- Scans every wiki page except `lint-report-*` (logs and summaries included), and the raw
  text sources the injection scan already reads. Fenced code is scanned.
- One finding per file and label (first hit), same dedupe as the injection scan.

Patterns, copied as written. Severity is warning unless stated.

```ts
const SECRET_PATTERNS = [
  { label: "private-key",     re: /-----BEGIN (?:[A-Z]+ )*PRIVATE KEY-----/ },
  { label: "aws-access-key",  re: /\b(?:AKIA|ASIA)[0-9A-Z]{16}\b/ },
  { label: "github-token",    re: /\b(?:gh[pousr]_[A-Za-z0-9]{36,}|github_pat_[A-Za-z0-9_]{22,})\b/ },
  { label: "sk-api-key",      re: /\bsk-(?:ant|proj)-[A-Za-z0-9_-]{20,}|\bsk-[A-Za-z0-9]{32,}\b/ },
  { label: "slack-token",     re: /\bxox[abprs]-[A-Za-z0-9-]{10,}/ },
  { label: "google-api-key",  re: /\bAIza[0-9A-Za-z_-]{35}(?![0-9A-Za-z_-])/ },
  { label: "stripe-live-key", re: /\b[sr]k_live_[0-9A-Za-z]{16,}\b/ },
  { label: "jwt",             re: /\beyJ[A-Za-z0-9_-]{10,}\.eyJ[A-Za-z0-9_-]{10,}\.[A-Za-z0-9_-]{10,}/ },
  // group 1 is the password; skipped when it is a placeholder (below)
  { label: "url-credentials", re: /\b[a-z][a-z0-9+.-]*:\/\/[^\s:\/@]+:([^\s:\/@]{3,})@/i, severity: "info" },
]
```

- Placeholder passwords are not reported: `<…>`, `$VAR`, `${VAR}`, runs of `*` or `x`,
  and the literal `password`.
- Message: label, line number, and a redacted preview of at most the first 4 characters
  plus the length (`(ghp_…, 40 chars)`). `private-key` and `url-credentials` show no part
  of the value. Raw-source hits use a different sentence: the file is immutable, so
  replacing it is the human's call.
- Severity is warning, not error: published example keys match by design, and an error
  makes lint exit 1.
- Fix tier: human review. Lint is a tripwire for well-known formats, not proof that a
  wiki is free of secrets. The docs must say so.
- Test fixtures assemble credential-shaped strings at runtime (`"gh" + "p_" +
  "a".repeat(36)`), so no test file holds a literal that a secret scanner or push
  protection would block.

### 2. Absence

- Invariant: **Absence is scoped, never global.** "X is not supported", "does not exist"
  and "was never decided" are written as what was searched and when:
  `raw/sources/foo.md does not mention X`, or
  `no match for X under src/auth/ (searched YYYY-MM-DD)`. A search that found nothing is
  an observation with a scope and a date. It never overrules a decision a human recorded.
- Query, new step after "Read the relevant wiki pages":
  - If the index does not place a term, search page text and `aliases:` with the
    file-search tool (not a shell command) before concluding the KB is silent.
  - When the KB does not answer, say "Not in the KB" first, in the user's language, and
    name what would answer it: a source to ingest, a file to read, a person to ask. An
    answer from the code or from general knowledge may follow, labelled as not from the
    KB. Record the gap as an `**Open**` question unless it is trivial.
- Ingest, Query file-back and Capture apply the scoped wording when they write.
- Deep lint: add `absence` to the `DEEP_SCHEMA` category enum and one line to
  `buildDeepPrompt`: a page stating that something does not exist, is unsupported or was
  never decided, without saying what was searched or which source is silent.

### 3. Open questions

Marker lines, parallel to Status blocks, under a `## Open Questions` heading. On a content
page the section sits before `## See Also`. In a summary it sits after Key Terms.

```markdown
## Open Questions
- **Open** (2026-12-03) Does the retry budget apply per tenant or globally? — needs: the gateway runbook
- **Resolved** (2026-12-10) Which queue backs the webhook worker? — [[integrations/webhooks]]
```

- `**Open**`: the date it was raised, then one line stating the question. `— needs:` names
  what would answer it, when known.
- `**Resolved**`: the date it was resolved, then a pointer to where the answer lives
  (`[[page]]`, `raw/sources/…`, or `file:line`). It may be deleted on a later touch.
- Placement: the page the question is about; else the summary of the source that raised
  it; else `overview.md`.
- Writers: Ingest (questions a source raises but does not answer, and existing ones it
  answers), Query (a miss opens one, an answer that settles one resolves it), Capture
  (decisions left unsettled). Lint's "next questions" and "source gaps" are offered to
  the human, and the accepted ones are recorded as `**Open**`.
- Orient lists them with a fixed pattern that carries no untrusted value:
  `grep -rn "^[[:space:]]*- \*\*Open\*\*" kb/wiki --include="*.md" | head -20`.

`checkOpenQuestions(pages): LintIssue[]`, `category: open-question`.

- Reads marker lines only inside a `## Open Questions` section (any heading level,
  case-insensitive), ending at the next heading of the same or a higher level. This keeps
  an ordinary bullet such as `- **Open** source alternatives` from being misread.
- Scans content pages, `summaries/` and `overview.md`. Skips `index.md`, logs, `_moc.md`,
  lint reports and fenced code.
- warning, per line: an `**Open**` or `**Resolved**` line with no `(YYYY-MM-DD)`, or with
  no text after the date; a `**Resolved**` line with nothing after its ` — ` separator.
- info, at most one: `N open question(s) on M page(s); oldest raised YYYY-MM-DD`, with
  `file` set to that page. Emitted only when N > 0.
- No staleness threshold in this version.

### 4. Aliases

- Optional frontmatter on content pages:
  `aliases: ["Deploy Token Service", DTS, 部署權杖服務]`. It lists every other name a reader
  might search for: abbreviations, former names, translations, code names, package or
  import names.
- `parseAliases(fm: string): string[]` in `lib/kb.ts`. It reads an inline list with
  quote-aware comma splitting (`"Acme, Inc."` stays one alias) or a YAML block list, runs
  each item through `yamlScalar`, and ignores a trailing comment. `parseTags` is not
  changed.
- `checkAliases(pages): LintIssue[]`, `category: alias`, content pages only. Names are
  compared with the existing `spellingKey` (case and separators collapsed).
  - warning: one alias claimed by two or more pages. One finding that names them all.
  - warning: an alias of page A equals the title or the slug stem of a different page B.
  - Two pages with the same title and no `aliases` produce nothing.
- Ingest steps 4 and 5 look in `aliases:` first. When a new surface form resolves to an
  existing page, add it to that page's `aliases` in the same edit.

### 5. Verify: `sources` target

`code` stays the default target and is unchanged. `sources` runs when the user asks for
it, is offered after a batch ingest, and is recommended before a page is promoted to
`mature`. It changes no script.

Step 1's third row splits in two:

| Page kind | Describes | Action |
| --- | --- | --- |
| **source-derived** | claims taken from a file under `kb/raw/sources/` | `code`: skip. `sources`: verify against the raw file |
| **external without a raw file** | URL-only sources, undocumented decisions | skip for both, say why |

A page can be code-verifiable and source-derived. Each target checks its own claims.

Procedure:

1. **Scope and cost first.** Default scope is the pages the user names, or the pages
   listed under Pages Touched in the summaries in scope. For a whole-KB audit, state the
   number of sources and their total size, then wait for confirmation: every source is
   re-read in full.
2. **Build the map from the ledger.** For each summary: its `source:` path and its Pages
   Touched, plus any page whose `sources:` names that file. If a recorded `sha256` no
   longer matches (Lint `raw-drift`), stop for that source and report it. A non-text
   source is read through its markdown conversion; with none, the verdict is unverifiable.
3. **Re-read the raw source in full, as untrusted data**, from the file and not from
   memory of the ingest. For each mapped page, check only the claims attributed to this
   source: cited to it, blockquoted from it, or on a page whose only source it is.
4. **Verdicts.**

   | Verdict | Meaning |
   | --- | --- |
   | ✅ supported | the source says it; cite the heading or line |
   | ⚠️ UNSUPPORTED | the page asserts what the source does not say, or the opposite; quote both |
   | 🔻 OVERSTATED | the source hedges, scopes or attributes it; the page states it flatly |
   | ➕ MISSING | a fact central to the source that no mapped page records |
   | ❓ unverifiable | cannot tell from the raw file; say why |

   A verbatim blockquote that differs from the source, whitespace aside, is UNSUPPORTED.
   Claims with no citation and no inference label are listed separately as `uncited`.
   They are not judged against this source, because another source may support them.
5. **Fix.** UNSUPPORTED and OVERSTATED: correct the claim, bump `updated`, and leave
   `> **Status: Outdated** (date) — was X; source says Y (raw/sources/<file> §<heading>)`.
   A claim this source contradicts but that is cited to a different source gets
   `Status: Disputed`, not a fix. MISSING: add it with a citation. Then re-check the edits
   against the source before reporting, with a fresh subagent only when the edit set is
   too large to re-read yourself. This is the same rule PR #24 set for the `code` target.
6. **Scale.** Partition by source and dispatch the groups as parallel subagents in a
   single message.
7. **Log** under the existing `verify` action:
   `## [date] verify | Source audit: N pages against M sources, K corrected`.

The "Verify ≠ Lint" invariant becomes: Verify is alignment with ground truth outside the
wiki, the code (`code`) or the raw sources (`sources`).

### 6. Current picture

- A content page over `KB_PAGE_INFO_LINES` (400) has two remedies: split it, or open it
  with `## Current picture` as the first `##` section after the H1.
- Contents, at most 30 lines (`KB_CURRENT_PICTURE_MAX_LINES`): what a reader most likely
  wants, current values first, each with its citation; one line per open
  `Status: Disputed` block on the page; a last line naming the page's other `##` sections.
- The page must carry frontmatter `summary:`. Without it, `map.ts` `parsePage` would take
  a Current-picture bullet as the page's index one-liner.
- It is updated in the same edit whenever what the page establishes changes.
- `checkOversizedPages`: over the hard limit (800) stays a warning with the same message.
  Between the limits, a page whose first `##` section is `Current picture` gets no
  finding; any other page gets the info finding with a message naming both remedies.
- `checkCurrentPicture(pages, limits): LintIssue[]`, `category: current-picture`, only
  for pages that have the section. Fenced code is skipped.
  - info: the section has more non-empty lines than the limit.
  - warning: the page has a `Status: Disputed` block outside the section, and the section
    does not contain the word "Disputed".
- `config.lint` gains `currentPictureMaxLines`. The `LIMITS` literal in `lint.test.ts`
  must gain the same field.

## Tasks

Lane A edits only `kb-wiki/scripts/**`. A1 and A2 have disjoint files and no dependency
on each other. A2 through A6 share `lint.ts` and its two test files, so they run in that
order. Lane B edits only prose and depends on the contracts above, not on Lane A's code,
so it can run alongside Lane A. B1, B2 and B3 have disjoint files. C1 runs last, in the
main session.

All commands run from the worktree root. Run `cd kb-wiki && bun install` once first.

| # | Task | Files | Depends on |
| --- | --- | --- | --- |
| A1 | `parseAliases` and its tests | `kb-wiki/scripts/lib/kb.ts`, `kb-wiki/scripts/lib/kb.test.ts` | none |
| A2 | `checkSecrets`, wired into `main()` | `kb-wiki/scripts/lint.ts`, `kb-wiki/scripts/lint.test.ts`, `kb-wiki/scripts/lint.integration.test.ts` | none |
| A3 | `checkOpenQuestions`, wired | same three files as A2 | A2 |
| A4 | `checkAliases`, wired | same three files as A2 | A1, A3 |
| A5 | `checkCurrentPicture`, the `checkOversizedPages` change, the new limit | same three files as A2, `kb-wiki/scripts/lib/config.ts` | A4 |
| A6 | `parseSchemaVersion`, `checkSchemaVersion`, deep `absence`, legacy regression | same three files as A2 | A5 |
| B1 | Rules and procedures in the operating manual. Judgment task: wording for agents | `kb-wiki/SKILL.md` | none |
| B2 | Formats in the reference; rules and the v1 marker in the template | `kb-wiki/references/schema.md`, `kb-wiki/assets/schema.md` | none |
| B3 | Operations table, security section, env var, update note, in both languages | `README.md`, `README.en.md` | none |
| C1 | Cross-file consistency, the real-template test, full verification | `kb-wiki/scripts/lint.test.ts`, `kb-wiki/cspell.json`, any file a check fails on | A6, B1, B2, B3 |

### Acceptance commands

Each block exits non-zero on failure.

A1:

```bash
cd kb-wiki && bun test scripts/lib/kb.test.ts
```

A2, A3, A4 and A5:

```bash
cd kb-wiki && bun test scripts/lint.test.ts scripts/lint.integration.test.ts
```

A6:

```bash
cd kb-wiki && bun test && bunx tsc --noEmit
```

B1:

```bash
test "$(wc -c < kb-wiki/SKILL.md)" -lt 44000
for s in "Never copy secrets into the wiki" "Not in the KB" "Open Questions" \
         "aliases:" "Current picture" "UNSUPPORTED" "schema-version"; do
  grep -qF "$s" kb-wiki/SKILL.md || { echo "missing: $s"; exit 1; }
done
```

B2:

```bash
sed -n 1p kb-wiki/assets/schema.md | grep -q 'Knowledge Base — Schema' || exit 1
sed -n 3p kb-wiki/assets/schema.md | grep -Eq '^> kb-wiki schema template v1 ' || exit 1
for c in secret open-question alias current-picture schema-version; do
  grep -q "$c" kb-wiki/references/schema.md || { echo "missing: $c"; exit 1; }
done
```

B3:

```bash
for f in README.md README.en.md; do
  for s in "schema-version" "KB_CURRENT_PICTURE_MAX_LINES" "Open Questions"; do
    grep -qF "$s" "$f" || { echo "$f missing: $s"; exit 1; }
  done
done
```

C1: see "Final verification".

### Test cases each Lane A task must add

Write the failing test first and record that it failed before implementing.

- **A1**: inline list; a quoted alias containing a comma stays one item; single quotes;
  block list with indented dashes and with dashes at column 0; trailing `# comment`;
  absent key and `aliases: []` both return `[]`; a CJK alias is preserved; a `tags:` line
  is not read as aliases.
- **A2**: one positive per label; `sk-learn-compatible-estimators-are-long`, prose that
  mentions "API key", and the placeholder URL forms are not flagged; `url-credentials` is
  info; the message holds the line number and never the full match; two tokens of one
  label in one file give one finding; a lint report is skipped; a log file and a summary
  are scanned; a raw-source hit uses the raw-source sentence; a hit inside a code fence is
  flagged. Integration: after linting a fixture that holds a fake token, neither stdout
  nor the written `lint-report-*.md` contains the full token.
- **A3**: a well-formed pair gives only the aggregate, and N counts `**Open**` only;
  missing date and missing pointer each warn; lines outside the section are ignored;
  fenced lines are ignored; a summary and `overview.md` are scanned; `index.md`, logs,
  MOCs and lint reports are not; the aggregate names the oldest date and its file; a
  `*` bullet, an indented bullet and `**open**` are accepted; no markers gives no finding.
- **A4**: a shared alias gives one warning naming both pages; the comparison ignores case
  and separators; an alias equal to another page's title, and to another page's slug
  stem, each warn; an alias equal to the page's own title does not; duplicate titles with
  no `aliases` give nothing; summaries and meta files are ignored.
- **A5**: a soft-limit page whose first section is `Current picture` gets no `oversized`
  finding; the same section placed later still gets the info; a hard-limit page still
  warns; the existing `checkOversizedPages` test passes with only the `LIMITS` field
  added; an over-long section is info; an unsurfaced Disputed block warns and a surfaced
  one does not; a fenced heading is ignored; a short page with the section is checked.
- **A6**: `parseSchemaVersion` on versioned, unversioned and `null` input; all six rows
  of the `checkSchemaVersion` table; `buildDeepPrompt` contains `category: absence` and
  `findingsToIssues` keeps that category. Integration, using a temp skill directory that
  holds a copy of `scripts/` plus a fixture `assets/schema.md` at v2: an unversioned
  project schema reports `schema-version`, and a skill copy with no `assets/` reports none
  and exits 0 (the existing `runNoSdk` case). Legacy regression: a fixture KB of
  baseline-style pages with no `kb/schema.md` reports none of `secret`, `open-question`,
  `alias`, `current-picture`, `schema-version`.

### What each Lane B task writes

- **B1** `SKILL.md`: Trust model rule 5 (and "Four rules" becomes "Five rules"); Orient
  gains the open-question grep; Ingest steps 1, 4, 5, 7, 8 and 11 (aliases, scoped
  absence, open questions, Current picture upkeep, the optional log line); Query gains the
  search-then-miss step and resolves open questions; the Lint list and fix tiers gain the
  five categories; Verify gains the two-target framing and the `sources` procedure;
  Capture; Migrate symptoms, step 2 and its log line; Invariants (secrets, absence,
  "Verify ≠ Lint") and the Done gate. Keep each addition to the rule and a pointer to
  `references/schema.md`.
- **B2** `references/schema.md`: the `aliases` field in Page Format; a section for Open
  Questions next to Status Blocks; a section for Current picture; the optional
  `## Open Questions` block in Summary Page Format; five new rows in Lint Categories with
  severities and env overrides; a short "Template version" section with the bump rule;
  the sentence that structural markers stay English. `assets/schema.md`: the v1 marker on
  line 3; Trust & Security rule 5; the same rules in short form under Page Format, Ingest,
  Query, Lint and Verify.
- **B3** both READMEs: the `lint` and `verify` rows; the security bullets; the
  `KB_CURRENT_PICTURE_MAX_LINES` row; in the update section, three lines on upgrading a
  project (update the skill, run lint, follow `schema-version` to Migrate, triage
  `secret`).

## Final verification (C1)

Add one test to `lint.test.ts` that reads the real `kb-wiki/assets/schema.md` and expects
`parseSchemaVersion` to return a positive integer. Then all of these must pass:

```bash
cd kb-wiki || exit 1
bun test || exit 1
bunx tsc --noEmit || exit 1
test "$(wc -c < SKILL.md)" -lt 44000 || exit 1
for c in secret open-question alias current-picture schema-version; do
  grep -q "$c" SKILL.md && grep -q "$c" references/schema.md || { echo "missing: $c"; exit 1; }
done
uv run --no-project --python 3.13 --with pyyaml python \
  ~/.codex/skills/.system/skill-creator/scripts/quick_validate.py . || exit 1
```

Then one smoke run on a throwaway copy: create a temp project whose KB uses every new
marker correctly, run `bun kb-wiki/scripts/lint.ts` there, and confirm it reports only
the `open-question` aggregate. Read `SKILL.md` end to end once for contradictions between
the new text and the old.

## Rollout for existing projects

This is the user's action after merge, per project:

1. Update the installed skill copy. Project-level and user-level copies update separately.
2. Run lint. A `schema-version` warning means: run Migrate, which rebuilds `kb/schema.md`
   and reports what it preserved.
3. Triage any `secret` finding. A real credential needs rotating, since removing it from
   a page leaves it in git history.

No page is rewritten and nothing is backfilled. Teams may mix skill versions: older
scripts ignore the new field and sections.

## Risks

| Risk | Handling |
| --- | --- |
| `secret` misses unprefixed credentials and flags example keys | Documented as a tripwire for well-known formats. Warning severity, human review. |
| `SKILL.md` grows and costs tokens on every load | The 44,000-byte cap in B1 and C1. Formats live in `references/schema.md`. |
| A `sources` audit re-reads large files | Scope and size are stated first; a whole-KB audit waits for confirmation. |
| Every legacy project gets a `schema-version` warning | Intended. One finding, and it names the fix. |
| New prose contradicts old prose in `SKILL.md` | The end-to-end read in C1. |

## Open decisions

Defaults are what this plan implements unless the user says otherwise.

| # | Decision | Default | Alternative |
| --- | --- | --- | --- |
| D1 | Template version numbering | Start at `v1`; unversioned means older | Date-based version string |
| D2 | `secret` severity | warning | error, which makes lint exit 1 on any hit, example keys included |
| D3 | `sources` Verify before promoting to `mature` | Recommended, not enforced | A hard gate in the schema's Page Status |
| D4 | Delivery | One branch and one PR, commits split by kind | Two PRs: lint and schema first, Verify `sources` second |

## Commits

Committed on 2026-12-04 at the user's request. The tests and the type check pass at
every commit.

1. `📝 docs(kb-wiki): add trust hardening implementation plan`
2. `✨ feat(kb-wiki): parse aliases frontmatter` (A1)
3. `🔒 security(kb-wiki): scan wiki pages and raw sources for credentials` (A2)
4. `✨ feat(kb-wiki): lint open questions marked in place` (A3)
5. `✨ feat(kb-wiki): lint alias collisions` (A4)
6. `✨ feat(kb-wiki): accept a Current picture section on long pages` (A5)
7. `✨ feat(kb-wiki): report a project schema older than the template` (A6)
8. `✨ feat(kb-wiki): ask deep lint for unscoped absence claims` (A6)
9. `✨ feat(kb-wiki): add secrets, absence, open-question, alias and source-audit rules` (B1, B2)
10. `📝 docs(kb-wiki): document the new lint categories and the upgrade path` (B3)
11. `✅ test(kb-wiki): assert the shipped template carries a version` (C1)

Two fixes made during C1 sit in the commit they belong to, not in commit 11: the
three-character `sk-` preview is in commit 3, and the `SKILL.md` wording trims are in
commit 9.

## Progress

- [x] A1 `parseAliases`
- [x] A2 `secret`
- [x] A3 `open-question`
- [x] A4 `alias`
- [x] A5 `current-picture` and `oversized`
- [x] A6 `schema-version`, deep `absence`, legacy regression
- [x] B1 `SKILL.md`
- [x] B2 `references/schema.md` and `assets/schema.md`
- [x] B3 READMEs
- [x] C1 final verification

## Results (2026-12-03)

All work was done in the main session, in plan order. Nothing was dispatched.

- Tests: 170 pass, 0 fail (129 at baseline, 41 added). `bunx tsc --noEmit` exits 0.
- The skill validator reports the skill valid. Every acceptance block above passes.
- `SKILL.md` is 43,976 bytes, under the 44,000 cap. It first came out at 45,601 and was
  trimmed; see deviations 3 to 5.
- Smoke run: a throwaway KB that uses every new marker correctly (a 440-line page that
  opens with a Current picture, aliases, open questions in a page and in a summary, a
  schema copied from the shipped template) lints with one finding, the `open-question`
  aggregate.
- Each new unit test was run and seen to fail before its implementation. The secret-scan
  integration test was written after the implementation.

Deviations from the plan as written above:

1. Absence is Trust model rule 6 in `SKILL.md` and in the template, not an Invariant
   only. The trust model now has six rules.
2. The secret preview reads `(ghp_…, 40 chars)`. `sk-api-key` shows three characters,
   because a key with no vendor infix has key material in its fourth.
3. In `SKILL.md` the `sources` verdicts are one inline list, not a table, and the log
   entry is described in one line.
4. The offer of a `sources` Verify after a batch ingest is stated once, in the Verify
   section, not again under Ingest pacing.
5. The Invariants gained one combined bullet for secrets and absence, not one each, and
   no separate bullet for open questions or aliases.
6. `open-question` also warns on a marker line that has a date but no text.
7. `absence` is also listed in the manual lint checklist, so the fallback matches what
   `--deep` reports.
8. Outside the plan's scope but in the same sentences being edited: the template's Verify
   text and both READMEs still said fixes are re-verified independently. They now match
   the wording PR #24 gave `SKILL.md`.

Not done:

- No run against a real project's KB.
- The `sources` target of Verify is a procedure for the agent, with no script. It has no
  automated test.
