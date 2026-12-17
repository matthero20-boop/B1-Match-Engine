# How the scenario runs

```mermaid
flowchart TD
  W["[3] Webhook<br/>Match-Engine (From Sheets)"] --> S["[45] Sheets: search rows<br/>Stock Review"]
  S --> A["[46] Array aggregator<br/>whole stock list"]
  A --> R{"[12] Router"}
  R -- "source = google_sheets" --> AI1["[5] AI agent<br/>MatchEngine prompt"]
  AI1 --> P1["[8] Parse JSON"] --> V1["[20] Set var<br/>Provision Stock"] --> U1["[7] Sheets: update row<br/>Orders Review (Q, W)"] --> G1["[19] GHL: PUT opportunity<br/>custom fields"]
  R -- "contact_id exists" --> F["[21] Sheets: search Orders Review<br/>col Y = opportunity id"]
  F --> R2{"[22] Router"}
  R2 -- "row found" --> AI2["[28] AI agent"] --> P2["[29] Parse JSON"] --> V2["[30] Set var"] --> U2["[31] Sheets: update row"] --> G2["[32] GHL: PUT opportunity"]
  R2 -- "no row" --> O["[34] GHL: get opportunity"] --> N["[24] Sheets: add row<br/>Orders Review"] --> AI3["[39] AI agent"] --> P3["[40] Parse JSON"] --> V3["[41] Set var"] --> U3["[42] Sheets: update row"] --> G3["[43] GHL: PUT opportunity"]
```

## Trigger

One custom webhook ([3]) receives two kinds of calls:

| Caller | How it's recognised | Example |
|---|---|---|
| The "Match Engine" button on the Orders Review sheet (Apps Script) | `source` = `google_sheets` | `examples/webhook-from-sheets.json` |
| A GoHighLevel workflow | `contact_id` is present | `examples/webhook-from-ghl.json` |

Both routes first load the full **Stock Review** sheet ([45]) and aggregate it into one array ([46]) that goes to the AI agent as "Current stock".

## Routes

1. **Google Sheets Start**: the request row came in the webhook. The agent matches it, the result is written back to that row (`row_number`) and to the GHL opportunity (`crm_opportunity_id`).
2. **GHL Start**: looks for the opportunity on Orders Review (column Y).
   - **Found Request**: matches the existing row, then updates the sheet and GHL.
   - **New Request**: reads the opportunity from GHL ([34]), adds it as a new Orders Review row with status `Qualified - Matching` ([24]), then matches it and updates the new row and GHL.

## What gets written

| Where | Field | Value |
|---|---|---|
| Orders Review | Q · Order Type | `Pre-Order` if no matches, else `In-Stock` |
| Orders Review | W · Matched-With | matched stock IDs, one per line, or `No_Matches` |
| GHL opportunity | `match_engine_output` | same as Matched-With |
| GHL opportunity | `b1_order_type` | `Pre-Order` / `In-Stock` |
