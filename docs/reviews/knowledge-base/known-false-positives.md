---
title: Known false positives — applied LAST in every review pass
description: ''
published: true
audience: everyone
service_agent: disabled
copilot: disabled
sales_agent: disabled
---
# Known false positives — applied LAST in every review pass {#h_b5a9032c55}

Findings that match any pattern below MUST be dropped, regardless of which source (rule file, checklist, pattern file) originally produced them. This list is the floor — even a quotable pattern doesn’t survive if it matches a known false positive.

Used by the `lfx-skills:lfx-self-serve-learnings-reviewer` subagent (Step 4), and also relevant filter discipline for the `lfx-skills:lfx-self-serve-code-reviewer` subagent.

---

## Angular / framework version drift {#h_a4f5169c14}

### ChangeDetectionStrategy.OnPush flags {#h_ccecfa5c8e}

**Pattern matched:** any finding stating that a component is missing `changeDetection: ChangeDetectionStrategy.OnPush`.

**Why false:** the app uses **stable zoneless change detection** (`provideZonelessChangeDetection()` in `app.config.ts`). `OnPush` is irrelevant under zoneless — the runtime is already not doing zone-based change detection.

**Source:**`docs/architecture/frontend/angular-patterns.md`.

### standalone: true flags {#h_5638ced648}

**Pattern matched:** any finding stating that a component / directive / pipe is missing `standalone: true`.

**Why false:** Angular 20+ makes `standalone: true`**the default**. Adding it is redundant; flagging its absence is wrong.

### provideZonelessChangeDetection() marked experimental {#h_05388d6699}

**Pattern matched:** any finding stating `provideZonelessChangeDetection()` is experimental, in developer preview, or unstable.

**Why false:** zoneless change detection became **stable in Angular 20**. Not experimental. Not preview.

---

## Already-covered-by-tooling {#h_c02720c3b5}

### Prettier line-length / formatting on .md files {#h_7b0d818bb4}

**Pattern matched:** prettier line-length, trailing-whitespace, or formatting nits on `*.md` files.

**Why false:** formatting is already enforced by pre-commit / CI and by `/preflight`’s formatting step. Surfacing the same formatting-only issue in a review is duplicate signal.

### License-header complaints on a file that has one {#h_5713cb249d}

**Pattern matched:** finding states a `.ts` / `.html` / `.scss` is missing the MIT license header, when `head -2 <file>` confirms it’s present.

**Why false:**`check-headers.sh` and the pre-commit hook already enforce this. If they pass, the file has the header — CodeRabbit/Copilot misread it.

---

## Review-automation quirks {#h_17ad9933ed}

### CodeRabbit 🏁 Script executed: reconnaissance dumps {#h_87707ed591}

**Pattern matched:** any text quoting a CodeRabbit `🏁 Script executed:` block (typically a `wc` or `grep` CodeRabbit ran to verify its claim).

**Why false:** this is internal CodeRabbit reasoning, not a finding. If we quote it in our report, we’re surfacing noise.

### CodeRabbit per-doc copy-editing suggestions {#h_3fe3156b97}

**Pattern matched:** suggestions to reword Helm chart descriptions, README phrasing, changelog entries, etc., when the change is purely cosmetic.

**Why false:** out of scope for the PR. The bots flag copy-editing on `Chart.yaml` / `README.md` because they touch every file; reviewers don’t act on it.

### Copilot “Consider extracting helper function” for single-use helpers {#h_0bf707b82c}

**Pattern matched:** suggestion to extract a 3-5 line block into a named helper, when the block is used exactly once and inlining is clearer.

**Why false:** premature abstraction. CLAUDE.md explicitly says “three similar lines is better than a premature abstraction” — single-use extraction violates this.

### PORT=4200 in .env.example flagged as wrong port {#h_81cdc36ac6}

**Pattern matched:** any finding stating that `PORT=4200` (or related `PCC_BASE_URL=http://localhost:4200`) in `apps/lfx-one/.env.example` is incorrect because the deployment uses port 4000.

**Why false:** in this repo, port 4200 is intentional for local development — the Angular dev server runs on 4200. The 4200→4000 port change only applies to deployment / production (`apps/lfx-one/ecosystem.config.js` PM2 config; deployed values live in the `lfx-v2-argocd` repo). CodeRabbit learned this in PR #261.

**Source:** PR #261 CodeRabbit learning timestamp `2026-03-06T18:57:30.153Z`.

### “Add Copilot custom instructions” promotional CTA {#h_57642e7870}

**Pattern matched:** the trailing “Improve your code reviews — add custom instructions” text Copilot appends to every PR summary.

**Why false:** promotional, not a finding.

---

## PR-description-vs-UI-text “drift” when UI is canonical {#h_983124a58a}

**Pattern matched:** finding stating the PR description and the UI text disagree on a label/heading.

**Why false (conditional):** only false when the UI text is the source of truth (design-led PRs where the implementation is canonical and the PR description was written first). When the UI accidentally diverges from a spec the PR cites, the finding IS valid. Author has to make the call — but the default for this codebase is “UI text is canonical for landed PRs,” so default to dropping.

---

## How to add a new entry {#h_20e08f8f1c}

When you encounter a finding from CodeRabbit + Copilot the team has explicitly decided is not relevant for this codebase:

1. Add an entry here with **Pattern matched**, **Why false**, and (where applicable) **Source**.
2. If the pattern was previously in a `<file>.md`, remove it from there too — don’t have a pattern in both files.
3. If the pattern is something the CodeRabbit + Copilot will surface forever (e.g., zoneless OnPush flags from Copilot), that’s permanent. If it’s a one-time misread, no need to add it.

This file should accumulate slowly. If it grows past ~50 entries, that’s a signal we’re being too permissive — re-audit.
