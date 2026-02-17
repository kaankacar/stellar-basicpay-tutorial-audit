# Documentation Audit Workflow Prompt

A reusable prompt workflow for auditing developer tutorials, stress-testing findings through adversarial debate, and producing actionable fix guides. Originally developed for the Stellar BasicPay tutorial audit (Feb 2026).

---

## How This Workflow Operates

There are three phases, each producing a distinct deliverable. The phases are sequential — each one builds on the output of the previous.

1. **Phase 1: The Audit** — Systematic page-by-page testing of every tutorial step against the actual codebase. Produces an audit report with verified issues, severity ratings, and a historical timeline.
2. **Phase 2: The Courthouse** — Three AI personas debate whether to fix or deprecate the documentation. Produces a structured adversarial debate with a binding verdict.
3. **Phase 3: The Fix Guide** — Line-by-line remediation plan mapping every audit finding to exact file changes. Produces a comprehensive fix document ready for PR authoring.

---

## Phase 1: The Audit

### Prompt

```
Audit the tutorial at [TUTORIAL_URL]. Go through every page in the tutorial
navigation, step by step, as if you were a developer following it for the
first time. For each page:

1. Clone or access the actual application repository that the tutorial is
   based on. Verify it builds successfully.

2. For each code block or command in the tutorial:
   - Run the command or test the import against the actual installed packages.
   - Compare the tutorial's code against the corresponding file in the repo.
   - Note any discrepancy: deprecated packages, renamed APIs, wrong imports,
     logic differences, missing dependencies, or outdated CLI commands.

3. Classify each issue by severity:
   - **Critical**: The tutorial step fails at runtime. A developer following
     the instructions gets an error.
   - **Medium**: The tutorial produces different behavior than the repo, but
     doesn't crash.
   - **Minor**: Cosmetic drift — wrong package names in prose, missing
     mentions of packages the repo actually uses, outdated descriptions.

4. For every issue found, verify the exact date it started breaking:
   - Query the npm registry for publish timestamps of the breaking version.
   - Check git history of the repo for when code diverged from the tutorial.
   - Record the verification source (npm registry timestamp, git commit hash,
     or deprecation flag date).

5. Produce a report containing:
   - Executive summary with pass/fail counts.
   - Detailed findings per page (with URL, status, and issue descriptions).
   - Summary table of all issues with severity and page.
   - Historical timeline table showing when each issue broke, what triggered
     it, the verification source, and how long it's been broken.
   - Root cause analysis categorizing the breakage patterns.
   - Recommended priority ordering for fixes.

Be exhaustive. Test actual package exports by installing them and running
typeof checks. Don't assume — verify. Zero false positives is the standard.
```

### What This Produces

A markdown file structured like:

```
# [Tutorial Name] Audit Report

## Metadata
## Executive Summary
## Detailed Findings (per page)
## Summary of All Issues (table)
## Historical Timeline (table with npm-verified dates)
## Root Cause Analysis
## Recommended Priority
```

### Tips for Phase 1

- **Verify the repo is up to date** before comparing. Run `git fetch` and `git pull` on whatever repo you're using as ground truth.
- **Test actual exports**, don't just read documentation. Install the packages and run `require()` / `import` checks to confirm what's actually exported.
- **Query npm registry timestamps** as the authoritative source for when packages were published or deprecated. Use `npm view <package>@<version> time` or `npm view <package> time --json`.
- **Check for partial prior fix attempts** — tutorials that were half-updated are common and create the worst kind of inconsistency (some pages correct, others not).

---

## Phase 2: The Courthouse

This is the most distinctive part of the workflow. Instead of jumping straight to fixes, we force a structured adversarial examination of whether fixing is even the right call. This surfaces assumptions, quantifies trade-offs, and produces a verdict that's been stress-tested from both sides.

### Why a Courthouse?

