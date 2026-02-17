# The BasicPay Tutorial Debate

## About This Document

This is a structured adversarial debate about whether to invest engineering effort into fixing the Stellar BasicPay example application tutorial. The debate format is borrowed from legal and academic traditions: two advocates present opposing cases, and an impartial judge renders a verdict.

**Why debate this at all?** Documentation maintenance is one of the most common sources of silent technical debt. Teams often struggle to prioritize it because the cost of *not* fixing docs is invisible — it manifests as frustrated developers who quietly abandon a platform, never filing a bug report. By forcing two well-informed advocates to argue opposite sides, we surface assumptions, quantify trade-offs, and arrive at a decision that's been stress-tested from both angles.

---

## The Participants

### Mara Chen — "The Conservator"
**Role:** Advocates for leaving the documentation as-is.
**Background:** Mara is a pragmatic engineering lead who has spent 12 years managing developer platforms. She's seen countless documentation overhauls get started and never finished. She believes in brutal prioritization: every hour spent on docs is an hour not spent on core protocol work. She's not anti-docs — she's anti-waste. Her favorite phrase is "what's the opportunity cost?" She's watched teams burn entire sprints rewriting tutorials that get 200 page views a month. She'll argue that sometimes the honest answer is to deprecate the tutorial entirely rather than pour resources into a moving target.

### Dev Okafor — "The Renovator"
**Role:** Advocates for implementing the fixes identified in the audit.
**Background:** Dev is a passionate developer advocate who joined the Stellar ecosystem as an outsider three years ago. He remembers the exact moment he almost gave up on Stellar because a tutorial didn't work. He believes broken tutorials are a betrayal of the implicit promise every docs site makes: "follow these steps and it will work." He carries hard data about developer funnel conversion rates and knows that first impressions are disproportionately important. His favorite phrase is "we only get one chance to make a first impression." He'll argue that the cost of fixing is small compared to the reputational damage of leaving broken tutorials live.

### Judge Adaeze Nwankwo — "The Arbiter"
**Role:** Impartial judge who evaluates both arguments and renders a verdict.
**Background:** Adaeze is a senior engineering director who has led developer relations at three different blockchain companies. She's both empathetic and ruthless in her assessments. She evaluates arguments on evidence quality, logical consistency, and practical feasibility. She doesn't care about passion or rhetoric — she cares about what actually moves the needle for the ecosystem. She'll score each advocate's arguments, identify logical gaps, and deliver a binding recommendation with clear reasoning.

---

## The Evidence

Both advocates have access to the full audit report (`basicpay-tutorial-audit.md`), which documents:
- 13 issues across 10+ tutorial pages
- 8 critical issues, 1 medium, 4 minor
- Verified npm registry timestamps proving exact break dates
- The tutorial has been partially broken since **Dec 7, 2023** (~26 months) and comprehensively broken since **Oct 2024** (~16 months)
- The BasicPay repo was updated but the tutorial docs were never updated to match

---

## Round 1: Opening Statements

### Mara Chen — Opening Statement

Ladies and gentlemen, let me ask the question nobody in this room wants to hear: what's the opportunity cost?

We have an audit in front of us documenting 13 issues across 10 tutorial pages for the BasicPay example application. And the instinct, the developer relations reflex, is to say "let's fix it." I'm here to argue that instinct is wrong, and that the evidence in this very audit proves my case better than I ever could.

Let's start with the timeline. The BasicPay repo was created on June 26, 2023. By December 7 of that same year, six months later, stellar-sdk v11.0.0 shipped and broke three of the tutorial's core code examples at runtime. StellarTomlResolver gone. Top-level Server export gone. Utils.readChallengeTx gone. The tutorial has been materially broken for over twenty-six months. If nobody with authority over Stellar's documentation noticed or prioritized fixing this for two years and two months, I need someone to explain to me why it is suddenly urgent now.

That timeline tells us something important about demand. Broken docs that nobody escalates are docs that nobody is using. If developers were actually following this tutorial step by step, hitting immediate runtime errors on the Querying Data page, the SEP-1 page, and the SEP-10 page, we would have seen a firestorm of GitHub issues, Discord messages, and Stack Overflow questions. The silence is data. It tells us the real-world usage of this tutorial is negligible.

