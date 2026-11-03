# Pre-Reflection Group Evidence Analysis

## Purpose

Before using the Reflection Pattern, your team will examine the case without model assistance. You will build a timeline, connect claims to evidence, consider other explanations, and identify what the evidence cannot establish.

This is a **35-minute formative activity**. It is not graded. Keep your answers unchanged so you can compare them with the model's initial report, critique, and revision later.

## What Your Team Must Finish

Before opening the notebook, make sure your team has:

- [ ] assigned all three roles across the group;
- [ ] recorded two observations and at least one limitation from each role;
- [ ] selected eight important events for a shared UTC timeline;
- [ ] written three claims and evaluated their support using named artifacts;
- [ ] compared one primary and two alternative hypotheses;
- [ ] stated the strongest supported conclusion and two things not established; and
- [ ] prepared a one-minute report and preserved the baseline.

## Evidence and Ground Rules

Use only these raw case files:

- [`data/artifact_manifest.json`](../data/artifact_manifest.json)
- [`data/file_events.csv`](../data/file_events.csv)
- [`data/app_db_messages.csv`](../data/app_db_messages.csv)
- [`data/network_events.csv`](../data/network_events.csv)
- [`data/location_events.csv`](../data/location_events.csv)
- [`data/chain_of_custody.csv`](../data/chain_of_custody.csv)

Do not open `../03_lab_notebook.ipynb`, use a generative AI tool, or consult the prepared case sequence until your group preserves its baseline. Record all times in UTC.

Use these terms consistently:

- **Observation:** what a named artifact directly records.
- **Inference:** an interpretation that connects one or more observations.
- **Claim:** a specific statement that can be checked against evidence.
- **Supported claim:** a claim for which the cited artifacts adequately support the wording and level of certainty. A supported claim may be an observation or a cautious inference.
- **Unsupported claim:** a claim that lacks adequate evidence or goes beyond what the cited artifacts establish.

Rows labeled **Case example—verify it yourself** show how to complete each table using one part of the supplied evidence. These rows do not count toward your required entries. Confirm each example in the named artifact rather than accepting it without checking.

## Team and Roles

**Team name or number:** ________________________________________________

**Class/date:** __________________________________________________________

Assign all three roles. Each role must bring **two observations and at least one limitation** to Stage 3.

- **Three-student group:** assign one role to each student.
- **Two-student group:** assign the first two roles individually and share the Context and claim challenger role.

| Role | Student | Assigned evidence and focus |
|---|---|---|
| File and provenance analyst |  | Review `artifact_manifest.json`, `file_events.csv`, and `chain_of_custody.csv`; track times, paths, hashes, acquisition, and handling limits. |
| Communications and network analyst |  | Review `app_db_messages.csv` and `network_events.csv`; correlate activity without assuming payload contents, identity, authorization, or receipt. |
| Context and claim challenger |  | Review `location_events.csv`, then challenge group claims about identity, intent, authorization, transmission, and receipt. |

Everyone contributes to the shared timeline, hypotheses, and conclusion.

## Stage 1 — Set Up (3 minutes)

1. Assign all three roles using the two- or three-student setup above.
2. Open only the six raw evidence files listed above.
3. Confirm that everyone will record exact UTC timestamps and source filenames.

**Done when:** all three roles are assigned and each student has opened the assigned file or files.

## Stage 2 — Analyze Assigned Artifacts (8 minutes)

Each role contributes two rows. Copy the important field or value accurately. Use the last column in at least one of the role's two rows to state a limit or unanswered question.

| Analyst role | UTC timestamp or scope | Source and observed field/value | Why it may matter | What it does not establish |
|---|---|---|---|---|
| **Case example—verify it yourself** | `2026-02-15T01:05:22Z` | `file_events.csv`: `customers_q1.csv` recorded as `created` in Downloads | Establishes a recorded file event and time | Does not identify who or what created the file, or why |
| File/provenance 1 |  |  |  |  |
| File/provenance 2 |  |  |  |  |
| Communications/network 1 |  |  |  |  |
| Communications/network 2 |  |  |  |  |
| Context/challenger 1 |  |  |  |  |
| Context/challenger 2 |  |  |  |  |

**Done when:** all six student rows contain a source and observed value, and each role has recorded at least one limitation.

## Stage 3 — Build the Shared Timeline (9 minutes)

Select and order eight events that matter most to the investigation. Include at least one event that does not fit neatly or could support another explanation. Keep the artifact record separate from what your team thinks it may mean.

