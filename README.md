# How Much Did Your Judgment Change AI?

> **The Human Cognitive Leverage Ratio (HCLR): A Method for AI Users to Assess How Strongly They Steer Model Outputs**

**中文版 / Chinese version: [README_CN.md](README_CN.md)**

---

> 🔒 **History rewrite — privacy cleanup** (2026-09-07): the repository history was rewritten to remove sensitive information from earlier public examples (commit hashes changed, force push). See [HISTORY_NOTICE.md](HISTORY_NOTICE.md).

---

## Abstract

AI can generate a lot of content, but generating a lot is not the same as doing good work. Given the same AI output, different users handle it very differently: some accept it as-is, some polish it sentence by sentence, and some make just a few critical judgments that change the direction of the result.

HCLR (Human Cognitive Leverage Ratio) is a self-assessment method for AI users. It records the process from the initial AI draft to the final deliverable and observes how much the user's **sparse cognitive interventions** (few but critical human judgments) steered the model output. Through **double confirmation**, it tracks whether the result was actually adopted and whether it gained audience recognition.

---

## 1. Why HCLR

Most existing tools only record whether users are satisfied (thumbs up/down). They cannot answer:

- Did the user actually change the AI output?
- At what level did the change occur — wording, content, conclusions, the whole plan, or the problem framing?
- How many key judgments did the user need to make the result acceptable?
- Over time, is the user getting better at producing larger effective changes with fewer interventions?

HCLR provides a lightweight, sustainable way to record and observe these questions.

## 2. Core Definition

**HCLR = total AI output ÷ total human intervention.**

For one task: how much did the AI produce (O), and how much critical judgment did you put in (I)? The higher the ratio, the more output you steered out of less input — **you are leading the AI, not being dragged along by it.**

```
Draft O0  →  your one key sentence h  →  Final O1  →  Did you adopt it? C1  →  Did the audience accept it? C2
```

A low ratio means exactly one thing: **your input did not convert into effective steering of the output's direction.** It does not mean the AI took over — HCLR measures a single direction: how strongly the human steers the AI's output.

Four recording principles:

- **Interventions must be initiated by you**, never apportioned by an AI learning mechanism that decides what you review or where your review boundary sits;
- **Sparsity is observed after the fact**, not a feedback budget pre-allocated to you by the AI;
- **Explicit intervention volume is not full cognitive investment** — the effort you spend reviewing, searching, and verifying is not counted in I, so HCLR measures "explicit intervention leverage", not a cognitive ability score;
- **Mark a breakpoint when you change model, domain, or audience** — absolute values are not comparable across them.

## 3. How to Record

The unit is a **task event**: from one AI draft, through your interventions, to a deliverable. Individual interventions are not scored separately, otherwise the same output gets attributed twice.

Only three things to record:

