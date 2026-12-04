# How Much Did Your Judgment Change AI?

> **The Human Cognitive Leverage Ratio (HCLR): a method for AI users to assess how strongly they steer model output**

**中文版 / Chinese version: [README_CN.md](README_CN.md)**

---

> 🔒 **History rewrite — privacy cleanup** (2026-09-07): the repository history was rewritten to remove sensitive information from earlier public examples (commit hashes changed, force push). See [HISTORY_NOTICE.md](HISTORY_NOTICE.md).

---

## Same AI draft, three people

The first one sends it as-is. It comes back for a rewrite.

The second spends two hours polishing every sentence. It reads better, but the skeleton is still the AI's.

The third says three things — "this data only shows correlation, not causation," "why assume competitors stay put," "this plan doesn't account for execution capacity" — and the AI rewrites seventy percent of it. Usable on the spot.

**The difference isn't who understands AI better. It's who is steering the AI.**

Can that gap be measured?

HCLR is built to answer that question.

---

## F | What HCLR Is

**Core formula: HCLR = O / I**

- **O (numerator)**: everything the AI produced within one task event (tokens or characters, including all generation rounds)
- **I (denominator)**: everything you put in to steer that output (**excluding the initial task description** — only feedback, corrections, constraints and direction changes aimed at the output count)

The higher the ratio, the more output you steered out of less input — **you are leading the AI, not being dragged along by it.**

### Formal condition

```
HCLR(u | m, d, T)
```

| Symbol | Meaning |
|---|---|
| `u` | user |
| `m` | model and version (a relatively stable tool environment) |
| `d` | task domain |
| `T` | observation period |

**The model is treated as a given tool environment.** HCLR does not require fully separating human from model contribution, but a change of model, task domain, or audience must be marked as a series breakpoint.

### Process chain

```
O0 → h → O1 → C1 → C2
```

| Symbol | Meaning |
|---|---|
| `O0` | original generation (initial output without intervention — frozen, immutable) |
| `h` | human intervention (active, autonomous critical judgment) |
| `O1` | output after intervention (the final deliverable) |
| `C1` | first confirmation: did the user adopt it |
| `C2` | second confirmation: did the real audience accept it |

**Double confirmation is the key design of this method.** Tracking adoption alone overstates — thinking it's good is not the same as the audience buying it. Tracking acceptance alone loses samples — undelivered work has value too. Recording the two rounds separately is what shows whether "you produced it" and "you got it right" are the same thing. C1/C2 stay as result-state records (S0–S3) and **never enter the leverage formula**.

### Direction: one-way only

HCLR is a **one-directional measure** — it gauges how strongly you steer the AI's output.

- **High value**: from a small amount of input you steered the model into a large volume of adopted and recognized output — **you are leading the AI's output**;
- **Low value**: your intervention did not convert into effective steering of the output's direction — **no leadership over the AI output was established**.

A low value means "no leadership was established." It does **not** mean "the AI led you instead" — that judgment lies outside what this measure can support, and HCLR neither makes it nor claims to.

The term is "steering," not "influence," because **the AI is the passive producer and the user the active one**: "influence" is bidirectional and neutral, whereas "steering" captures the active party driving the passive one.

### Four recording principles

1. **Interventions must be initiated by you** — an AI must not, through active learning, apportion your review quota, decide what you review, or set your review boundary;
2. **Sparsity is an observed property after the fact** — not a feedback budget pre-allocated to you by the AI;
3. **Explicit intervention volume is not full cognitive investment** — the effort you spend reviewing, searching and verifying is not counted in I, so HCLR measures "explicit intervention leverage," not a cognitive ability score;
4. **Mark a breakpoint when model, domain or audience changes** — absolute values are not comparable across them.

---

## A | What It Tells You That Like/Dislike Cannot

Most feedback today is **outcome feedback**: a click, a score, a "looks fine." It records your satisfaction, not your contribution.

| What existing tools answer | What HCLR answers |
|---|---|
| Are you satisfied with the result? | Did you **actually change** the AI's output? |
| — | At what level did the change happen: wording, local content, conclusion, overall plan, or problem framing? |
| — | How many **critical judgments** did it take before the output became adoptable? |
| — | Over time, are you producing **greater effective change with less intervention**? |

Other approaches record effort — output length, turn count, hours. But they conflate "how much was said" with "how much it mattered": the person who talks most scores highest, while the one who says the right thing gets buried.

**A like is outcome feedback. HCLR records the structure of the process.**

---

## B | What You Get

1. **Your own steering curve** — under one model in one domain, the curve tells you whether you are getting stronger or just getting tired
2. **Which interventions actually work** — fact correction, goal adjustment, constraint addition, conclusion revision, framework change, style adaptation: which class produces the largest change in output
3. **Your blind spots, made visible** — a recurring intervention class marks a systematic weakness in the model and, at the same time, the point where you are irreplaceable
4. **Second-layer value for teams and vendors** — high-leverage interventions that recur can become evaluation items and training material instead of disappearing into chat history

**Most importantly**: this curve compares you only against yourself. No ranking — just direction.

---

## E | Evidence

**13 real task events** (pilot-001–013) are accumulating. O, I, C1 and C2 all come from real conversation records, not simulated data.