Documentation maintenance is one of the most common sources of silent technical debt. Teams struggle to prioritize it because the cost of *not* fixing docs is invisible — frustrated developers quietly leave without filing bugs. Meanwhile, the cost of fixing is visible and recurring. By staging a formal debate, you get:

- **Steel-manned opposition**: The "don't fix it" case is argued by someone whose job is to make it as strong as possible, not a strawman.
- **Exposed blind spots**: Each advocate must respond to the other's strongest points, surfacing arguments that would never emerge in a one-sided proposal.
- **A defensible decision**: The judge's verdict comes with scored reasoning, making it useful for stakeholder communication.
- **Named conditions**: The verdict doesn't just say "fix it" — it specifies the conditions under which the fix is justified and what safeguards must accompany it.

### Prompt

```
I want you to create a structured adversarial debate about whether to fix
the issues identified in [AUDIT_REPORT_PATH]. Spawn three personas:

### The Conservator (advocates for leaving docs as-is or deprecating)

Design this character as a pragmatic engineering lead with 10+ years of
platform management experience. They've watched documentation rewrites get
started and abandoned. They believe in brutal prioritization — every hour
on docs is an hour not on core work. They are NOT anti-docs. They are
anti-waste. Their core argument framework:

- **Opportunity cost**: What else could this engineering time produce?
- **Maintenance burden**: Tutorials with N dependency axes break on N
  independent timelines. Fixing today means fixing again in 6 months.
- **Silence as signal**: If the tutorial has been broken for X months with
  no user complaints, what does that tell us about actual usage?
- **Deprecation as honesty**: A clear "this is deprecated, use the repo"
  banner may be more respectful than a patched tutorial nobody will maintain.
- **Pattern recognition**: Has this exact scenario (partial fix, abandonment,
  re-breakage) already played out? If so, what makes this time different?

The Conservator should use data from the audit to support their case:
accuracy rates, time-broken metrics, and the history of prior incomplete
fix attempts.

### The Renovator (advocates for implementing fixes)

Design this character as a passionate developer advocate who joined the
ecosystem as an outsider. They remember the exact moment a broken tutorial
almost drove them away. They believe broken tutorials are a betrayal of the
implicit promise every docs site makes: "follow these steps and it will
work." Their core argument framework:

- **First impression economics**: Developer funnel conversion. The tutorial
  is the handshake — a broken handshake loses the developer permanently.
- **Survivorship bias**: Silence doesn't mean nobody's using it. It means
  people who fail on step 1 don't file issues — they leave. We're measuring
  survivors and ignoring the lost.
- **Scope honesty**: Frame the actual work required, not just the diff size.
  But also don't exaggerate — if it's 26 line changes, say so.
- **Structural solutions**: Don't just argue for a one-time fix. Propose CI
  gates, version pinning, "last verified" badges, and named ownership to
  prevent recurrence.
- **The repo is not a tutorial**: A working repo without narrative explanation
  is a reference, not a learning tool. Deprecation removes the only artifact
  that meets junior developers at their skill level.

The Renovator should paint the specific developer journey through the broken
tutorial, step by failing step, using concrete examples from the audit.

### The Judge (impartial arbiter)

Design this character as a senior engineering director who has led developer
relations at multiple companies. They are empathetic but ruthless in
evaluation. They do NOT care about passion or rhetoric — they care about
evidence quality, logical consistency, and practical feasibility.

The Judge scores each advocate on three dimensions:
- **Evidence Quality** (1-10): Are claims backed by data from the audit?
  Are statistics used correctly?
- **Logical Consistency** (1-10): Does the argument hold together? Are
  there internal contradictions?
- **Practical Feasibility** (1-10): Is the proposed course of action
  actually achievable given realistic constraints?

### Debate Structure

The debate has three rounds plus a verdict:

**Round 1 — Opening Statements**
Each advocate presents their full case (500-800 words). They should
reference specific findings from the audit report. Run both opening
statements in parallel (they don't see each other's statements).

**Round 2 — Cross-Examination & Rebuttals**
Each advocate responds to the other's opening (400-600 words). They must:
- Acknowledge the strongest point the opponent made.
- Challenge the weakest assumption in the opponent's argument.
- Introduce new evidence or framing not used in their opening.
Run both rebuttals in parallel (each sees only the opponent's opening).

**Round 3 — Closing Statements**
Each advocate makes their final case (300-500 words). They should:
- Respond to the rebuttal they received.
- Concede where the opponent was right.
- Make their single strongest argument for the closing.
Run both closing statements in parallel.

**The Verdict**
The Judge delivers a ruling that includes:
- Scoring table with dimension-by-dimension breakdown.
- Analysis of each advocate's strongest and weakest arguments.
- The ruling itself (fix, deprecate, or conditional).
- **Binding conditions**: Specific requirements that must be met for the
  ruling to hold. These should be concrete, measurable, and time-bound.
  Examples: "all issues must be resolved atomically", "CI gate must exist
  before the fix PR merges", "a named human must be the escalation point".

### Document Format

Store everything in a single file:

1. **About This Document** — Why we're debating this.
2. **The Participants** — Character descriptions with backgrounds,
   motivations, and rhetorical styles. 2-3 paragraphs each.
3. **The Evidence** — Summary of what both advocates have access to.
4. **Round 1** — Both opening statements.
5. **Round 2** — Both rebuttals.
6. **Round 3** — Both closing statements.
7. **The Verdict** — Judge's full ruling with scoring and conditions.

The tone should be professional but human. These are smart people who
disagree and respect each other. No strawmen, no snark. The Conservator
should make arguments good enough that a reasonable person could agree
with them. The Renovator should make arguments good enough that even the
Conservator would concede some points.
```