1. **O and I** — how much the AI produced, how much you intervened (counted automatically in tokens or characters by default; you don't tally it by hand);
2. **C1** — did you adopt the result (adopt / partially adopt / reject);
3. **C2** — once the deliverable reached its real audience, was it accepted (a percentage works). **Landing counts as 100% acceptance** — no separate follow-up needed; when feedback is unavailable, the protocol's automatic closure supplies a default, so confirmation never stalls waiting for a reply.

C1 needs no dedicated answer. Your next sentence already carries your attitude — accept, clarify, supplement, discuss, or oppose — and the result follows from that semantics.

Field definitions: [schema](schema/hclr-record.schema.json) · Full process: [PROTOCOL.md](PROTOCOL.md)
## 4. Scoring & Reporting

### 4.1 Result-State Statistics

| Metric | Definition | Note |
|---|---|---|
| Direct adoption rate | Adopted without intervention / all tasks | Baseline: initial output quality |
| Post-intervention adoption rate | C1=1 / tasks with intervention | Whether intervention yields adoptable results |
| Second-round completion rate | With C2 / C1=1 tasks | Feedback backfill completeness |
| Confirmed recognition rate | C2=1 / tasks with C2 | Recognition rate within confirmed samples |
| Average intervention amount | ΣI / number of tasks | Intervention cost per task |

> Distinguish **second-round completion rate** from **confirmed recognition rate** — they have different denominators; mixing them is a common mistake.

### 4.2 HCLR Core Indicator

```text
HCLR = total model output tokens (or chars) / total user intervention tokens (or chars)
Personal aggregation: HCLR(u|m,d,T) = ΣO / ΣI
```

- **Numerator O**: total model output tokens within the task event (including O0, O1, and intermediate rounds);
- **Denominator I**: total user intervention tokens (**excluding the initial task description**; only feedback/corrections/constraints/direction adjustments to the output count);
- Double confirmation (C1/C2) is retained as a **result-state record** (S0–S3) and does not enter the formula;

> This indicator measures the leverage relationship of "output scale / intervention scale"; it does not measure output quality, cognitive investment, or social recognition. Read it together with the result-state statistics.

### 4.3 Periods & Missing Data

Monthly by default; mark a breakpoint when the model, domain, or audience changes. With fewer than 10 tasks, show raw records only and draw no trend; pending items are not counted as 0 — quote optimistic and conservative bounds; when the pending ratio exceeds 30%, mark second-round metrics "unreliable."

### 4.4 Cross-person Comparison

Only permitted under strict conditions: unified model version, unified task set and initial outputs, unified intervention metric, result states confirmed by a third party, auditable full records, and failed tasks included. Personal use requires none of this.

## 5. Important Boundaries

- HCLR is a **self-assessment reference**, not an objective truth standard;
- Not a general intelligence or overall cognitive level scale;
- Not the only way to evaluate AI usage ability;
- Primarily for **within-user longitudinal self-comparison**, not for absolute cross-person ranking;
- Not suitable as a high-stakes tool for hiring, dismissal, or performance ranking;
- A rising curve can only serve as a **reference** for changes in sparse intervention capability, not proof of cognitive improvement; a falling curve may result from harder tasks, model changes, or audience changes.

### Known Limitations

1. **Denominator does not measure cognitive investment**: intervention amount only captures explicit form;
2. **Common method bias**: all state confirmations come from the same user; C2 is the user's interpretation of feedback;
3. **Selection bias**: successful/important tasks are more likely to receive second-round backfill;
4. **Incomplete attribution**: the O0→O1 change is not necessarily entirely caused by human intervention (model stochasticity);
5. **Gaming risk**: users may inflate scores by choosing tasks, compressing expressions, or selectively recording.

## 6. Privacy & Data

- Records may contain business secrets, personal information, and client data;
- **Local-first**: records are stored locally by default and uploaded to no server;
- Data belongs to the user; it can be deleted or exported at any time;
- Any aggregation, anonymization, or third-party use (e.g., model provider optimization) requires a separate agreement covering purpose, duration, revocability, and contribution attribution;
- Model providers should distinguish: instant "good/bad" buttons ≠ first-round adoption confirmation ≠ second-round audience outcome confirmation; outstanding post-intervention results must not be fully attributed to the model.

## 7. Applications

| Level | Scenario | Note |
|---|---|---|
| Individual | Self-observation and review | Primary use case |
| Organization | Team collaboration comparison | Requires unified model/task conditions; not for performance judgment |
| Model provider | High-leverage intervention discovery | Repeated human interventions reveal model blind spots, evaluation items, and training material (second-layer application) |
| Community | Leaderboard / challenge | Strict condition control required, see 4.4 |

## Original Manuscript

The full method manuscript (with formulas, measurement protocol, and validation agenda):

- [Method manuscript (EN)](PAPER_EN.md)
- [Method manuscript (CN)](PAPER_CN.md)
- [Source ledger](PAPER-sources.json)

Collection protocol:

- [HCLR Collection Protocol (EN)](PROTOCOL.md) — how to continuously collect HCLR data in any conversation system
- [采集协议规范（中文）](PROTOCOL_CN.md)

> The manuscript is labeled as a v0.4 method draft for dissemination, not a formal peer-reviewed publication. See the document statement at the top of each paper for details.

## Empirical Pilot

HCLR is being validated with real conversation data (task events from AI-assistant dialogues; automated statistics, one-line user confirmation).

- [Pilot case (EN)](examples/PILOT_CASE_EN.md)
- [Pilot case (CN)](examples/PILOT_CASE_CN.md)

## FAQ

- **Who is HCLR for?** Anyone who regularly uses AI to produce deliverables and wants to observe how strongly their judgments steer the model's output.
- **How do I start?** Record task events (O0 → interventions → O1 → C1 → C2) over 2–4 weeks of real work. See the manuscript for the full protocol.
- **What does a score mean?** A reference value for your explicit intervention leverage under a specific model, task, and period. It is not a general intelligence score.
- **Is HCLR a validated measurement?** No. All current scores are experimental references; large-scale reliability and validity testing has not yet been completed.
- **Can it be used for hiring or performance decisions?** Not recommended until reliability, validity, and gaming resistance are established.

## 8. License

This repository (including documents and code) is under a **custom license**:

- **Non-commercial use is free**, provided that you (1) **open a GitHub Issue in this repository** to notify the author before use, and (2) **credit the author** in any derivative work;
- **Commercial use** requires a separate agreement with the author;
- Applies to all content in this repository (README, schema, code, etc.).

See [LICENSE](LICENSE) for details.

---

## Author

[Rootosophy](https://github.com/Rootosophy)

## Version

0.4 (finalized method manuscript, 2026-08-12). Empirical pilot data continue to accumulate in real conversations; see [examples/PILOT_CASE_EN.md](examples/PILOT_CASE_EN.md).