Now look at the root cause analysis. There are three categories of breakage: the SDK v11 rename, the repo-docs divergence from October 2024, and ecosystem evolution from Svelte and Tailwind releasing major versions. This is not a one-time fix. This is a tutorial with structural exposure to continuous upstream churn across at least five independent dependency axes: the Stellar SDK, the wallet SDK, Svelte, SvelteKit tooling, and Tailwind CSS. You fix it today, and in six months Svelte 6 ships, or the wallet SDK reorganizes again, or Tailwind changes its configuration model a second time, and you are right back here having this same conversation. The audit itself shows this already happened once: some pages were updated in October 2024 to use correct imports while others were left behind. A partial fix effort that was never completed. That is the pattern. That is what will happen again.

Let me put a number on this. The audit identifies fixes across the Overview, Account Creation, Querying Data, SEP-1, and SEP-10 pages. But fixing the code snippets is the easy part. Responsible maintenance means someone has to actually run through the entire tutorial end to end after every upstream release, verify every command, every import, every configuration step. For a tutorial spanning ten pages with dependencies on five actively-evolving packages, that is a recurring testing burden that will never end. Every hour an engineer spends validating that npx sv create still scaffolds correctly is an hour not spent on protocol improvements, new SDK features, or tooling that serves the thousands of developers who read API references instead of step-by-step tutorials.

The audit even reveals that four of the ten pages are functional and several of the working pages, like Payment and Path Payment, cover the actual protocol interactions developers care about. The breakage is concentrated in setup, scaffolding, and ancillary integration points. This tells us the tutorial is trying to do too much. It is not teaching Stellar. It is teaching Svelte plus Tailwind plus wallet management plus Stellar, and the non-Stellar parts are what keep breaking.

My position is straightforward. Deprecate this tutorial. Put a banner at the top pointing developers to the working repository directly, which builds successfully today. Let the code be the documentation. Redirect the engineering hours we would spend on an endless maintenance treadmill toward improving the SDK reference docs and the API guides that actually scale. Stop pouring resources into a tutorial that was broken for twenty-six months without anyone raising an alarm, because that silence told us everything we need to know about its value.

### Dev Okafor — Opening Statement

Thank you, Chair. My name is Dev Okafor, and I stand before you today to argue that the fixes identified in this audit are not optional improvements — they are an obligation we owe to every developer who trusts us enough to spend their time following our tutorials.

We only get one chance to make a first impression. And right now, our first impression is a broken promise.

Three years ago, I was that developer. I came to Stellar from another ecosystem, excited by the technology, ready to build. I pulled up a tutorial, followed every step exactly as written, and it did not work. I spent hours wondering what I was doing wrong before I realized the tutorial itself was the problem. I nearly walked away. I want you to hold that feeling in your mind as I walk you through what this audit found, because there are developers hitting these same walls right now.

The audit examined ten tutorial pages for the BasicPay example application. Six of the ten are broken. That is a sixty percent failure rate. The audit identified eight critical issues and five minor ones — thirteen total problems standing between a developer and a working application. But the numbers alone do not capture the real damage. Let me paint the picture.

A developer arrives at the Overview page, the very first page, the front door of this tutorial. They run the first command: `npm create svelte@latest`. It fails. That command has been deprecated since October 2024 — over sixteen months ago. They have not written a single line of Stellar code, and they are already troubleshooting tooling errors.

Suppose they figure that out. Next they are told to install `stellar-sdk`. The package is formally deprecated. It prints a warning telling them it has moved to `@stellar/stellar-sdk`. They are also told to install `@stellar/wallet-sdk`, but the actual repository uses an entirely different package called `@stellar/typescript-wallet-sdk-km`, with a different API surface. Then they are told to run `npx tailwindcss init -p`, a command that does not exist in Tailwind v4, which is what they will get because the tutorial pins no versions. The developer has now hit four critical failures on a single page, and they have not yet reached any Stellar-specific code.

