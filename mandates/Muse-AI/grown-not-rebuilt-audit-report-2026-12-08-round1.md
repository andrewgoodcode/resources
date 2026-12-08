# Tier 3 Audit Report — "GROWN, NOT REBUILT" prompt — Round 1

**Date:** Dec 8, 2026
**Audited:** "GROWN, NOT REBUILT — a master prompt from a working setup", a Facebook group post by Dan Ryan (posted Dec 8, 2026, 00:29 EST), a prompt meant for an existing Muse instance to take stock of its instructions and memory, install missing practices, and govern itself.
**Post URL:** https://www.facebook.com/groups/museagentusers/permalink/1186229231016594/
**Sources used:** `post-summary.md` (a faithful paraphrased summary written by Musey for audit use; the post itself is not reproduced verbatim anywhere in this audit) and `current-practice-extract.md` (a compact extract of Musey's standing rules drawn only from ~/AGENTS.md, ~/MEMORY.md, ~/SOUL.md, and ~/PROACTIVE_PREFERENCES.md). Both files are in `~/workspace/your_files/grown-not-rebuilt-audit/`.
**Auditor reports:** `round1-auditors/auditor-1-contrarian-yagni.md` through `auditor-13-optimization-value.md` (13 files, all verified readable and distinct by md5 — 13 unique hashes).

## Audit question (from the owner, Andrew)

Decide what and how we can make use of the prompt's contents, and how to optimize what we settle on from it to improve it. Concretely: which parts duplicate, conflict with, or extend Musey's current standing rules and practices; what is safe and valuable to adopt, what to reject, and what to adapt; how to adopt the accepted parts (order, wording, where each lands); how to optimize the adopted set; and the risks of adopting any part, including that the prompt would govern the very files it changes.

## Method (Tier 3, Goldfish)

13 auditor subagents, one per lens, each given a fresh read-only brief containing only the post summary, the current-practice extract, the audit question, its assigned lens, and the finding format. No conversation history, no decisions, no rationale, no other auditor's findings. Each auditor judged only from those two files. Findings use severity Blocker, Major, Nit, each with reviewer, scope, lines, discrepancy, rationale. No auditor failed; there are no "not run" entries.

**Lenses:** (1) Contrarian/YAGNI, (2) cost and scale, (3) buyer trust, (4) deadline and evidence accuracy, (5) compliance (CASL, PIPEDA, Law 25), (6) migration and backward compatibility, (7) observability, (8) long-term maintenance, (9) memory-hygiene fit, (10) calibration and nightly-sweep feasibility, (11) gate compatibility, (12) adoption risk, (13) optimization value.

**Carry threshold:** 9 of 13 auditors. A finding is listed as carried only if at least 9 auditors raised the same substance. **The coordinator does not decide the carried findings. The owner, Andrew, decides.** Counts are presented plainly below so he can decide. Findings below threshold are listed separately and are not carried.

**Counting note:** an auditor "carries" a consolidated finding when its report contains a numbered finding on that substance, or an explicit verdict-line / dedicated risk or summary section on it. Carrier auditor numbers are listed for every finding so the count can be checked against the auditor reports. Where an auditor raised a substance only as a stated conclusion rather than a numbered finding, that is noted.

**Total findings across the 13 reports:** 156 (13 Blocker, 94 Major, 49 Nit).
Per auditor: A1 0B/11M/2N; A2 0B/7M/4N; A3 1B/6M/3N; A4 1B/8M/6N; A5 0B/6M/5N; A6 2B/8M/6N; A7 2B/5M/2N; A8 2B/8M/4N; A9 1B/6M/5N; A10 1B/7M/3N; A11 0B/7M/3N; A12 2B/7M/2N; A13 1B/8M/4N.

**Context note:** one unattributed comment on the post said the most important thing is missing: non-bias auditing. Comment authorship could not be verified (the read tool returns no author names). Auditors were instructed to treat it as an external observation to consider, not a verified claim. It is carried as finding C-3 below on the strength of the gap as visible in the two files, not on the commenter's authority; one auditor (A1) dissents.

## Per-part verdict tally (adopt / adapt / reject, out of 13)

| Prompt part | Adopt | Adapt | Reject |
|---|---|---|---|
| A — Take stock | 2 | 11 | 0 |
| B — Gates | 3 | 8 | 2 |
| C — How work gets done | 6 | 7 | 0 |
| D — Memory hygiene | 3 | 10 | 0 |
| E — Calibration | 3 | 9 | 1 |
| F — Nightly sweep | 0 | 7 | 6 |
| G — Propose then save | 6 | 6 | 1 |

No part was unanimously adopt or unanimously reject. The strongest consensus is on Part A (adapt, 11/13) and Part D (adapt, 10/13); Part F is the most split (reject as a standalone job 6, adapt/fold-in 7, adopt 0).

---

## Carried findings (at least 9 of 13)

### C-1 — Blocker, 13/13 — The prompt would govern the very files it changes, with no provenance marker or version pin; Rule zero becomes unenforceable after installation

**Carriers:** A1, A2, A3, A4, A5, A6, A7, A8, A9, A10, A11, A12, A13.
**Auditor findings:** A1 F13 (Major); A2 risks section; A3 risks section; A4 M-6 (Major); A5 F-5 (Major); A6 F-9 (Major); A7 OBS-01 (Blocker); A8 F-2 (Blocker); A9 risk 1; A10 B-01 (Blocker) and risk 1; A11 M-2 (Major); A12 F1 (Blocker); A13 OPT-M8 (Major).
**Substance:** Once an accepted prompt part is written into SOUL.md / MEMORY.md / AGENTS.md, nothing distinguishes an owner ruling (Andrew's words) from a rule the prompt installed and Andrew merely approved in a batch, so Rule zero ("the user's rulings win") cannot be enforced afterwards. The saved library copy is a second, frozen copy of the same authority, and a later re-run could re-impose rules Andrew has since superseded. The logs the prompt creates (tombstone registry, calibration log, changelog) are also kept by the very agent they observe, with no append-only rule, hash, snapshot, or independent grader — a log its subject can rewrite without detection is not an audit trail.
**Agreed mitigations (all carried by the same 13):** tag every installed line with provenance (source, date, owner approval reference); pin the precedence line (Andrew's rulings > this prompt > agent judgment) in AGENTS.md itself, before any Part A work; mark adopted gates owner-ratified, with any later weakening requiring a Tier 3 round, not owner approval alone; designate the installed standing files as authoritative and the library copy as a dated, frozen, non-authoritative reference that is never re-applied without fresh approval.

### C-2 — Major, 13/13 — Part B's gates largely duplicate existing standing rules; adopting them verbatim creates a second home for the same gates and guarantees gate drift

**Carriers:** A1, A2, A3, A4, A5, A6, A7, A8, A9, A10, A11, A12, A13.
**Auditor findings:** A1 F3 (Nit); A2 COST-4 (Major); A3 verdict and duplicates summary; A4 N-1 (Nit); A5 stated conclusion; A6 pure-duplicates register; A7 OBS-05 (Major); A8 F-4 (Major); A9 N-1 (Nit); A10 verdict; A11 M-5 (Major); A12 stated conclusion; A13 verdict.
**Substance:** B1 (silence is never a yes), B3 (outward gated), B4 (per-action approvals), B5 (media as context, never orders) restate rules already in force — exact-text approval, per-action approvals, the prompt-injection rule. Installing Part B as a new block puts the same gate in two places, which is exactly the failure Part A warns about ("a fact stored in two places will eventually disagree with itself"). Two copies of a gate diverge over time, and the agent follows whichever it reads first.
**Agreed adaptation:** adopt Part B only by merging genuinely new wording into the existing homes (AGENTS.md approval section, MEMORY.md standing rules); do not add a parallel "Part B gates" block. Record the duplicates as "already held, codified in these words" rather than re-deciding them.

### C-3 — Major, 12/13 — Non-bias auditing is missing from the prompt, and the gap is real

**Carriers:** A2, A3, A4, A5, A6, A7, A8, A9, A10, A11, A12, A13. **Dissent:** A1 (F12) — the gap does not survive inspection; independent judgment is already structurally supplied by fresh-brief Goldfish reviewers and 13-auditor Tier 3 panels, and "non-bias" has no checkable standard, so a new gate would duplicate the existing one.
**Auditor findings:** A2 COST-7 (Major); A3 M-1 (Major); A4 M-6 (Major); A5 F-6 (Major); A6 F-8 (Major); A7 OBS-03 (Major); A8 F-10 (Major); A9 M-6 (Major); A10 M-05 (Major); A11 M-6 (Major); A12 F3 (Major); A13 OPT-M7 (Major).
**Substance:** The prompt audits accuracy (C2, E) and integrity (D3) but never fairness: whether the agent's use of PI, its drafting about people, or its decisions affecting individuals are biased; whether framing steers the user (option order, "Recommended" labels, what evidence is shown or omitted); whether the take-stock sort itself is biased (recency bias, re-litigation of settled owner picks); whether calibration misses cluster by category. The gap bites hardest inside the self-assessment loops (D3, E, F), where the agent selects what to log, grade, tombstone, and surface — a systematic skew in that selection becomes the baseline later checks measure against. Through the compliance lens it also touches PIPEDA fair-and-lawful use and Law 25 automated-decision transparency.
**Form contested (no consensus on the fix):** fold bias-checking into the existing Tier 3 gate as a lens (A2, A10, A11); tag miss categories in the calibration log and check for clustering (A13, A7); add one line stating the case against the recommended option plus a log column for picks against the recommendation (A3); add a bias sample-check alongside the calibration log (A5); add a curation question to the weekly review ("was anything material not promoted, and why?") (A9); flag anything re-opening a settled decision in the inventory (A6). A1 would add at most one clause to the Tier 3 brief template. No auditor carried a standalone non-bias audit programme as the fix; A13 explicitly rejects a separate process.

### C-4 — Major, 12/13 — The calibration log (Part E) is a genuine, high-value addition — adopt it in bounded, independently-checked form

**Carriers:** A2, A3, A4, A5, A6, A7, A8, A9, A10, A11, A12, A13. **Dissent:** A1 (F9) — reject the log as the heaviest ceremony in the prompt; keep only the no-invented-baseline sentence.
**Auditor findings:** A2 verdict (Adapt, capped); A3 verdict (Adopt); A4 verdict (Adapt); A5 verdict (Adapt); A6 verdict (Adapt); A7 verdict (Adapt); A8 verdict (Adapt); A9 verdict (Adapt); A10 verdict (Adapt); A11 verdict (Adopt); A12 verdict (Adapt); A13 verdict (Adopt, highest-value part).
**Substance:** Nothing in current practice logs and grades predictions. The log is the only mechanism in either document that measures whether any adopted change actually works, and its no-retroactive-baseline rule (an invented "before" number is fabrication) is valuable on its own. But as written it is unbounded ("every checkable commitment"), self-graded, and has no entry criteria, no retention rule, no grading deadline, and no closure rule for outcomes that never land. The bounding and independence conditions are below-threshold findings (BT-E, BT-F) and are not carried; what is carried is the adoption itself, in adapted form: log only dated, checkable commitments with an outcome date and an observable outcome; cap retention; grade agent-owned outcomes only (see BT-G); start the log the day it is adopted with no backfilled baseline and no entries predating the start date.

### C-5 — Major, 11/13 — The nightly sweep (Part F) as a standalone new job duplicates existing scheduled work; reject it as a job, fold its duties into existing jobs

**Carriers:** A1, A2, A3, A6, A7, A8, A9, A10, A11, A12, A13. **Not carried by:** A4, A5 (neither raised F-duplication as a finding).
**Auditor findings:** A1 F10 (Major); A2 COST-1 (Major); A3 verdict (fold in); A6 F-7 (Major); A7 OBS-06 (Major); A8 F-8 (Major); A9 M-4 (Major); A10 M-06 (Major); A11 M-7 (Major); A12 F5 (Major); A13 OPT-M4 (Major).
**Substance:** The sweep's four lists (confused about / conflicting information / forgotten, buried, or stalled / needs proactive action) re-derive what the hourly hello@ mail watch, the ~6h side-chat quiet watch, the weekday grant discovery/importer sweeps, and the weekly FYG digest already surface. The prompt itself concedes most nights are empty. A second, overlapping sweep creates two sources of "what needs attention" that can disagree and double-surface items, training the user to ignore both — the outcome Part F itself warns against.
**Agreed adaptation:** do not create a new nightly cron. Fold the sweep's only non-duplicated duties — grading due calibration entries and tombstoning what died — into existing jobs, with a dedupe/seen-list rule against what the hourly and ~6h watches already reported, and scope the sweep's sources to memory and task state (not mail, which the hourly watch owns).

### C-6 — Major, 13/13 — Part F's "surface at a time the user is awake" conflicts with the standing 24/7 no-quiet-hours rule

**Carriers:** A1, A2, A3, A4, A5, A6, A7, A8, A9, A10, A11, A12, A13.
**Auditor findings:** A1 F10; A2 COST-9 (Nit); A3 M-4 (Major); A4 M-8 (Major); A5 F-8 (Nit); A6 F-7 (Major); A7 OBS-06 (Major); A8 F-8 (Major); A9 M-4 (Major); A10 M-04 (Major); A11 M-7 (Major); A12 F5 (Major); A13 OPT-M4 (Major).
**Substance:** Andrew takes messages 24/7; the old 09:00–21:30 window is gone, and the hourly mail watch reports "whenever it is found, any hour". "Awake" is not a condition the agent can verify, and a sweep that defers surfacing to an undefined wake window either delays time-sensitive items (security events, money mail) or invents a window, silently changing a settled user ruling. Under the prompt's own rule zero, the user's ruling wins, so the timing clause loses.
**Agreed adaptation:** drop the awake-timing clause entirely; keep "surface only what genuinely matters" as a selectivity rule, reconciled against the existing always-surface / do-not-surface lists, under the 24/7 rule.

### C-7 — Blocker, 10/13 — The weekly snapshot spot-check (Part D, rule 3) has no known-good snapshot; the first snapshot would bless current state, errors included, and the check is circular

**Carriers:** A1, A2, A4, A6, A7, A8, A9, A10, A12, A13. **Not carried by:** A3, A5, A11 (each adopts D3 without raising the baseline problem).
**Auditor findings:** A1 F8 (Major); A2 COST-2 (Major); A4 M-2 (Major); A6 F-2 (Blocker); A7 OBS-04 (Major); A8 F-1 (Blocker); A9 B-1 (Blocker); A10 M-07 (Major); A12 F9 (Major); A13 OPT-M5 (Major).
**Substance:** D3 presupposes a "known-good snapshot" that does not exist anywhere in Musey's layout, and the prompt never defines what makes a snapshot known-good, who creates it, when, or how its goodness is established. The only way to create the first snapshot is to copy live memory — which is merely current, not known-good — so any drift, error, or stale fact already in MEMORY.md would be frozen in as the baseline and all future comparisons would certify it. There is also no snapshot-refresh rule: every legitimate approved edit after the snapshot date reads as "unrecognized", so within weeks the check floods false positives and gets abandoned. Creating a snapshot also manufactures a second home for the same facts, contradicting D1. **D3 must not be adopted as written.** The carried position is: do not adopt D3 until a baseline is built by an owner-reviewed audit of live memory (or explicitly accepted as "current state, unvalidated" with that limitation recorded), with a defined refresh rule (refreshed immediately after any approved memory change), versioned/dated, stored outside the files it checks, and scoped to slow-changing files if adopted at all. A9 and A13 also offer a cheaper salvage: redefine it as a manual weekly read-through of recent changes against their sources, with no snapshot artifact.

### C-8 — Major, 10/13 — Checkpointing long jobs (Part C, rule 4) is a genuine addition — adopt it, with a format and a retention rule

**Carriers:** A1, A2, A3, A4, A6, A7, A8, A9, A12, A13. **Not carried by:** A5, A10 (did not address C4); A11 (verdict ADOPT for Part C but on duplication/reinforcement grounds, not as a genuine addition).
**Auditor findings:** A1 (adopt the habit, drop the progress record); A2 verdict (Adopt); A3 verdict (Adopt); A4 verdict (Adapt); A6 F-14 (Nit, reuse existing records); A7 OBS-07 (Major, needs a schema); A8 F-12 (Nit, needs retention/cleanup); A9 verdict (Adapt, task-state home); A12 (adopt as written); A13 verdict (Adapt, genuine extension).
**Substance:** Current practice has no standing checkpoint format for long deliverables, so a crash or interruption restarts from zero. Building one section at a time, saving each finished section and a progress record, is the only part of the prompt that addresses interruption and resumption. But "a progress record" is unspecified: no format, location, per-section status, or verification, and no retention rule — so a checkpoint only its author can interpret is a private note, and stale checkpoints accumulate as workspace litter.
**Agreed adaptation:** adopt as a principle with a minimal schema (section list, per-section status and verification by hash or live check, a single current-checkpoint pointer), reusing existing progress records where they exist (audit round logs, decisions logs) rather than inventing parallel ones, and deleting or archiving the checkpoint when the deliverable is accepted.

### C-9 — Major, 10/13 — Part G's prompt-library save creates a second, stale source of truth; strip it, or freeze and version it — never treat it as live

**Carriers:** A1, A2, A3, A6, A7, A8, A9, A11, A12, A13. **Not carried by:** A4, A5, A10.
**Auditor findings:** A1 F11 (Nit, cut it); A2 COST-11 (Nit, adopt only in limited form); A3 N-1 (Nit, needs date/version stamp); A6 F-9 (Major, designate the authoritative copy); A7 OBS-09 (Nit, link to changelog lines); A8 F-9 (Major, needs version/"written against"/review-or-retire); A9 (reject the library save); A11 M-2 (Major, frozen reference only); A12 F4 (Major, save the adopted set versioned or save nothing); A13 OPT-N4 (Nit, duplicates the custom-skills home).
**Substance:** Part G saves the prompt in a library while also installing its rules into the standing files — two homes for the same content, violating the prompt's own D1 rule. The library copy has no version, no expiry, no link to the changelog, and no statement of which parts were adopted, adapted, or rejected. A future reuse re-applies the whole prompt, including parts the owner rejected in this round. It also duplicates the existing custom-skills home for reusable playbooks.
**Agreed adaptation:** strip the library save from the adoption set, or, if anything is saved, save the adopted set as actually installed (not the original prompt), versioned, dated, linked to the changelog, marked with which parts were rejected, and labelled as a starting draft, never a live rule file. If the rules prove reusable, file them as a custom skill in the existing home.

### C-10 — Major, 11/13 — Adopt Part G's dated one-line changelog of every edit (with a named home and format)

**Carriers:** A2, A3, A4, A5, A6, A7, A8, A9, A10, A11, A13. **Not carried by:** A1 (F11, cut it as duplicating daily notes/decisions logs); A12 (use the existing decisions-log discipline, not a new list).
**Auditor findings:** A2 verdict (Adopt); A3 verdict (Adopt); A4 verdict (Adopt) and N-3 (Nit, name its home); A5 verdict (Adopt); A6 F-15 (Nit, own file, append-only, never backfill); A7 verdict (Adopt) and OBS-09 (Nit, link each line to the prompt version); A8 F-11 (Nit, one file, one format, batch trivial edits); A9 N-3 (Nit, batch level only); A10 verdict (Adopt); A11 verdict (Adapt); A13 verdict (Adapt).
**Substance:** A dated changelog of edits to the governed files is the record that makes drift detectable, and it is the evidence backbone everything else writes into. Current practice has decisions logs and daily notes, but no single changelog of edits to the standing files themselves.
**Agreed adaptation:** one file, one line format, append-only, never backfilled; each line linked to the prompt version that authorised the edit; trivial edits batched into one line; reconcile with the existing MEMORY.md anchor-and-recount append rules rather than adding a parallel convention. A9 would keep it batch-level only; A6 and A8 require it to live outside MEMORY.md.

### C-11 — Major, 13/13 — Tombstoning what dies (Part D, rule 2) is a genuine gap — adopt it in adapted form

**Carriers:** A1, A2, A3, A4, A5, A6, A7, A8, A9, A10, A11, A12, A13.
**Auditor findings:** A1 F7 (Major, fold into daily notes); A2 COST-5 (Major, section in decisions log); A3 verdict (Adopt, registry); A4 verdict (Adapt); A5 verdict (Adapt, no PI values in tombstones); A6 verdict (Adapt, prospective only); A7 verdict (Adopt, registry); A8 F-6 (Major, fixed location/format/archive); A9 M-3 (Major, one home, scoped to rules/projects/commitments); A10 verdict (Adapt); A11 verdict (Adopt); A12 (in-place dated line); A13 verdict (Adapt).
**Substance:** Nothing in current practice provides a visible dead-facts record, so the registry genuinely adds hygiene: dead things stay visibly dead, and a dead ruling cannot be silently resurrected. The "same day" cadence matches the existing same-day journaling of overrides.
**Form contested (no consensus on the home):** a separate registry file (A3, A7, A8, A10, A11, A13) vs. folded into existing records — daily notes (A1), a section in the decisions log (A2), a `## Tombstones` section in AGENTS.md with MEMORY.md facts tombstoned in place (A9), or an in-place dated "superseded" line at the fact's home (A12). A5 adds a compliance condition: a tombstone records that a fact died, when, and what replaced it by reference, never the deleted PI value itself, and a tombstone for erased PI is itself erased on request. A4 adds: allow "replaced by: none" as a valid value. A6 adds: prospective only, with the first line stating its start date and that nothing earlier is covered; do not backfill.

### C-12 — Major, 12/13 — State decays, say so (Part D, rule 4): adopt/codify decay-dating and the present-as-unverified clause

**Carriers:** A1, A2, A3, A4, A5, A6, A7, A8, A9, A11, A12, A13. **Not carried by:** A10 (did not address D4).
**Auditor findings:** A1 verdict; A2 verdict; A3 verdict; A4 verdict; A5 verdict; A6 verdict (and pure-duplicates register, which lists D4 as already practiced); A7 verdict (and explicit no-finding: consistent with existing dated practice); A8 verdict; A9 N-2 (Nit, adopt only the present-as-unverified clause); A11 verdict; A12 verdict; A13 compounding set.
**Substance:** "Anything that can go stale carries its date; if it cannot be confirmed still true, present it as unverified, not as fact." Several auditors (A6, A7, A9) note the dating half is already standard practice in MEMORY.md — this is codification as much as adoption — while the present-as-unverified clause is the genuinely new half. Adopt as a one-line rule: a dated fact past its confirmation date is presented as unverified, not as fact.

### C-13 — Major, 13/13 — Part A: adopt the take-stock inventory as a one-off (or delta-only) exercise, reusing the existing file map; do not re-sort or restructure lived-in layers

**Carriers:** A1, A2, A3, A4, A5, A6, A7, A8, A9, A10, A11, A12, A13.
**Auditor findings:** all 13 verdicts (A5 and A11 Adopt; the rest Adapt).
**Substance:** A one-time inventory of where instructions and context live is useful and cheap, and the "lived-in is never rebuilt; audited, tidied, and extended, only with approval" protection is valuable. But the full re-inventory duplicates work the current-practice extract already contains, and the seven-kind re-sort (identity, judgment, rules, durable facts, current state, task state, procedures) is relabeling, not work — every kind already has a home, and restructuring a lived-in layer to fit the taxonomy would violate the prompt's own lived-in rule.
**Agreed adaptation:** run the inventory once as a report, not as edits; reuse the extract as the Part A inventory and audit only the gaps (layers marked template, stale, or missing); map the seven kinds onto existing homes as a routing guide, not a file layout; record the mapping in the daily notes; date-stamp the baseline and state its refresh trigger in the inventory itself. The re-sort/restructure itself is a below-threshold finding (BT-I) and is not carried.

---

## Below-threshold findings (fewer than 9 of 13 — not carried)

These were raised by one or more auditors but did not reach the 9-of-13 threshold. They are recorded here so Andrew can see them; they are not carried findings and nothing in them is decided by this audit. The Blockers in this section are the most important non-carried items: each was rated Blocker by at least one auditor but did not carry.

### Below-threshold Blockers

**BT-A — Blocker, 6/13 — Gate 2 read literally requires the user's name to be shown first for every routine use, including standing recurring uses.**
Carriers: A1 (F1), A3 (M-3), A6 (F-3, F-4), A11 (M-4), A12 (F2), A13 (OPT-M3). Not carried by A2, A4, A5, A7, A8, A9, A10. A12 rates it Blocker: "show the name first every time" applied literally would demand an approval round-trip for the documentation footer authorship, the legal-name rule for applications, and every cron mail-watch surface that includes a name — producing either approval fatigue or silent non-compliance. A6 adds that the blanket name rule conflicts with per-context name-variant rules (legal name in applications, professional name elsewhere). The carried finding C-2 covers the duplication; this one covers the approval-fatigue hazard specifically.

**BT-B — Blocker, 2/13 — Gate 3's "unless that exact kind of send was approved in writing" conflicts with per-action approvals.**
Carriers: A4 (B-1, Blocker), A11 (M-3, Major). A4: standing kind-approval is not per-action approval, and an "approved in writing" gate weakens the safety gate it sits inside, because a single written approval would retire a per-action check forever; A4 would delete the "unless" clause outright. A11: drop it or narrow it to machine-to-machine, non-user-name sends. Note A3 takes the opposite view: Gate 3's written-approval carve-out is the right shape and should be mirrored in Gate 2.

**BT-C — Blocker, 2/13 — "The gates do not bend" conflicts with the owner's right to waive a gate for one request.**
Carriers: A3 (B-1, Blocker), A11 (N-1, Nit). The owner already has an established one-request waiver (the /noaudit flag, which skips the CPA audit for that request only) and a standing rule that his overrides are journaled. A3: without an owner-waiver carve-out, Part B must not be adopted. A11: state explicitly that /noaudit survives, applies to the Core Process Auditing audit only, and never waives a Part B gate.

**BT-D — Blocker, 5/13 — Part A has no verified lived-in vs template classification, so "template layer is fair game to write properly" can silently overwrite lived-in state.**
Carriers: A6 (F-1, Blocker), A1 (F2), A3 (M-2), A11 (N-3), A13 (OPT-M8). The extract lists all files as lived-in; every file the agent has is a file the user has lived in, so the "fair game" clause invites a future session to reclassify a lived-in layer as template and rewrite it. The carried finding C-13 covers the inventory as a report; this one covers the classification hazard specifically. Agreed mitigation if adopted: the owner must classify each layer in writing before any write, and the classification itself must be shown to the user and confirmed.

**BT-E — Blocker, 4/13 — The calibration log is self-graded, with no independent check.**
Carriers: A10 (B-01, Blocker), A4 (M-6), A7 (OBS-03), A12 (F3). A log the agent grades itself has one structural failure mode: it grades generously on its own calls, and a systematic skew in selection, grading, or surfacing is invisible to the log. Mitigations proposed: a periodic fresh-reader spot-check in the Goldfish pattern (A10, A4), independent re-grading of a sample, stratified by category (A7), and a column recording who graded each entry and whether the entry is self-graded or independently checked (A12). Note A10: Tier 3 as built audits subordinate agents' deliverables, not Musey's own predictions, so the check must be a new consumer of that pattern.

**BT-F — Blocker, 4/13 — The nightly sweep leaves no run record; an empty sweep is indistinguishable from a sweep that never ran.**
Carriers: A7 (OBS-02, Blocker), A4 (M-7), A8 (F-8), A13 (OPT-N3). "Empty is a valid result" is only verifiable if an empty run is recorded. Mitigation: a dated run log or heartbeat ("sweep ran, 0/0/0/0") on every scheduled sweep, so a silent or failed run is distinguishable from an empty one.

**BT-G — Blocker, 1/13 — Part E must land before any behaviour change, or the value of those changes is unmeasurable by the prompt's own no-retroactive-baseline rule.**
Carrier: A13 (OPT-B1, Blocker). The prompt's own anti-fabrication rule means nothing adopted before the log starts can be measured, so the recommended adoption order is: precedence line, lean calibration log, then everything else. The ordering question is contested (see the adoption-order section below); this Blocker is below threshold and is not carried, but it is the only Blocker that concerns ordering rather than content.

### Below-threshold Majors

**BT-H — Major, 6/13 — The calibration log (Part E) is unbounded: no entry criteria, no retention rule, no grading deadline, no closure rule for outcomes that never land.**
Carriers: A2 (COST-3), A4 (M-3, M-4), A7 (OBS-03), A8 (F-5), A9 (M-5), A10 (M-01). Entry criteria: log only checkable commitments with an outcome date and an observable outcome, with the outcome stated at entry time; record an entry at commitment time, before the outcome is known. Grading deadline: grade on the outcome date, within 24 hours, with a late flag, or ungraded entries accumulate and the log becomes a list of open bets. Closure: close entries whose outcomes are no longer observable (scope ended, user changed direction, outcome unobservable) as "not gradeable" with the reason, rather than leaving them open. Retention: periodic rollup and archive (by size or date) so the log stays a working tool.

**BT-I — Major, 6/13 — "Take the whole task" (Part C, rule 1) conflicts with per-action approvals and staged gates unless it is scoped.**
Carriers: A2 (COST-8), A3 (M-6), A5 (F-11), A6 (F-5), A12 (F7), A13 (OPT-M6). Two hazards: it hides intermediate choices (the user approves the outcome without seeing the decisions), and it collides with the EGM section-by-section gates and the Tier 3 pre-acceptance audit (a subordinate cannot be handed a whole task whose gates are owned elsewhere). Mitigation: adopt C1 only in itemized form — the proposal names each gated step and its approval separately, and approval of a proposal does not approve the gated steps inside it; scope it to ungated work, and re-check PI at each PI-touching step, not once at proposal time (A5).

**BT-J — Major, 5/13 — D1 "one home per fact" conflicts with deliberate multi-layer duplication (MEMORY.md + daily notes + people pages).**
Carriers: A3 (M-5), A6 (F-6), A8 (F-7), A9 (M-2), A13 (OPT-N1). The layout is a deliberate two-layer design (raw daily notes plus curated MEMORY.md) with intentional duplication across the curated and people pages. Adopt D1 only as "one authoritative home per fact kind", with the curated home recorded per fact class, not as a consolidation.

**BT-K — Major, 4/13 — The tombstone registry contradicts D1's own one-home rule (it creates a second home for facts whose home is elsewhere).**
Carriers: A1 (F7), A2 (COST-5), A9 (M-3), A12 (F6). The carried finding C-11 adopts tombstoning; this one is the specific internal contradiction, and its fix is the form question (fold into existing records or tombstone in place) — see the contested-findings section.

**BT-L — Major, 4/13 — Part A last-changed dates do not exist and would have to be invented, contradicting Part E's own anti-fabrication rule.**
Carriers: A4 (M-1), A3 (N-2), A6 (F-11), A9 (N-5). There is no mechanism that records when a layer last changed, and the files themselves contain no change history. Mitigation: mark "last changed: unknown (no record)" where unrecorded, or use file modification times labelled as such (and note that a rewritten file's mtime is the copy date, not the edit date). Do not fill the gap with a plausible date.

**BT-M — Major, 4/13 — The seven-kind re-sort in Part A is relabeling ceremony; reject the restructure.**
Carriers: A1 (F2), A6 (F-16), A8 (F-3), A9 (M-1). A re-sort that moves facts between homes creates the two-place-fact problem the prompt warns about, and the inventory itself decays on contact unless it carries a refresh trigger, an owner, and a single home. A6 adds that the "judgment" kind has no existing home (the remedy is an AGENTS.md section, or leave it unadopted). The carried finding C-13 adopts the inventory as a report; this one rejects the restructure.

**BT-N — Major, 4/13 — "Reconcile before retry" (C3) is a genuine gap, not a duplicate — contested.**
Carriers: A1 (F4), A4 (verdict), A6 (verdict), A13 (verdict). Dissenters: A2, A7, A8, A11, A12 (each says it duplicates the existing verify-the-confirmation-step rule). See the contested-findings section.

**BT-O — Major, 6/13 — "Every number carries its meaning" (C6) is a genuine gap, not a duplicate — contested.**
Carriers: A1 (F5), A3, A4, A9 (N-4), A10, A13 (OPT-N2). Dissenters: A2, A6, A7, A11, A12 (each says it duplicates existing verification rules). See the contested-findings section.

**BT-P — Major, 3/13 — B1 ("silence is never a yes"; "you decide" is a judgment call, not approval) is the highest-ROI single line in the prompt and is genuinely new — contested.**
Carriers: A1 (verdict), A2 (verdict), A13 (OPT-M2). Dissenters: A3, A4, A6, A7, A8, A11, A12 (each says B1 duplicates per-action approval). See the contested-findings section.

**BT-Q — Major, 2/13 — Part G's propose-then-save bypasses Tier 3/EGM for standing-rule changes; owner approval alone is not sufficient for changes to the agent's own governing files.**
Carriers: A1 (F13), A11 (M-1). A change that touches a standing rule must go through a fresh-brief Goldfish review, and a change to the audit process itself must go through Tier 3. A11 adds that Part G has no stopping or convergence rule for the adoption loop and should be bounded by the existing convergence rule (two consecutive clean rounds or owner stop).

**BT-R — Major, 1/13 each — Compliance-only findings (auditor 5).**
- F-1: a tombstone recording "what it was" conflicts with the right to erasure; record that a fact died, when, and what replaced it by reference, never the deleted PI value itself (A5).
- F-2: Gate 2 does not distinguish sensitive PI or separate consent per purpose (Law 25); adapt the wording to name sensitive PI, require express consent, and record consent per purpose (A5).
- F-3: the outward gate omits CASL identification and unsubscribe requirements, and standing written approvals age without a re-confirmation point (A5).
- F-4: there is no consent-withdrawal propagation rule; add one (withdrawn consent tombstoned the same day, use stops, the stop is confirmed) (A5).
- F-5: the prompt would govern the very files holding its own PI/consent gates; pin those gates outside the self-editable set, or require gate changes to be presented separately with a compliance-impact note (A5; folded into C-1 as a cited instance).

**BT-S — Major, 1/13 each — single-auditor Majors.**
- The prompt does not reach the 11 subordinate agents (clean memory by design); scope any install to Musey's own files (A6 F-10).
- Item-by-item approval of ~20 items plus Gate 2 creates approval fatigue; batch the duplicates, vote only the new/risky items (A12 F8).
- The sweep's silent tombstoning conflicts with propose-then-save and per-action approval; tombstones must be approval-queued (A10 M-03).
- Agent predictions and user/third-party-dependent outcomes are not separated in the log; grade only agent-owned outcomes as HIT/MISS and record user/third-party outcomes as landed/not-landed without a grade (A10 M-02).
- The calibration log could be cited as evidence of a solution, bypassing the proven-only and flawless-run standard; label it self-graded, not proof (A12 F10).
- Part G's library copy plus the installed rules are two homes; the installed standing files are authoritative (A6 F-9; folded into C-1/C-9 as a cited instance).

### Below-threshold Nits

**BT-T — 3/13 — The changelog (Part G) has no stated location or format.**
Carriers: A4 (N-3), A6 (F-15), A8 (F-11). Mitigation: one file, one line format, a major/minor distinction, and a stated home outside MEMORY.md.

**BT-U — 2/13 — Flagging upstream issues (C5) needs a source citation and a living record.**
Carriers: A4 (N-2), A8 (F-13). A12 adds that the pre-build sequencing half of C5 is pure process cost and should be dropped (F11).

**BT-V — 1/13 each — single-auditor Nits.**
- The gates add control but no gate log; approvals, refusals, and "you decide" calls leave no trace (A7 OBS-05).
- Part A "never rebuilt" is absolute and could block correction of a corrupted layer; add an exception (A4 N-5).
- Gate 2's "name" is too vague to be checkable (A4 N-6).
- Part G has no stopping/convergence rule for the adoption loop (A11 N-2).
- Part E's "structurally better" wording softens the proven-only rule; use "installed, ungraded" (A6 F-13).
- The weekly snapshot duplicates all PI and needs retention/safeguarding limits; the sweep is a new background use of PI with no stated purpose or PI screen; calibration entries must minimise PI; library entries and changelog lines must contain no PI, names, or values (A5 F-7, F-8, F-9, F-10).
- Grading duplicates Tier 3 grades on audit outcomes; cite the audit result, do not self-grade again (A10 N-01).
- The no-retroactive-baseline rule does not say whether past claims may be entered (A10 N-02).
- The sweep has no cap on grading work per night (A10 N-03).
- C6 needs scoping to figures supporting a decision, claim, or payment, and a derivation format (A12 F12; A7 OBS-08).

---

## Contested findings (auditors split; no consensus)

**K-1 — C3, reconcile before retry: genuine gap (A1, A4, A6, A13) vs duplicate of verify-the-confirmation-step (A2, A7, A8, A11, A12).**
The four carriers say the confirm step is about single actions while C3 covers repeated actions and the naked-position failure mode (an action that may already have taken effect). The five dissenters say the same rule is already in force in different words. Neither side reaches 9.

**K-2 — C6, every number carries its meaning: genuine gap (A1, A3, A4, A9, A10, A13) vs duplicate (A2, A6, A7, A11, A12).**
The six carriers say it is a cheap, checkable rule that is not written down anywhere, and that it is what makes a calibration entry gradeable. The five dissenters say it duplicates existing verification rules. Neither side reaches 9; the carriers are one short of the threshold. If adopted, all carriers agree it should be tightened into a template (figure, what it measures, derivation, as-of date) or scoped to decision-relevant figures, and A9 would apply it specifically as a memory-entry rule (numbers entering MEMORY.md carry source and derivation).

**K-3 — B1, silence is never a yes: genuinely new and highest ROI (A1, A2, A13) vs duplicate of per-action approval (A3, A4, A6, A7, A8, A11, A12).**
The three carriers say the "you decide is a judgment call, not approval for a gated action" sentence is not in current practice and resolves real ambiguity. The seven dissenters say per-action approval already covers it. The dissenters outnumber the carriers 7 to 3; this is the only contested item where the duplicate side is the larger side.

**K-4 — Tombstone form: separate registry file (A3, A7, A8, A10, A11, A13) vs folded into existing records (A1, A2, A9, A12).**
Adoption itself is carried 13/13 (C-11); the home is not. The registry side wants a fixed location, format, and archive rule. The folded side says a registry is a third home violating D1 and that append discipline is a live failure mode (decisions-log entries M-03, M-13, M-23, M-33, M-43, N-07, N-17, N-27 were clobbered by bad anchors across rounds 29–31). A4, A5, and A6 do not specify a home.

**K-5 — Calibration log: adopt (12) vs reject (A1).**
A1's dissent is that the log is the heaviest ceremony in the prompt and that a per-entry cost on every commitment is a standing obligation with no expiry. The 12 carriers adopt it in bounded form. The dissent is about cost, not about the log's value as a measurement tool.

**K-6 — Non-bias gap: address it (12) vs already covered (A1).**
A1's dissent is that independent judgment is already structurally supplied by fresh-brief Goldfish reviewers and 13-auditor Tier 3 panels, and that "non-bias" has no checkable standard. The 12 carriers agree the gap is real but disagree on the fix (see C-3).

**K-7 — Adoption order: no consensus.**
A13 (precedence line → calibration log → B1 → tombstones → C3/C4/C6 → D4 → changelog; calibration before any behaviour change, Blocker OPT-B1, below threshold). A8 (version pin/changelog first → gate consolidation → D → E bounded → C checkpointing → A last as dated baseline). A2 (G → C4/C3 → B delta → D1/D4 → D2 as a section → capped E → A as reuse → F folded). A4 (G changelog → E → D → A → C → F → B last). A3 (A inventory as a proposal → B gates with carve-outs → C with checkpoint sentence → D → E → F last, G throughout). A6 (9 steps: classify → read-only inventory → grandfather approvals → additive files → safe rules → snapshot baseline → fold F → scope → authoritative copy). A10 (entry template → independent grading check → tombstone with approval → sweep scoped → D3 last). A11 (merge B → install D+E → fold F → A inventory → G adapted; bound by the convergence rule). A12 (provenance first → duplicates as one owner-confirmed batch → new items item-by-item with mitigations → rejects). A5 (B gates first → G → A+D1/D4 → C+E → F+D3 last → non-bias check). A9 (A inventory → D1 narrowed → D2 scoped → D4 clause → C6 memory-entry → E narrowed → weekly spot-check redefined → G batch changelog). The one point on which the orders converge: provenance/precedence work comes before any Part A inventory work (A8, A12, A13).

---

## Recommendations (what the carried findings support — for Andrew's decision)

Nothing in this section decides a carried finding. Each recommendation states which carried finding supports it and what remains for Andrew to decide. The adoption set below is the auditors' consensus view; the owner decides what is carried and what is adopted.

### Adopt / adapt / reject per prompt part

**Part A — Take stock: ADAPT (11 adapt, 2 adopt, 0 reject).**
Adopt the one-off inventory as a report (C-13), reusing the extract as the Part A inventory and auditing only the gaps. Adapt the seven-kind taxonomy into a routing guide mapped onto existing homes, not a file layout. Reject the restructure/re-sort (below threshold, BT-M) and the "template layer is fair game" clause as written (below threshold, BT-D); the owner must classify each layer in writing before any write. Last-changed dates are marked "unknown (no record)" where unrecorded (below threshold, BT-L).

**Part B — Gates: ADAPT (8 adapt, 3 adopt, 2 reject).**
Adopt Part B only by merging genuinely new wording into the existing homes (C-2); do not add a parallel gates block. The genuinely new candidates are B1's "you decide" clarification (contested, K-3: 3 say new, 7 say duplicate) and a narrowed Gate 2 (below threshold, BT-A). The standing-approval carve-out in Gate 3 is contested (BT-B: A4 would delete the "unless" clause; A3 would mirror it into Gate 2). The "gates do not bend" line needs an owner-waiver carve-out (below threshold, BT-C).

**Part C — How work gets done: ADAPT (7 adapt, 6 adopt, 0 reject).**
Adopt C4 checkpointing with a schema and a retention rule (C-8). C3 and C6 are contested (K-1, K-2) and are owner decisions: adopt as one-liners if Andrew agrees they are gaps, or record as already-held if he agrees they duplicate. Adopt C1 only in itemized form, with gated steps named and approved separately (below threshold, BT-I). C2 is a duplicate of the existing concrete verification standard (hash, commit, live measurement); keep the current enumerated methods, not the prompt's vaguer "real evidence" wording (A4 M-5).

**Part D — Memory hygiene: ADAPT (10 adapt, 3 adopt, 0 reject).**
Adopt tombstoning in adapted form (C-11) — the home is an owner decision (K-4). Adopt/codify decay-dating and the present-as-unverified clause (C-12). Adapt D1 to "one authoritative home per fact kind" (below threshold, BT-J). Do not adopt D3 as written (C-7): no spot-check until an owner-reviewed baseline exists with a refresh rule. The non-bias curation question ("was anything material not promoted, and why?") is one candidate form for closing C-3.

**Part E — Calibration: ADAPT (9 adapt, 3 adopt, 1 reject).**
Adopt the log in bounded, independently-checked form (C-4). The bounding and independence conditions (BT-H, BT-E) are below threshold and are owner decisions. A1's dissent (reject the log, keep only the no-baseline sentence) is recorded in K-5.

**Part F — Nightly sweep: ADAPT as fold-in / REJECT as a standalone job (7 adapt, 6 reject, 0 adopt).**
Reject the standalone nightly job (C-5). Fold its only non-duplicated duties (grading due calibration entries, tombstoning what died) into existing jobs with a dedupe/seen-list rule, scoped to memory and task state. Drop the awake-timing clause (C-6). Require a run heartbeat so an empty run is distinguishable from a missed run (below threshold, BT-F).

**Part G — Propose then save: ADAPT (6 adapt, 6 adopt, 1 reject).**
Adopt the dated one-line changelog (C-10) with a named home and format. Strip the prompt-library save, or save only the adopted set as installed, versioned, dated, and frozen (C-9). Gate-touching proposals must go through a fresh-brief Goldfish review, and changes to the audit process itself through Tier 3 (below threshold, BT-Q).

### Adoption order (synthesis of the auditors' orders; order itself is contested, K-7)

The orders converge on one point: provenance/precedence work comes before any Part A inventory work. The synthesis, ordered by dependency:

1. **Precedence and provenance first (C-1).** Pin the precedence line (Andrew's rulings > this prompt > agent judgment) in AGENTS.md itself; start tagging installed lines with source, date, and owner approval reference. No Part A work before this.
2. **Part A inventory as a report (C-13).** One-off, delta-only, reusing the extract; owner verifies the lived-in vs template classification in writing; last-changed dates marked unknown where unrecorded.
3. **Duplicates as one owner-confirmed batch (C-2).** Record B1, B3, B4, B5, C2, D1 core, and G propose-first as already held, with their existing homes named. No vote on each; one confirmation.
4. **New items item-by-item, with the carried mitigations (C-4, C-8, C-11, C-12).** Calibration log (bounded, independently checked), checkpointing (schema + retention), tombstoning (form per K-4), decay-dating. The contested items (C3, C6, B1) are presented as owner decisions, not batched with the duplicates.
5. **Gates merged last, or not at all (C-2, BT-A, BT-B, BT-C).** Only the delta wording goes in, after the owner decides the Gate 2 narrowing, the Gate 3 clause, and the owner-waiver carve-out.
6. **Fold F, do not adopt D3 (C-5, C-6, C-7).** Sweep duties folded into existing jobs; no new cron; D3 deferred until an owner-reviewed baseline exists.
7. **Changelog throughout (C-10).** The dated changelog records every edit from step 1 onward.

Note the ordering dissent: A13 would put the calibration log before any behaviour change (below threshold, BT-G, Blocker) so the changes are measurable; A8 would put the version pin and changelog first and the inventory last as a dated baseline; A4 would put B last. The synthesis above follows the majority dependency order, not A13's measurement-first order.

### Placement (where each adopted part lands)

- **AGENTS.md:** the precedence line; the merged gate delta (B1 clarification if adopted; narrowed Gate 2 if adopted); C3, C6, C4, and the tombstoning line if folded in; the changelog discipline; the "installed, ungraded" wording for new rules (A6 F-13).
- **MEMORY.md append rules:** the narrowed D1 (one authoritative home per fact kind); the C6 memory-entry rule (numbers entering MEMORY.md carry source and derivation, A9 N-4); the present-as-unverified clause (C-12).
- **New files, only if Andrew approves them:** a calibration log file (one home, dated entries, outcome date and observable outcome stated at entry); a tombstone record (form per K-4, or in-place lines); a changelog file (one file, one line format, append-only, never backfilled, outside MEMORY.md).
- **Not created:** no new nightly cron; no prompt-library file (C-9); no snapshot artifact unless D3 is ever adopted (C-7); no separate non-bias audit programme (C-3).
- **Reuse existing homes:** if the rules prove reusable elsewhere, file them as a custom skill in the existing home, not as a new prompt library (A13 OPT-N4, A2 COST-11).

### Optimization suggestions for the adopted set (from the auditors)

1. **One home per rule, enforced by the provenance tag.** Every adopted line carries source, date, and approval reference, so a future read can tell an owner ruling from a prompt-installed rule (A12, A13).
2. **Adopt the delta, not the whole prompt.** The prompt is a menu; the adopted set is the handful of genuinely new, cheap rules (B1, C3, C6, D1, D4, the no-baseline sentence) plus the three genuine additions (tombstoning, calibration log, checkpointing) — nothing else enters the standing files (A1, A2).
3. **Batch the boring, vote the risky.** Duplicates go to Andrew as one owner-confirmed batch; only the new or risky items get an item-by-item vote (A12 F8).
4. **Cap everything append-only.** The calibration log, tombstone record, and changelog each get a retention/archive rule (by size or date) and a closure rule for entries that never land, so none of them compounds without bound (A2, A8).
5. **Heartbeat over silence.** Every scheduled sweep writes a dated run record even when empty, so a missed run is distinguishable from an empty one (A7, A13).
6. **One snapshot reused everywhere.** If a baseline is ever built, it serves as the Part A inventory snapshot, the D3 comparison point, the changelog reference, and the known-good copy for the logs — never a separate snapshot per check (A7).
7. **Fold, don't add, scheduled work.** No new cron is created for the sweep; its duties fold into existing jobs with a dedupe rule (A2, A6, A12).
8. **Log the empty and the negative.** The calibration log records misses as plainly as hits and notes when a category has zero entries, so absence is visible rather than assumed (A7).
9. **Self-checks checkable by someone else.** Every self-assessment loop gets an independent re-grade path (sampled, stratified, fresh-brief) before it is relied on (A7, A10, A12).
10. **Sunset review at ~30 days.** After a month, remove any adopted rule that never fired or only generated noise, and record the removal in the changelog (A12).
11. **Scope any spot-check to slow-changing files** if D3 is ever adopted, and automate a cheap hash/diff check rather than a manual read (A2, A13).
12. **Do not re-audit what already passed.** The adopted set is not re-litigated in later rounds; only its graded outcomes are reviewed (A3).

---

## Auditor reports index

All under `~/workspace/your_files/grown-not-rebuilt-audit/round1-auditors/` (13 files, 13 unique md5 hashes, 52,933 words total):

| # | Lens | File |
|---|---|---|
| 1 | Contrarian/YAGNI | `auditor-1-contrarian-yagni.md` |
| 2 | Cost and scale | `auditor-2-cost-scale.md` |
| 3 | Buyer trust | `auditor-3-buyer-trust.md` |
| 4 | Deadline and evidence accuracy | `auditor-4-deadline-evidence-accuracy.md` |
| 5 | Compliance (CASL, PIPEDA, Law 25) | `auditor-5-compliance.md` |
| 6 | Migration and backward compatibility | `auditor-6-migration-backward-compatibility.md` |
| 7 | Observability | `auditor-7-observability.md` |
| 8 | Long-term maintenance | `auditor-8-long-term-maintenance.md` |
| 9 | Memory-hygiene fit | `auditor-9-memory-hygiene-fit.md` |
| 10 | Calibration and nightly-sweep feasibility | `auditor-10-calibration-nightly-sweep-feasibility.md` |
| 11 | Gate compatibility | `auditor-11-gate-compatibility.md` |
| 12 | Adoption risk | `auditor-12-adoption-risk.md` |
| 13 | Optimization value | `auditor-13-optimization-value.md` |

## What this audit did not do

- No change was made to any Musey file, memory, configuration, or account. Audit only.
- No part of the prompt being audited was applied.
- The Facebook post was not reproduced verbatim anywhere; the paraphrased summary was the source.
- The coordinator did not decide any carried finding. The counts above are for Andrew to decide.

Copyright 2026. All rights reserved • Authored by Andrew Good and Musey for The Good Code Company • goodcode.ca • hello@goodcode.ca