One check that withstands scrutiny: re-determining C1 for all 13 samples semantically from their original intervention texts reproduced the recorded conclusions **13/13** — showing that "read the attitude from the next sentence" is reproducible rather than fitted after the fact.

- Full data and notes: [Pilot cases (EN)](examples/PILOT_CASE_EN.md) ｜ [中文](examples/PILOT_CASE_CN.md)
- Full manuscript: [EN](PAPER_EN.md) ｜ [中文](PAPER_CN.md) ｜ [Source ledger](PAPER-sources.json)
- Collection protocol: [PROTOCOL.md](PROTOCOL.md) ｜ [中文](PROTOCOL_CN.md)
- Data format: [schema/hclr-record.schema.json](schema/hclr-record.schema.json)

> The manuscript is labelled v0.5 and is intended for dissemination rather than formal academic publication; see the document statement at the head of each file.

---

## How to Start

**Three steps, with real work rather than exercises**:

1. **Pick a real task** — it needs a deliverable, and someone who will actually read it
2. **Save the draft O0 and record every intervention** — counted automatically in tokens or characters by default; you don't tally it by hand
3. **Record C1 after delivery, C2 once feedback arrives**

**C1 needs no dedicated answer.** Your next sentence already carries your attitude — accept, clarify, supplement, discuss, or oppose — and the result follows from that semantics. This is what makes "zero annotation burden for the user" hold.

Record for 2–4 weeks before reading a trend. With fewer than 10 tasks, show raw records only and draw no trend.

---

## Important Boundaries (read this before deciding to use it)

**HCLR is a self-assessment reference, not an objective standard of truth.**

- It is not a general intelligence or overall cognitive level scale
- It is not the only way to evaluate AI-usage capability
- It is mainly for **longitudinal self-comparison by the same user**, and is not suitable as an absolute cross-person ranking
- **It should not be used for hiring, elimination, performance ranking or other high-stakes decisions**
- A rising curve is only a **reference** for changes in sparse-intervention capability, not proof of cognitive improvement; a falling curve may equally come from harder tasks, a changed model, or a changed audience

**Known limitations:**

1. **The denominator does not measure cognitive investment** — only its explicit form
2. **Common-method bias** — all state confirmations are made by the same user; the second round is the user's reading of feedback
3. **Selection bias** — successful or important tasks are more likely to be back-filled with a second round
4. **Incomplete attribution** — the change from O0 to O1 is not necessarily caused entirely by human intervention (model randomness)
5. **Gameability** — users can inflate scores through task selection, compressed phrasing, or selective recording

**All current scores are experimental references; large-scale reliability and validity validation has not been completed.**

---

## Privacy and Data

- Records may contain trade secrets, personal information, or customer data
- **Local first**: records are stored locally by default and never uploaded to any server
- The data belongs to the user and can be deleted or exported at any time
- Any aggregation, anonymisation, or third-party use (e.g. model vendor optimization) requires a separate agreement specifying purpose, term, revocability, and contribution attribution
- Model vendors should distinguish: an instant good/bad button ≠ first-round adoption confirmation ≠ second-round audience-result confirmation; post-intervention quality must not be attributed wholesale to the model

---

## Application Scenarios

| Level | Scenario | Conditions and notes |
|---|---|---|
| Individual | Self-observation and retrospective | The primary use today |
| Organization | Comparing team collaboration patterns | Requires unified model / task conditions; not for performance adjudication |
| Vendor | Identifying high-leverage interventions | Discover model blind spots, evaluation items and training material from recurring human interventions |
| Community | Leaderboards / challenges | Requires strict conditions: unified model version, unified task set and initial outputs, unified intervention metric, third-party confirmation of result states, auditable records, and failed tasks included |

**Cross-person comparison is allowed only under the strict conditions above; personal use requires none of them.**

---

## FAQ

- **Who is HCLR for?** People who regularly produce deliverables with AI and want to see how strongly their judgments steer model output.
- **How do I start?** Record task events over 2–4 weeks of real work (O0→intervention→O1→C1→C2); the full protocol is in the manuscript and PROTOCOL.
- **What does the score mean?** For a given model, task and period, it is your explicit-intervention leverage reference value — not an intelligence score.
- **Is HCLR a validated measurement?** No. All current scores are experimental references; large-scale reliability and validity validation is incomplete.
- **Can it be used for hiring or performance review?** Not recommended until reliability, validity and resistance to gaming are established.
- **Why "steering" rather than "influence"?** The AI produces output passively while the human intervenes actively: "steering" captures the active party driving the passive one, whereas "influence" is bidirectional and neutral.

---

## License

This repository (documentation and code) uses a **custom license**:

- **Non-commercial use is free**, provided that you (1) **open a GitHub Issue in this repository** to notify the author before use, and (2) **credit the author** in any derivative work
- **Commercial use** requires a separate agreement with the author
- Applies to all content in this repository (README, schema, code, etc.)

See [LICENSE](LICENSE) for details.

---

## Author

[Rootosophy](https://github.com/Rootosophy)

## Version

0.5 (2026-12-04). Empirical pilot data continues to accumulate from real conversations; see [examples/PILOT_CASE_EN.md](examples/PILOT_CASE_EN.md).