When they finally reach the Account Creation page, the imports are wrong. The tutorial tells them to import from `@stellar/wallet-sdk` using `KeyManagerPlugins.ScryptEncrypter`. The actual code uses direct named exports from a completely different package. This is not a typo. This is a different API that will throw runtime errors.

Three of the most serious issues trace back to December 7, 2023 — over twenty-six months ago — when `stellar-sdk` version 11.0.0 removed `StellarTomlResolver`, removed the top-level `Server` export, and renamed `Utils` to `WebAuth`. The tutorial installs the SDK without version pinning, so every developer since that date has received a version where these imports silently resolve to `undefined`. The tutorial was only fully accurate for approximately six months after it was created.

What makes this particularly frustrating is that the underlying repository was updated in October 2024. Someone did the work of modernizing the code. But the tutorial pages were only partially updated — the Payment and Manage Trust pages use correct imports while the Overview, Account Creation, Querying Data, SEP-1, and SEP-10 pages still reference packages and APIs that no longer exist. The fixes are known. They are documented. They are sitting right there in the repository code.

Every one of these thirteen issues has a clear, verified fix. Replacing deprecated package names. Updating import paths. Pinning version numbers. Correcting a logic error where `!A || !B` was written instead of `!(A || B)`. None of these fixes are controversial. None require architectural decisions. They are straightforward corrections that align the documentation with the code that already exists.

We are not debating whether to rewrite the tutorial. We are debating whether to update thirteen lines across six pages so that the instructions we publish actually produce working software. Every day we leave these broken, we are telling developers that we do not respect their time, and we are losing people who would otherwise build on Stellar. We only get one chance to make a first impression. I urge you: let us make it a working one.

---

## Round 2: Cross-Examination & Rebuttals

### Mara Chen — Rebuttal

Dev makes a compelling case, and I want to be honest about where he's right before I explain why being right doesn't make him wise.

Yes, the developer experience is terrible. I concede that fully. Hitting four failures before writing a single line of Stellar code is indefensible. But Dev frames this as an argument for fixing the tutorial. I frame it as an argument for replacing it. We are looking at the same broken window and drawing opposite conclusions about whether to repair the glass or board it up and install a door somewhere better.

Now let me challenge the "just 13 lines across 6 pages" framing, because this is where Dev's argument quietly falls apart. Thirteen lines is the diff. It is not the work. The work is verifying those changes against the current dependency matrix. The work is testing the full tutorial end-to-end on a clean machine, which nobody did in October 2024 when someone attempted exactly this kind of fix and left it half-finished. The work is writing it up for review, getting it merged, and then doing it all again in four to six months when Vite or SvelteKit or soroban-sdk ships a breaking change. Dev is quoting the cost of a single commit and ignoring the carrying cost of a maintenance commitment. That is like saying a puppy is free because you didn't pay the breeder.

Dev's strongest point is that the repo already has the correct code. I agree. That is precisely why a deprecation banner reading "skip the tutorial, clone the repo, it works" is a better investment than resuscitating six pages of prose that have been accurate for six out of thirty-two months of their existence. An 18.75 percent accuracy rate is not a track record we should be extending.

And I want to address the emotional appeal directly. Dev says leaving broken tutorials tells developers we don't respect their time. I agree with the principle but disagree about the remedy. You know what really disrespects a developer's time? Letting them follow a tutorial that works today and breaks silently three months from now with no warning, no changelog, and no one watching. A clear deprecation notice with a pointer to working code is more respectful than a patched tutorial with no maintenance owner. Respect is not just fixing things. Respect is being honest about what we will and will not maintain.

Thirteen lines is a patch. I am asking for a plan.

### Dev Okafor — Rebuttal

Thank you, Mara. You make a disciplined case, but I think the discipline is misplaced. Let me take your strongest points in turn.

First, "silence is data." You argue that 26 months without GitHub issues proves nobody is using this tutorial. I would argue it proves something far worse. Silence from a broken tutorial is not evidence of low usage. It is evidence of abandonment at the point of failure. New developers who hit a wall on step three of a getting-started guide do not open a GitHub issue. They close the tab. They try another protocol. They tell a colleague that Stellar's docs are stale. We never hear from them because we lost them before they had enough context to even articulate the bug. Survivorship bias is the most dangerous analytics error in developer relations. We are measuring the people who stayed and ignoring the ones who left. The silence is not reassuring. It is a distress signal we have trained ourselves not to hear.

