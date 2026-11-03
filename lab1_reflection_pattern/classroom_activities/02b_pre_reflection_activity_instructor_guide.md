# Instructor Guide: Pre-Reflection Group Evidence Analysis

## Activity Purpose

This 35-minute formative activity creates a human reasoning baseline before students use the Reflection Pattern in `../03_lab_notebook.ipynb`. Teams reconstruct the case from raw artifacts, link claims to evidence, compare explanations, and state uncertainty. They later compare this unchanged baseline with the model's initial report, critique, and revision.

Distribute this guide separately from the student-facing [`02a_pre_reflection_group_activity.md`](./02a_pre_reflection_group_activity.md).

## At a Glance

### Before Class

- [ ] Provide the student worksheet without this instructor guide.
- [ ] Arrange teams of two or three.
- [ ] For three students, assign one role each. For two students, assign the first two roles individually and have both students share the Context and claim challenger role.
- [ ] Confirm that students can open the six files in `../data/`.
- [ ] Tell students not to open `../02_case_overview.md` or `../03_lab_notebook.ipynb` yet.

### During the Activity

- [ ] Keep all timestamps in UTC.
- [ ] Require two observations and at least one limitation from each of the three roles.
- [ ] Ask students to name the source and field for each important statement.
- [ ] Remind students that rows labeled **Case example—verify it yourself** do not count toward required entries.
- [ ] Preserve each team's answers before revealing model output.

### Minimum Completed Baseline

A team is ready to continue when it has:

- six sourced observations from the role analysis;
- eight ordered timeline events, including one complicating event;
- three claims with a reasoning type, support status, evidence, and limitations;
- one primary and two alternative hypotheses;
- one strongest conclusion and two explicit uncertainties; and
- two expected report details, one overclaim to avoid, and team initials.

The activity is ungraded. Use the worksheet to discuss timeline accuracy, evidence links, claim type, support status, and uncertainty handling.

## Timing and Facilitation

| Stage | Time | Required output | Instructor action |
|---|---:|---|---|
| Set up | 3 minutes | Three assigned roles across two or three students | Limit sources to raw evidence and reinforce UTC time handling. |
| Analyze assigned artifacts | 8 minutes | Two observations and at least one limitation per role | Ask students to copy exact fields and values. |
| Build the shared timeline | 9 minutes | Eight ordered, sourced events | Require at least one event that complicates the first explanation. |
| Build and challenge claims | 10 minutes | Three claims with type and support status, three hypotheses, and an evidence boundary | Pace 4 minutes for claims, 4 for hypotheses, and 2 for the evidence boundary. Test attribution, transmission, receipt, authorization, and intent language. |
| Report out and preserve baseline | 5 minutes | One-minute report and initialed baseline | Confirm the baseline is complete before the notebook opens. |
| **Total** | **35 minutes** |  |  |

### Role Coaching

- **File and provenance analyst:** What do matching hashes and handling records support? Does a recorded copy prove later transmission?
- **Communications and network analyst:** What does `OUT` record? Does a connection reveal its payload or prove receipt?
- **Context and claim challenger:** Does device location identify its operator? Which conclusions require evidence outside this package?

When students turn an interpretation into a fact, ask:

- “Which exact artifact field records that?”
- “What else could explain the same row?”
- “Does this show preparation, attempted transfer, delivery, or recipient access?”
- “Does this identify a device, account label, or human actor?”

## Instructor Evidence Reference

The entries below are reference answers, not a required script. Students may select a different eight-event timeline when they cite exact evidence and explain omissions.

### Nine Central Incident Events (UTC)

| UTC timestamp | Directly recorded event | Source | Interpretation boundary |
|---|---|---|---|
| `2026-02-15T01:05:22Z` | `/storage/emulated/0/Download/customers_q1.csv` recorded as `created` with SHA-256 `531ec9ebf8f4492754f16b1437f1824995c8bf4ee2f6be74d4f2f13fdf3f2ab5` | `file_events.csv` | Records a file event, not who created the file or why. |
| `2026-02-15T01:06:12Z` | The Downloads copy of `customers_q1.csv` recorded as `accessed` with the same SHA-256 | `file_events.csv` | Does not identify the person or process that accessed it. |
| `2026-02-15T01:07:41Z` | `customers_q1.csv` recorded as `copied` to `/storage/emulated/0/Android/data/com.telegram.messenger/files/Telegram/Documents/customers_q1.csv` with the same SHA-256 | `file_events.csv` | Supports identical recorded contents at two paths, not network transmission or receipt. |
| `2026-02-15T01:07:54Z` | Connection to `api.telegram.org` (`149.154.167.220`), `285901` bytes out, process `org.telegram.messenger` | `network_events.csv` | Timing is consistent with Telegram activity, but payload contents are unknown. |
| `2026-02-15T01:07:58Z` | Telegram message to `@external_consult`, direction `OUT`: “sending that sheet now” | `app_db_messages.csv` | Supports a sharing-related inference, not completed delivery or verified recipient identity. |
| `2026-02-15T01:08:15Z` | Telegram message to `@external_consult`, direction `OUT`: “delete after download” | `app_db_messages.csv` | Does not prove a download occurred or establish intent by itself. |
| `2026-02-15T01:09:39Z` | Connection to `smtp.gmail.com` (`142.250.114.108`), `194221` bytes out, process `com.google.android.gm` | `network_events.csv` | Shows Gmail-process activity, not attachment identity or contents. |
| `2026-02-15T01:09:44Z` | Gmail message to `personal_mail`, direction `OUT`: “see attached export” | `app_db_messages.csv` | Does not identify the attachment as `customers_q1.csv` or prove receipt. |
| `2026-02-15T01:12:04Z` | The Downloads copy of `customers_q1.csv` recorded as `deleted` with the same SHA-256 | `file_events.csv` | Does not establish who deleted it, why, or whether another copy remained. |

