# HCLR Collection Protocol Specification (v1.1.3)

> Version: 1.1.3 (2026-12-04) ｜ Author: Rootosophy ｜ 中文版: [PROTOCOL_CN.md](PROTOCOL_CN.md)
>
> This document defines **how to continuously collect HCLR data in any AI conversation system**. It is the operational companion to the method manuscript ([PAPER_EN.md](PAPER_EN.md)): the paper defines *what to measure*; this protocol defines *how to measure it*.

## 1. Positioning

HCLR (Human Cognitive Leverage Ratio) = total model output / total user intervention, measuring the degree to which user input steers the model's final output. The collection protocol is HCLR's **resident measurement layer**: it is not triggered on demand — it records task events automatically in every conversation.

```text
HCLR = ΣO / ΣI
  O = total model output tokens (or chars) in a task event, including all generation rounds
  I = total user intervention tokens (or chars), excluding the initial task description
```

HCLR characterizes **the degree to which user input steers the model's final output**: a high value means the user steers the model into producing a large volume of adopted and recognized output from a small amount of input — **the user is leading the AI's output**, setting direction with few judgments while the model expands into execution; a low value means the user's input exerts little steering over the model's final output — **the user is not leading the AI's output**, as the intervention did not convert into effective steering. This is explicitly a one-directional measure: it gauges the strength of the user's steering over model output; a low value means "no leadership was established", not "the model led the user". The target range is therefore not "the higher the better", but continuous movement, within the same task type, toward a state where the human sets direction with few judgments and the model expands into execution; absolute values are not comparable across task types.

## 2. Core Concepts

| Concept | Definition |
|---|---|
| Task event | A topical conversation unit: from the user's request to the produced output (may span multiple rounds) |
| O0 | The model's initial generation (frozen, never overwritten) |
| Intervention | User feedback/correction/constraint/direction aimed at model output (excluding the task description) |
| O1 | The final output after interventions |
| C1 | First confirmation (adopt / partial / reject) — whether the output is adopted |
| C2 | Second confirmation (approved / partial / rejected / pending, or a custom acceptance rate) — whether the audience recognizes it |
| C2_source | C2 source: user (explicit) / landing (landing equals confirmation) / auto_timeout (24h default) / auto_confirm (accepted after follow-up) |
| State | S0 not adopted / S1 adopted, pending / S2 adopted, not recognized (C2<0.5) / S3 adopted and recognized (C2≥0.5) |

## 3. Collection Triggers (Hooks)

| Moment | Action |
|---|---|
| Task event starts | Identify a topical request; record `task_description` (excluded from I); freeze O0 |
| Each model output | Accumulate O (output chars/tokens) |
| Each user intervention | Record the intervention text; accumulate I |
| Task event ends | Save O1; mark the event boundary |
| Session ends | **Infer C1** from the user's subsequent utterances (adopt / partial / reject); fall back to an explicit prompt when no further utterance follows (see §10.5) |
| Delayed follow-up | **Request C2** after the output is actually used (approved / rejected / pending) |

## 4. Record Fields

One-to-one with [schema/hclr-record.schema.json](schema/hclr-record.schema.json):

```text
task_id, domain, model, audience,
task_description (excluded from I), O0, O1, O_total,
interventions[ {seq, text, kind, timestamp} ], I, I_metric,
C1, C1_note, C2, C2_note, C2_source, c2_requested_at, status, created_at, period
```

## 5. Measurement Rules

1. **Automated recording** defaults to tokens (or chars) for the intervention amount; **manual recording** defaults to number of judgments.
2. **Never mix metrics within the same curve** (tokens / chars / judgments).
3. I **excludes** the initial task description; O **includes** all generation rounds.
4. Measurement boundary: tokens measure explicit expression form only — not cognitive cost or information value; users can inflate the ratio by compressing expression, merging propositions, or omitting rationale — **keep raw records for audit**.
5. A single sample is sufficient to run: `HCLR_j = O_j/I_j` is computable from the first task event; more samples serve trends and stability.