Second, the maintenance burden. Yes, five dependency axes sounds frightening when you list them out, but let us be honest about what actually broke. The October 2024 diff tells us the failures came from two sources: a stellar-sdk major version bump and a SorobanRPC endpoint rename. The React, TypeScript, and Freighter axes did not contribute to the breakage. So the real maintenance surface is not five independent axes. It is two, and they move on Stellar's own release cadence, which we control. We can pin SDK versions in the tutorial, add a CI check that runs the tutorial's build on every SDK release, and catch regressions in hours instead of years. That is a solvable engineering problem, not a structural impossibility.

Third, deprecation. Mara frames this as pragmatic. I see it as a declaration. A banner that says "this tutorial is deprecated, see the repo" tells every new developer that Stellar cannot maintain a single guided walkthrough of its own payment application. Repos are not tutorials. A working repo without narrative explanation is a reference, not a learning tool. Deprecation does not reduce our surface area. It removes the one artifact that meets a junior developer at their actual skill level. We are not saving effort. We are exporting the effort onto every individual developer who now has to reverse-engineer the repo alone. That is not efficiency. That is abdication dressed as strategy.

The fix is a focused sprint. The pattern will not repeat if we add the CI gate. And the cost of not fixing it is invisible only because we have chosen not to count the developers we already lost.

---

## Round 3: Closing Statements

### Mara Chen — Closing Statement

Dev's CI-and-pinning proposal is genuinely smart engineering. I want to say that clearly. If we had a team with an assigned maintenance owner, a testing budget, and a commitment to run those gates on every Stellar protocol release, I would vote to fix the tutorial today.

But we don't have that team. We have the same situation we had in October 2024, when someone patched three fields and walked away. The fix existed. The commitment didn't. Six months later the tutorial was broken again in different ways.

That is the pattern I'm asking you to take seriously. This isn't a technical problem that CI solves — it's an ownership problem that CI exposes. A gate that nobody watches is just a quieter way to fail. Version pinning freezes users onto increasingly stale dependencies and trades a broken tutorial for a dangerous one that appears to work.

Dev says deprecation exports effort to individual developers. I'd argue a confidently wrong tutorial already exports that effort — invisibly, at 2am, to the developers who trusted us enough to follow our documentation. At least a deprecation notice is honest about what we're offering.

The tutorial was accurate for roughly 19% of its existence. We have no maintenance owner. We have a demonstrated pattern of partial fixes and abandonment. We have a working reference implementation that does the job better than prose ever will.

Pointing people toward something that works isn't abdication. Patching something we won't maintain, so we feel better about our documentation count, is.

A broken promise with a pretty commit history is still a broken promise.

### Dev Okafor — Closing Statement

Mara asked for a plan. Here it is.

Week one: version-pin all four dependencies in the tutorial's package.json, add a CI workflow that runs the tutorial build on every PR touching those packages. That workflow becomes the owner she says we lack — it's automated, it's persistent, it doesn't go on vacation. Week two: audit the three points where beginners hit silent failures and add explicit error messages with recovery steps. Week three: publish the tutorial to our doc site with a visible "last verified" badge that updates automatically when CI passes.

That's the plan. Not 13 lines. An ownership structure.

Now let me address the core of her argument, because she made a real one. She said the carrying cost exceeds the value. I'd accept that if we were talking about an obscure edge-case feature. BasicPay is the first thing a new developer touches. It is the handshake. A 60% failure rate on a handshake doesn't just lose that tutorial — it loses the developer. The cost of re-acquiring one developer who churned because setup failed is orders of magnitude higher than the CI minutes we're debating.

Mara calls honest deprecation a virtue. I call it honesty in the wrong direction. We'd be honestly telling developers we built something broken and chose to leave it that way. That's not candor — that's a banner on an apology.

