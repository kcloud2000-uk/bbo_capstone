# `observations.csv` format

One file per objective function at `data/function_F/observations.csv`, holding the **observations** from weekly submissions. The initial data stays in the `.npy` files and is never copied here. Written by `bbo.record` (`bbo.data.append_observation`), read by `bbo.data.load`.

## Columns

| Column | Type | Meaning |
|---|---|---|
| `week` | integer 1-13 | Week of the weekly submission. Unique within the file. |
| `x1` ... `xd` | decimal | Query coordinates in `[0, 1)`, exactly as submitted. `bbo.record` writes six decimal places; any float parses, so hand-written values with fewer places (`0.62842`) are fine. `d` is the function's input dimension, so the number of `x` columns differs by function. |
| `y` | float | Output the portal returned, unrounded and not normalised. Written with `repr`, so very small values appear in scientific notation (`1.2e-09`). |

Header order is always `week`, `x1`..`xd`, `y`.

## Rules

- **One row per week.** Recording a week that already exists raises `ValueError`. To correct a mistake, edit the file by hand.
- **Checked against the submission sheet.** When `reports/week_NN_submission.md` exists, `bbo.record` compares the query with the agreed one at six decimals (so `0.62842` equals `0.628420`) and refuses a different one unless given `--not-as-agreed`. The row always holds the query the portal actually received; the flag only makes a mismatch deliberate. Weeks without a sheet (1–5) are recorded with a warning.
- **Append-only.** Rows are appended in the order recorded, so file order need not be week order. `load` sorts by `week`.
- **Dimension is fixed** by the initial data. A query with the wrong number of coordinates raises `ValueError`.
- **Encoding:** UTF-8, comma-separated, no quoting needed. New rows end in `\n`; rows written in earlier weeks may end in `\r\n`. The reader accepts either.
- **Created on first record.** A function with no observations has no file; `load` then returns only the initial data.
- Commit these files. They are the only record of the portal's responses.

## Examples

`data/function_1/observations.csv` (2-D):

```csv
week,x1,x2,y
1,0.410000,0.550000,1.2e-09
```

`data/function_3/observations.csv` (3-D):

```csv
week,x1,x2,x3,y
1,0.410000,0.550000,0.390000,-0.0201
```

The `x` columns are the query string split on `-`: `0.410000-0.550000-0.390000` becomes `0.410000,0.550000,0.390000`.