## 6. Confirmation Flow (Double Confirmation + C2 Auto Closed-Loop)

```text
C1 (first round, inferred from user utterances, see §10.5): adopt / partial / reject
  → adopted enters S1; not adopted enters S0
C2 (second round, after actual use): approved / partial / rejected (or a custom acceptance rate)
  → recognized (≥0.5) enters S3; not recognized (<0.5) enters S2
```

**C2 automated closed-loop collection** (confirmation never stalls on missing feedback):

| Source | Trigger | Value |
|---|---|---|
| `landing` | Output landed locally (saved/executed and not revoked by the user) | treated as 100% recognized |
| `user` | User explicitly returns an acceptance level | as returned |
| `auto_timeout` | No response within 24 h of a confirmation request | defaulted to recognized |
| `auto_confirm` | Still no response after an active follow-up confirmation | default accepted |

- C1 is inferred from user utterances, with explicit confirmation as fallback (§10.5); C2 is based on real audience feedback;
- **Landing equals confirmation**: an output actually saved/executed and not revoked is the strongest implicit signal of recognition and needs no separate prompt;
- **Missing feedback does not stall the pipeline**: timeouts receive a default with its source (auto_timeout / auto_confirm); delayed feedback can be backfilled and override it;
- Explicit sources (user / landing) and automatic defaults (auto_timeout / auto_confirm) are counted separately; reports should disclose the share of each source;
- Delayed results are backfilled to the original batch, not counted as new task events.

## 7. Privacy & Data