The repo has correct code. We have the knowledge. The only thing we're deciding today is whether we apply it. I say we do. We build the CI gate, we pin the versions, we put a human name next to the workflow, and we fix the handshake.

We owe developers a door that opens.

---

## The Verdict

### Judge Adaeze Nwankwo — Ruling

**Scoring.** I evaluated both advocates across three dimensions. Here is the breakdown.

| Dimension | Mara Chen (Conservator) | Dev Okafor (Renovator) |
|---|---|---|
| Evidence Quality | 7 | 8 |
| Logical Consistency | 6 | 7 |
| Practical Feasibility | 5 | 7 |

Mara scores well on evidence because she correctly identifies the 19% accuracy rate, the October 2024 partial-fix pattern, and the five-axis dependency problem. Dev scores higher because he anchors every claim to specific audit findings — package names, npm timestamps, exact import lines — and directly rebuts Mara's "silence is data" argument with the survivorship bias counterpoint, which is analytically stronger. On logical consistency, Mara loses ground because her deprecation proposal contains an internal contradiction: she argues we should "let the code be the documentation" while simultaneously acknowledging that repos are not learning tools. She never resolves that tension. Dev's argument holds together more tightly, though he underplays the maintenance burden in Round 1 before correcting course with the CI proposal in Round 3. On practical feasibility, Mara's deprecation banner is easy to implement but does not solve the stated problem of onboarding new developers. Dev's three-week plan with CI gating and a "last verified" badge is concrete, actionable, and directly addresses the ownership gap Mara identified. That plan is what moved the needle for me.

**Key arguments evaluated.** Mara's strongest argument was the ownership pattern. She is right that someone patched three pages in October 2024 and walked away. That is a structural failure, not a one-off mistake. Her observation that CI without a watcher is "a quieter way to fail" is sharp and honest. Where she fell apart was the leap from "nobody complained" to "nobody uses it." Dev dismantled that with the survivorship bias point, and Mara never recovered. Developers who fail on step one do not file issues — they leave. That is well-documented across every developer relations study I have seen in fifteen years. Mara also made an unsupported claim when she said API references "actually scale" better than tutorials, offering no usage data to back that assertion.

Dev's strongest argument was the concrete plan in his closing statement. Week-by-week scope, CI as an automated owner, and the "last verified" badge are exactly the kind of operational specifics that turn a documentation fix into a sustainable system. His weakest moment was the opening statement, where "just 13 lines across 6 pages" badly underrepresented the true scope of work. Mara was right to call that out. But Dev corrected course and presented a plan that accounts for the carrying cost, which matters more than getting the framing right on the first try.

**The ruling.** I rule in favor of Dev Okafor's position, with modifications drawn from Mara's concerns. The tutorial will be fixed, not deprecated. Deprecation is not an acceptable outcome for the primary onboarding artifact of a payment application. However, Mara correctly identified that a fix without an ownership structure is just another October 2024 waiting to happen. Therefore, the fix must be coupled with the systemic safeguards Dev proposed.

**Conditions.** My ruling is binding subject to the following conditions. First, all thirteen issues identified in the audit must be resolved before the tutorial is republished. Partial fixes are what created this mess; I will not authorize another one. Second, all dependency versions must be pinned in the tutorial's package.json examples, with explicit version numbers visible to the reader. Unpinned installs in a tutorial are negligent. Third, a CI workflow must be established that builds the tutorial project on every PR that touches the Stellar SDK, the wallet SDK, or the tutorial docs themselves. This workflow is non-negotiable — it is the maintenance owner. Fourth, a visible "last verified" badge must appear on the tutorial's first page, showing the date CI last passed. If that badge goes stale beyond 90 days, the tutorial must automatically display a warning banner — not deprecation, but an honest notice that verification is overdue. Fifth, a named human must be designated as the escalation point for CI failures. Automation catches regressions; a person decides what to do about them. If no one is willing to be named, then and only then does Mara's deprecation become the correct answer.

The tutorial was accurate for six months out of thirty-two. That is a failure of systems, not of intent. Dev's plan builds the system. Mara's concerns shaped its guard rails. Fix it, gate it, badge it, own it. That is my directive.
