# HCLR Empirical Case: Conversation-Embedded Pilot

> Data as of: 2026-09-20 ｜ Model environment: DeepSeek v4 flash (pilot-001–005/pilot-011–012) / v4 flash vision exp (pilot-013) / v4 pro (pilot-006–010)

## Background

After publishing the HCLR method manuscript, a **conversation-embedded collection** design was adopted to obtain real empirical data: AI assistant conversations are used directly as the source of task events. The user needs no extra form filling; statistics are fully automated.

## Design

| Element | Definition |
|---|---|
| Task event | One topical conversation (from request to confirmed output) |
| Model environment m | The bound large model (pilot-001–005: DeepSeek v4 flash; pilot-006–010: DeepSeek v4 pro); the AI assistant is the execution/presentation layer and does not enter the m parameter |
| O0 | Assistant's first-round output |
| h | User's intervention message |
| O1 | Output after intervention |
| O (numerator) | Total model output tokens (or chars) in the task event, including all generation rounds |
| I (denominator) | Total user intervention tokens (or chars), **excluding the initial task description** |
| HCLR | O / I (output/intervention leverage ratio) |
| C1 (first confirmation) | Result state: adopt / partial / reject |
| C2 (second confirmation) | Result state: approved / partial / rejected / pending (or custom adoption rate pctN); source: user (explicit) / landing (landing equals confirmation) / auto_timeout (24h default) / auto_confirm (accepted after follow-up) |

## Process

1. At the close of each task event, C1 is **inferred semantically** from the user's subsequent utterances (accept / clarify / supplement / discuss / oppose → adopt / partial / partial / no change yet / reject) with no separate prompt; only when no further utterance follows does it fall back to a one-line explicit confirmation;
2. P is suggested by the assistant and confirmed by the user;
3. At a conclusive output, the assistant requests C2; an output landed locally (saved/executed and not revoked) counts as 100% recognition (landing); no response within 24 h defaults to recognition (auto_timeout), and an active follow-up with no response accepts the default (auto_confirm) — confirmation never stalls on missing feedback;
4. A summary report is generated every 10 tasks or weekly;
5. Raw records stay local (not published in the repository, to protect privacy).

## Sample Data (13 Tasks)

| Task | Domain | O | I | HCLR (O/I) | C1 | C2 | State | Example intervention |
|---|---|---|---|---|---|---|---|---|
| pilot-001 | Empirical design | 209 | 28 | 7.46 | partial | - | S1 | "OK, but I hope every conversation can be auto-counted without extra operations" |
| pilot-002 | Conceptual clarification | 134 | 60 | 2.23 | adopt | - | S1 | "Correction: you are not the model being used; the bound large model is …" |
| pilot-003 | HCLR revision & finalization | 8650 | 214 | 40.42 | adopt | - | S1 | "There are no auxiliary indicators anymore; P1–P5 as integers is fundamentally wrong." |
| pilot-004 | TOA release & promotion | 6424 | 385 | 16.69 | adopt | - | S1 | "Keep the same details. Also, my goal is that users can freely use this Skills…" |
| pilot-005 | Method form analysis | 2858 | 88 | 32.48 | adopt | - | S1 | "Are Skills usually single-shot? But HCLR needs statistics on every conversation…" |
| pilot-006 | Brand IT build-out | 1128 | 72 | 15.67 | adopt | approved | S3 | "I can't find the saved meeting record file, please confirm" |
| pilot-007 | Brand IT build-out | 397 | 0 | - | adopt | partial | S3 | (no intervention) |
| pilot-008 | Brand IT build-out | 507 | 0 | - | adopt | partial | S3 | (no intervention) |
| pilot-009 | Brand IT build-out | 507 | 186 | 2.73 | adopt | approved | S3 | "Confirmed, the platform license fee is an annual fee. Also: the lead requires cost savings, no extra regions… Next, draft an in-person meeting invitation for the vendor" |
| pilot-010 | Brand IT build-out | 781 | 0 | - | adopt | pct25 | S2 | (no intervention; C2=25%: draft too formal, user rewrote in a colloquial style for finalization) |
| pilot-011 | HCLR method governance | 4113 | 243 | 16.93 | adopt | approved | S3 | "Revise the C2 flow: auto-count C1 from tokens; only the final-round C2 needs asking; default to approved after 24h." |
| pilot-012 | Repository privacy governance | 23785 | 203 | 117.17 | adopt | approved | S3 | "Examples contain sensitive info — act now: 1) anonymize! 2) all examples data must be anonymized." |
| pilot-013 | HCLR automation build-out | 4138 | 127 | 32.58 | adopt | approved | S3 | "Auto-count my HCLR going forward; keep updating anonymized sample data locally; silently push to GitHub at each 10th milestone." |