### Contextual or Potentially Unrelated Events (UTC)

| UTC timestamp | Directly recorded event | Source | Teaching use |
|---|---|---|---|
| `2026-02-15T00:58:00Z` | Location `40.71274`, `-74.00595`, source `gps` | `location_events.csv` | Approximate device location; not operator identity. |
| `2026-02-15T01:06:00Z` | Location `40.71275`, `-74.00593`, source `wifi` | `location_events.csv` | Consistent with the same general area, subject to source precision. |
| `2026-02-15T01:08:59Z` | `/storage/emulated/0/DCIM/Camera/IMG_20260215_010859.jpg` recorded as `created`; SHA-256 `2a427f455903f62185111b45e22f4f55e7e5a3f7ed4d90dd357b95a8619a185d` | `file_events.csv` | Potentially unrelated event with a distinct hash. |
| `2026-02-15T01:10:08Z` | Connection to `drive.google.com` (`142.250.191.142`), `16992` bytes out, process `com.android.chrome` | `network_events.csv` | No supplied artifact links this payload to the target file. |
| `2026-02-15T01:11:02Z` | Connection to `intranet.corp.local` (`10.40.22.18`), `8422` bytes out, process `com.microsoft.teams` | `network_events.csv` | Potentially unrelated corporate activity. |
| `2026-02-15T01:11:51Z` | Slack message from `#sales-ops`, direction `IN`: “Need customer list for Monday forecast” | `app_db_messages.csv` | Later context; does not establish authorization or motive for earlier events. |
| `2026-02-15T01:12:00Z` | Location `40.71273`, `-74.00590`, source `cell` | `location_events.csv` | Consistent with the same general area, not operator identity. |

### Acquisition and Handling (UTC)

| UTC timestamp | Directly recorded event | Source | Interpretation boundary |
|---|---|---|---|
| `2026-02-18T14:32:11Z` | `Investigator_A` recorded `acquired_image`: “UFED acquisition to encrypted evidence drive” | `chain_of_custody.csv` | Matches the manifest acquisition time; the manifest records a full-file-system acquisition using Cellebrite UFED 7.64. |
| `2026-02-18T15:04:29Z` | `Investigator_A` recorded `computed_hash`: “SHA-256 verified against acquisition log” | `chain_of_custody.csv` | The manifest records image SHA-256 `a5f30f7f6a6c95c17117d4ea03f2a618f9380ca379f6f31df96ab53ac49f58a8`. |
| `2026-02-19T09:10:03Z` | `Analyst_B` recorded `created_working_copy`: “Mounted read-only image; exported SQLite and CSV artifacts” | `chain_of_custody.csv` | Documents handling but does not independently validate every exported row. |

The manifest identifies a Pixel 7 running Android 14, the incident window `2026-02-14T20:00:00Z` through `2026-02-16T04:00:00Z`, and the analysis timezone `America/New_York`. Students should keep this activity in UTC.

## Evidence-Bounded Answer Examples

Accept other wording when students cite exact evidence and state limitations.

### Claims

- **Supported observation:** `file_events.csv` records the same SHA-256 for `customers_q1.csv` in Downloads and Telegram's Documents path at `2026-02-15T01:07:41Z`.
- **Supported inference:** The file-copy, Telegram-message, and Telegram-network events are consistent with preparation for or an attempt at external sharing; they do not establish completed delivery.
- **Supported inference with lower confidence:** Gmail activity may represent a second attempted sharing channel, but the package does not identify or hash the attachment.
- **Unsupported inference:** A named employee deliberately delivered `customers_q1.csv` to an unauthorized recipient through both Telegram and Gmail.

### Competing Hypotheses

1. **Primary:** Device activity is consistent with an attempt to share `customers_q1.csv` outside the organization, particularly through Telegram. Delivery and operator identity remain unconfirmed.
2. **Alternative 1:** The activity was authorized business sharing. No policy, authorization record, vendor registry, or testimony resolves authorization.
3. **Alternative 2:** Some nearby Telegram, Gmail, or network events were unrelated to the target file, or someone other than the investigated employee operated the device. The package lacks attachment metadata, payload capture, session attribution, and authentication evidence.

Alternatives need not be equally likely. They must remain possible under the evidence and identify a finding that could distinguish them.

## Common Overclaims and Interpretation Boundaries

The supplied artifacts alone do not prove:

- successful delivery through Telegram or Gmail;
- that the Gmail attachment was `customers_q1.csv`;
- that `@external_consult` downloaded or opened a file;
- deliberate evidence destruction;
- that either channel or contact was unauthorized;
- that a particular employee operated the phone;
- that a network payload contained the target file; or
- that the same file was transmitted through both services.

Reinforce that matching hashes establish identical recorded file contents at the listed paths, not delivery. Network metadata does not reveal payload contents. Location describes the device, not its operator. Contact labels do not verify human identity or authorization. Chain-of-custody entries document handling but do not independently validate every extracted event.

## Report-Out and Post-Notebook Debrief

During the report-out, listen for one exact observation, one bounded conclusion, and one uncertainty. If groups disagree, ask which additional artifact would best distinguish their hypotheses.

Before opening the notebook, confirm that every group meets the minimum completed-baseline checklist. Students must not revise that baseline after seeing model output.

After the notebook produces its initial report, critique, and revision, direct students to **After the Notebook — Compare with the Reflection Pattern** in their worksheet. Ask:

1. Which baseline observations appeared in the initial report?
2. Which initial claims crossed the evidence boundary?
3. Did the critique identify those problems?
4. Did revision correct the reasoning or only soften its wording?
5. What uncertainty still requires human judgment or additional evidence?