### What This Produces

A markdown debate document (~3,000-5,000 words) with:

- Three fully realized characters with backgrounds and motivations
- Three rounds of substantive argumentation using audit data
- A scored verdict with binding conditions
- A decision that's been stress-tested from both directions

### Tips for Phase 2

- **Run opposing advocates in parallel** for each round. They should respond to the *opponent's* previous round, not their own internal thoughts. This prevents one advocate from dominating the framing.
- **The Judge should never see the debate in progress.** They should evaluate all six statements (2 per round) at once to avoid anchoring.
- **The conditions matter more than the verdict.** "Fix it" is obvious. "Fix it with a CI gate, version pinning, a 'last verified' badge, and a named human owner" is useful.
- **Don't make the Conservator a villain.** Their strongest argument — that fixing without a maintenance plan just repeats the cycle — is genuinely important and should shape the conditions.

---

## Phase 3: The Fix Guide

### Prompt

```
Based on the audit report at [AUDIT_REPORT_PATH], create a comprehensive
line-by-line fix guide. For each issue in the audit:

1. Identify the exact source file in the documentation repository that
   contains the broken content. Read the actual MDX/markdown source, not
   just the rendered page.

2. For each fix, specify:
   - The file path within the docs repository.
   - The exact line number(s).
   - The exact BEFORE text (what's currently there).
   - The exact AFTER text (what it should be changed to).
   - Which audit issue(s) this fix addresses.
   - Context for why this change is correct (reference the actual
     application repo code).

3. Group fixes by file for efficient PR authoring.

4. Include:
   - A summary table showing fixes per file and total lines changed.
   - A verification checklist that can be run after applying all fixes.
   - A list of files that do NOT need changes (to confirm they were
     checked and found correct).
   - A recommended PR strategy (single atomic PR vs. split).
   - Notes on i18n/translation files that need parallel updates.

5. If any issue in the audit needs multiple edits (e.g., an import change
   plus every usage of the old API), list each edit as a separate numbered
   fix under that file, and note the relationship.

Be precise. The goal is that someone could apply these fixes mechanically
without needing to understand the full context. Every BEFORE/AFTER block
should be copy-paste ready.

Cross-verify every fix against the actual application repository source
files. If the tutorial code differs from the repo code in ways the audit
didn't catch, add new issues.
```