## Current Snapshot

```text
Tasks: 13
HCLR = ΣO / ΣI = 53631 / 1606 = 33.39
Numerator O (model output chars total): 53631 | avg per task: 4125
Denominator I (intervention chars total, excluding task description): 1606 | avg per task: 124
Result states:
  Post-intervention adoption rate (C1 incl. partial): 13/13 = 100%
  Explicit recognition rate (source=user/landing, C2>=0.5): 7/8 = 88%
  Closed-loop recognition rate (incl. auto, C2>=0.5): 7/8 = 88%
```

> Note: O/I are computed from real message statistics in the Hermes session database (O = assistant text chars total; I = user intervention chars total, excluding the initial task description). Model environment: DeepSeek v4 flash (pilot-001–005/pilot-011–012) / v4 flash vision exp (pilot-013) / v4 pro (pilot-006–010). C1 is confirmed for all tasks (13/13 adopted, incl. 1 partial). C2 is confirmed for 8 tasks (approved×5, partial×2, pct25×1; source: landing×3, user×5). Tasks with no C2 yet (pilot-001–005) will default to closed after timeout under the closed-loop protocol. Tasks without interventions (pilot-007, 008, 010, I=0) have undefined HCLR (shown as "-") — single-round output adopted without corrections. pilot-010 was only 25% adopted: the draft was too formal, and the user rewrote it in a colloquial style for finalization.

> **Historical metric annotation (metric change from v1.1)**: C1 for pilot-001–013 was collected under the previous mechanism — the assistant **requested** it at conversation close and the user answered in one line; this is the **request-style metric**. From v1.1 the protocol infers C1 semantically from the user's subsequent utterances, so samples added later use the **inferred-style metric**; when both appear in one summary table the source metric must be labelled and the two must not be pooled.
>
> **Back-test of consistency between the two metrics**: re-determining the 13 samples' original intervention texts under the inferred style yields **13/13 agreement with the request-style conclusions (100%)**. Substituting keyword matching for semantic understanding, by contrast, determines only 7/13 (54%), of which 5/7 agree (71%) — confirming that this task requires semantic understanding and that word-list approximation cannot support automatic determination.
>
> **Main difficulty surfaced by the back-test**: distinguishing "rejecting the execution process" from "rejecting the output itself". In one sample the intervention read "run it again … I can't find that file", a correction of execution failure rather than a rejection of the output; the output was ultimately adopted, so C1 = adopt. A negation-word-only rule would misclassify it as reject.

## Significance

- **Zero-burden validation**: C1 is inferred from the user's subsequent utterances and needs no dedicated answer; only when no further utterance follows does it fall back to a one-line explicit confirmation;
- **Real data**: O, I, C1, and C2 are real conversation records, not simulated data;
- **Direct paper backfill**: as data accumulates, Sections 6–7 of the manuscript move from "validation plan" to "initial validation results";
- **Counterfactual control**: unified metric (chars); pilot-001–005 share one model (v4 flash) and pilot-006–010 share one model (v4 pro), so longitudinal comparison holds within each phase.

Raw records are kept locally under `pilot-data/` (consistent with the LICENSE: full user conversation records are not published).

## Mandatory Anonymization for examples/

Data in every public document under `examples/` **must** be anonymized before it is generated/updated; no anonymization, no publication:

1. **Company / organization / brand names**: must not appear (enterprise, brand, or business-line names are generalized or removed);
2. **Third-party names**: vendors / providers / platforms are generalized to "vendor / provider / platform";
3. **Personal names**: real names and "surname + title" combinations are removed and replaced by roles (e.g. "the lead");
4. **Amounts and contracts**: specific amounts and fee structures must not appear — use relative descriptions (e.g. "the platform license fee is an annual fee");
5. **Internal information**: internal project codes (e.g. meeting-record filenames), paths, and internal strategies must not appear;
6. **May be kept**: O/I values, HCLR, C1/C2/state, domain (generalized) and anonymized example interventions — for reproduction and validation;
7. Before publication, run a sensitive-term scan (company/vendor/person/amount/code); any hit must be anonymized first.