- Raw records (including full conversations) are **stored locally**, not published with the public repository;
- **Mandatory anonymization for examples/**: all data entering public examples must be anonymized first — company/brand/vendor names generalized, personal names replaced by roles, amounts turned into relative descriptions, and internal project codes/paths removed; structured values (O/I/C1/C2/state) and anonymized example interventions may be kept;
- Before publication, run a sensitive-term scan (company/vendor/person/amount/code); any hit must be anonymized first; full rules at the end of [examples/PILOT_CASE_EN.md](examples/PILOT_CASE_EN.md);
- Per-record guidance: O0/O1 may keep anonymized text; real names, audience identities, and full feedback are not required fields.

## 8. Reference Implementation

| Component | Note |
|---|---|
| [pilot-data/pilot.py](pilot-data/pilot.py) | CLI recording tool (new / record / c1 / c2 / c2req / pending / report); git-ignored, local use |
| [schema/hclr-record.schema.json](schema/hclr-record.schema.json) | Record data format (v0.3 / v0.4, incl. C2_source / c2_requested_at; from v0.4 the attitude field (five classes) and the semantic-inference metric are supported, while v0.3 records were collected via explicit requests) |
| Automation suggestion | Add message hooks to the conversation system: assistant outputs accumulate O, user interventions accumulate I; C1 is inferred from subsequent user utterances (§10.5), falling back to an explicit prompt when none follow |

## 9. Platform Adaptation

| Scenario | Collection method |
|---|---|
| Hermes (current) | In-conversation collection: the assistant records O/I during the session and infers C1 from user utterances (§10.5) |
| Other agent frameworks | Message middleware/hooks: listen to assistant/user messages and record per fields |
| Manual mode | Works with any tool: fill in a record by hand after the conversation per this protocol |

## 10. Operational Measurement Rules (v1.1 supplement)

This section records rules that must be followed when the protocol is automated. The body above defines *what to measure*; this section defines *where the computation can go wrong*.

### 10.1 Aggregating O

Aggregate O per round interval: the O of each user turn = total model output produced **after that turn and before the next user turn**.

The incorrect form is "all model output following that message", which re-accumulates the entire tail for every message and can push a single event's HCLR into the thousands (real values normally fall in 1–120).

### 10.2 Excluding non-user sessions

Prompts of automated jobs (scheduled reports, background delegations) are also stored with the user role, and inflate I out of thin air (about 1900 chars per scheduled session). Statistics must exclude sessions by origin: automated-job sessions and delegated background sessions.

### 10.3 Stripping system-injected messages

The following are also stored with the user role but are **not user utterances** and must be stripped before classification:

- context compaction summaries
- system reminders and internal notification blocks
- platform gateway origin JSON (platform / chat_id)
- delegation-complete notices
- run-time injections

Measured: one real session contained 226 user-role records, of which only 120 were the user's own words.

### 10.4 Magnitude self-check

A single event's HCLR normally falls in **1–120**.

- Above 1000 → O is aggregated incorrectly (see 10.1)
- Around 0.0x → non-user sessions or job prompts leaked into I (see 10.2)

Fix the computation before interpreting business meaning. The same conversations under two metrics can differ by tens of times; **when the gap exceeds 2x, suspect the metric before suspecting the data**. Any reported number must state its metric alongside it (what counts as I, how events were cut, whether queries count).

### 10.5 Inferred C1

**The AI always produces output; the only real difference is whether the user accepts it — and either way, the user's next utterance expresses a degree of acceptance toward the previous output.** C1 can therefore be read directly from existing utterances instead of being asked for at session end; this is also what makes "zero annotation burden for the user" hold.

User attitudes fall into five classes:

| Attitude | Meaning | Contribution to C1 |
|---|---|---|
| Accept | Explicitly accepts the previous output | adopt |
| Clarify | Direction is roughly right, but understanding or phrasing must be corrected | partial |
| Supplement | Framework holds, material must be added | partial |
| Discuss | Opens deliberation without a definite verdict | does not change C1 yet |
| Oppose | Rejects the previous output | reject |

C1 comes not from keyword matching but from **semantic evaluation of the degree of change**: whichever attitude the user takes, the AI's next output always changes in wording — but its **viewpoint and stance need not change**. Substantive change in viewpoint or stance after intervention = steering took effect; wording-only change with the position intact = steering did not take effect.

This mechanism also settles the terminology: **the AI is the passive producer, the user the active one**, so "steering" rather than "influence" describes the human side — "influence" is bidirectional and neutral, whereas "steering" captures the active party driving the passive one.

Signals fall into two classes, solving event segmentation and C1 determination at once:

| Class | Meaning | Use |
|---|---|---|
| Opening | Starts a new task ("implement", "build", "redo", "list") | Cuts a new task-event boundary |
| Closing | Attitude toward the previous round | Determines C1 |

Three levels of closing signals:

| C1 | Meaning | Typical phrasing |
|---|---|---|
| adopt | Accepts the previous round | "go ahead", "ok", "continue", "that's it" |
| partial | Accepts with correction | "change it to", "the point is", "don't", "start over" |
| reject | Rejects the previous round | "wrong", "that's nonsense", "broken again" |

Precedence: **reject > partial > adopt**. When one sentence carries both, file it as reject (e.g. "don't invent extra work" is both a correction and a rejection; reject is closer to the actual stance).

Three determination rules:

1. **C1 takes the final signal, not the mode.** A sequence reject → reject → adopt means the user rejected the first version and accepted the revised one, so C1 = adopt. A mode-based rule would misread it as reject.
2. **Merge adjacent duplicate events.** Re-sending the same long requirement cuts the same task twice and counts the second description as intervention, doubling I. Merge condition: same session + identical first 40 chars.
3. **Events with no closing signal are labelled default adopt and counted separately**, never mixed into genuine adopt counts.

Scope of validity: C1 by definition is "the user confirms adoption"; inference is an aid, not a replacement. Inferred results must be reviewed by the user first — especially events with extreme HCLR and those whose signal sequence contains reject although the output was actually delivered — before the rule enters the protocol or any publication.

### 10.6 Status queries

Asking about status ("list the scheduled jobs", "what's the situation") carries no evaluation of the previous round but is an explicit intervention. **Whether it counts toward I is a metric choice that must be declared**; never switch metrics silently on the same dataset. Default: counted.

### 10.7 Impact of long task descriptions

A 2900-char requirement document sent twice can push one event's I above 4000 and drive its HCLR down to 1.x. Such events must be flagged as "I includes long descriptions" in reports, or deduplicated per 10.5 before recomputation.

