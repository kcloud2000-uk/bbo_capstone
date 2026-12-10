---
status: accepted
---

# Submit from a generated submission sheet, not the planner report

In week 5 two agreed overrides were lost: W05-D2 for F5 and W05-D3 for F4. They were recorded only in the reflection, while the workflow said to submit from the planner report `week_NN.md`. Its portal table lists the proposals, and the file is never edited. From now on each weekly submission is entered from a submission sheet, `reports/week_NN_submission.md`. `bbo.submission` generates it from the week's proposals plus the overrides, which are carried as a structured `overrides` field on the agreed decisions in `models/week_NN/facts.json`. The sheet marks every override with its decision id. *(Amended 2026-11-23: the sheet no longer shows the proposal an override replaces. In week 7 that column was read as the query to submit, and all eight proposals were entered in place of the overrides. Every query on the sheet is now one to submit; the proposals stay in the planner report and the fact sheet.)* The planner report stays unedited and now heads its table "Proposals (not for submission)".

Overrides mostly come days after the first review, out of week notes and conversation. The weekly submission workflow is therefore the front end of a deterministic command. It gathers candidate overrides, the user confirms each, and each becomes a decision with `overrides` plus a reflection bullet quoting the query. The workflow then runs `bbo.submission` and shows the sheet. The fact sheet's figures freeze when the reflection is written. Its decisions stay editable, and the sheet can be regenerated, until the week's first result is recorded. A withdrawn override is rewritten as "proposal kept".

## Checks

- `bbo.submission` and `bbo.check_reflection` fail in these cases:
  - an override names a function outside its decision;
  - a function is overridden twice;
  - a query is not six decimals in [0, 0.999999], has the wrong dimension, or equals the proposal;
  - the reflection lacks a decision bullet for the override or does not quote its query in backticks;
  - an existing sheet is stale.
- `bbo.record` refuses a query that differs from the sheet unless given `--not-as-agreed`. It compares at six decimals, because older rows drop trailing zeros (`0.62842`). The row always holds what the portal received. Without a sheet it warns.
- The next week's fact sheet marks such a query `submitted_as_agreed: false`, and the planner report lists it under "Submitted not as agreed". The reflection then needs a decision on it, as for a surprise flag.

## Considered Options

- **Notify the user before submission.** Rejected as the fix. Week 5's reflection already said "two portal entries are overridden", and the overrides were still lost, because the notice lived outside the place the user submits from. It is kept as an extra prompt: the skill shows the sheet in chat.
- **Patch overrides into the planner report's table.** Rejected. It breaks the rule that generated reports are never edited, defeats the reproducibility re-run comparison, and `bbo.suggest` overwrites the file on a re-run.
- **A hand-written submission sheet, or the sheet as the store of overrides.** Rejected. The six queries that are not overridden could be mistyped, an override could exist without an agreed decision, and the override query would be written in two or three places that can drift apart. That drift is what failed in week 5.
- **An agent writes the sheet straight from the week notes and conversation.** Rejected. The sheet could not be checked, and a re-run could change other rows. That automates the week-5 transcription failure.
- **Overrides in a separate file, or parsed from the reflection's prose.** Rejected. The first is a second copy of the decision; the second parses prose that the checker reads only for figures.

## Consequences

- Weeks 1–4 had no overrides, and week 5 has no sheet: a sheet written afterwards would show queries that were never submitted. W06-D1 records the week-5 loss. Week 6 is the first week with a sheet.