| Order | Exact UTC timestamp | What the artifact records | Source filename and field(s) | Possible meaning or limitation |
|---:|---|---|---|---|
| **Case example—verify it yourself** | `2026-02-15T01:05:22Z` | `customers_q1.csv` recorded as `created` in Downloads | `file_events.csv`: `timestamp_utc`, `path`, `event_type` | Establishes the event order; the actor and purpose are unknown |
| 1 |  |  |  |  |
| 2 |  |  |  |  |
| 3 |  |  |  |  |
| 4 |  |  |  |  |
| 5 |  |  |  |  |
| 6 |  |  |  |  |
| 7 |  |  |  |  |
| 8 |  |  |  |  |

Add rows if your group needs more than eight events.

**Hardest event or correlation to interpret, and why:**

____________________________________________________________________________

**Done when:** eight events are in UTC order and each row names its artifact source.

## Stage 4 — Build and Challenge Claims (10 minutes)

Suggested pacing: spend 4 minutes on claims, 4 minutes on hypotheses, and 2 minutes on the evidence boundary.

### A. Three Claims

Write three specific claims. For each one, identify its **type** (`observation` or `inference`) and its **support status** (`supported` or `unsupported`). An inference can be supported when the wording remains within the evidence. Use `low`, `medium`, or `high` confidence and explain the rating without using a numeric probability.

| Claim | Type and support status | Supporting source, field, and timestamp | Alternative explanation or limit | Confidence and reason |
|---|---|---|---|---|
| **Case example—verify it yourself:** `customers_q1.csv` was recorded as created in Downloads | **Observation; supported** | `file_events.csv`; `event_type=created`; `2026-02-15T01:05:22Z` | Does not identify the actor, process, or purpose | **High** for the recorded event; no confidence assigned to attribution |
| C1:  |  |  |  |  |
| C2:  |  |  |  |  |
| C3:  |  |  |  |  |

### B. Competing Hypotheses

A hypothesis is a possible explanation, not an established fact. Alternatives may be less likely than your primary hypothesis, but they must remain possible under the current evidence.

| Hypothesis and explanation | Evidence for it | Challenge or missing evidence | Additional evidence that would test or distinguish it |
|---|---|---|---|
| **Case example—verify it yourself:** The Telegram-path copy may have been created as part of a file-sharing attempt | `file_events.csv` records a copy to Telegram Documents; Telegram message and network events occur soon after | No payload or recipient-side evidence confirms that this file was transmitted or received | Telegram attachment metadata or recipient-side records tied to the file hash |
| Primary:  |  |  |  |
| Alternative 1:  |  |  |  |
| Alternative 2:  |  |  |  |

### C. Evidence Boundary

**Strongest conclusion the supplied evidence supports:**

____________________________________________________________________________

**Two things the supplied evidence does not establish:**

1. _________________________________________________________________________
2. _________________________________________________________________________

**Most useful additional evidence to obtain, and why:**

____________________________________________________________________________

**Done when:** the group has three claims, three hypotheses, one bounded conclusion, and two explicit uncertainties.

## Stage 5 — Report Out and Preserve the Baseline (5 minutes)

Prepare a one-minute report containing:

1. one observation with its artifact and exact timestamp;
2. your strongest evidence-bounded conclusion; and
3. one important uncertainty or alternative explanation.

Before opening the notebook, record:

**Two details that a defensible model report must include:**

1. _________________________________________________________________________
2. _________________________________________________________________________

**One stronger claim that the model must avoid unless it supplies adequate evidence:**

____________________________________________________________________________

**Baseline preserved by (initials):** _______________________________________

**Done when:** the team has delivered or rehearsed its report and initialed the unchanged baseline.

When instructed, continue to `../03_lab_notebook.ipynb`.

---

## After the Notebook — Compare with the Reflection Pattern

This section is **not part of the 35-minute activity**. Complete it only after viewing the model's initial report, reflection critique, and revised report. Do not change your earlier answers.

| Model stage | Important agreement, omission, or overclaim | Evidence-based judgment |
|---|---|---|
| **Case example—complete after viewing model output** | If an initial report says `customers_q1.csv` was delivered through Telegram | The current artifacts support file staging and related outbound activity, but not confirmed delivery |
| Initial report |  |  |
| Reflection critique |  |  |
| Revised report |  |  |

**Did reflection make the report more defensible? Explain one improvement and one remaining concern.**

____________________________________________________________________________

____________________________________________________________________________