### What This Produces

A markdown file structured like:

```
# [Tutorial Name] — Comprehensive Fix Guide

## File 1: path/to/file.mdx
### Fix 1.1 — Description (Issue #N)
### Fix 1.2 — Description (Issue #N)

## File 2: path/to/file.mdx
### Fix 2.1 — Description (Issue #N)

## Summary of Changes by File (table)
## Verification Checklist
## Files That Do NOT Need Changes
## Recommended PR Strategy
## i18n Notes
```

### Tips for Phase 3

- **Read the MDX source**, not the rendered HTML. Line numbers in the rendered page don't match the source.
- **Verify the docs repo is up to date** before creating the fix guide. Run `git fetch && git pull`.
- **Note the difference between "issues" and "fixes"**: One issue (e.g., wrong SDK package) might need 5 separate line edits across imports, usages, and prose references. Count both.
- **Recommend atomic PRs.** The audit showed that partial fixes (where some pages get updated and others don't) create worse inconsistency than no fix at all.

---

## Running the Full Workflow

### Step 1: Preparation

```
Clone or locate:
1. The documentation repository (contains the tutorial source files)
2. The application repository (the actual working code the tutorial describes)

Verify both are up to date:
  git -C /path/to/docs-repo fetch origin && git -C /path/to/docs-repo pull
  git -C /path/to/app-repo fetch origin && git -C /path/to/app-repo pull

Verify the application builds:
  cd /path/to/app-repo && npm install && npm run build
```

### Step 2: Run Phase 1 (Audit)

Use the Phase 1 prompt. Save output to `[project]-audit.md`.

Verification pass: After the audit is complete, do a second pass:
- Install the packages mentioned in the tutorial and test every import claim.
- Run `typeof` checks on every export the tutorial references.
- Query npm registry timestamps for every date claim.
- The standard is **zero false positives**.

### Step 3: Run Phase 2 (Courthouse)

Use the Phase 2 prompt, pointing it at the audit report from Step 2. Save output to `[project]-debate.md`.

The debate should reference specific audit findings (issue numbers, npm dates, severity counts). Generic arguments without evidence should be flagged by the Judge.

### Step 4: Run Phase 3 (Fix Guide)

Use the Phase 3 prompt, pointing it at the audit report. Save output to `[project]-fixes.md`.

Final verification: After creating the fix guide, do one more pass comparing every BEFORE/AFTER block against both:
- The current docs repo source (to confirm BEFORE is accurate)
- The current app repo source (to confirm AFTER is correct)

This catches cases where either repo was updated between the audit and the fix guide creation.

---

## Adapting This Workflow

This workflow was built for a Stellar SDK tutorial but works for any documentation audit. To adapt:

1. **Phase 1** — Replace the tutorial URL and repo URL. The severity classifications and timeline verification approach are universal.
2. **Phase 2** — The character archetypes (Conservator, Renovator, Judge) are deliberately generic. Adjust their backgrounds to match your organization's context. The debate structure (3 rounds + verdict) and scoring dimensions work for any "fix vs. deprecate" decision.
3. **Phase 3** — Replace file paths and package names. The BEFORE/AFTER format and verification checklist approach apply to any docs-as-code system.

### When to Skip Phase 2

Skip the Courthouse if:
- The decision to fix is already made and you just need the fix guide.
- The tutorial is actively maintained with a named owner — there's no ownership question to debate.
- The breakage is trivial (1-2 typos) and doesn't warrant adversarial examination.

Use the Courthouse when:
- You need to justify the fix to stakeholders who control engineering time.
- There's a genuine question about whether to fix, rewrite, or deprecate.
- The tutorial has a history of partial fixes and abandonment.
- You want the decision to come with binding conditions (CI gates, ownership, etc.).
