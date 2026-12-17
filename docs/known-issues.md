# Known issues in the current blueprint

Found while documenting the export of 18 Dec 2026. None are fixed in `blueprint/` yet, so the
committed file matches what runs in Make today.

1. **"matches_found" never matches (all routes).** [20], [30] and [41] compare
   `status = " matches_found"` with a leading space. The agent returns `matches_found`, so the
   test is always false and every request is written as `No_Matches` / `Pre-Order`.
   Fix: `{{if(8.status = "matches_found"; …)}}`.
2. **Wrong field mapped on the GHL routes.** [30] and [41] use `map(29.status; "stock_id")` /
   `map(40.status; "stock_id")`. It should be `map(29.matches; "stock_id")` /
   `map(40.matches; "stock_id")`, as in [20].
3. **GHL order type is always "In-Stock".** The `b1_order_type` body in [19], [32] and [43]
   compares with `"     No_Matches"` (leading spaces), so it never equals `No_Matches` and
   GHL disagrees with the sheet's Order Type. Fix: `= "No_Matches"`.
4. **Parse JSON data structure is a placeholder.** [8], [29] and [40] use "My data structure",
   which only defines a `Test` field. Replace it with one generated from
   `examples/agent-output.json` so `status` and `matches[]` are mapped reliably.
5. **Check the agent token limit.** The three AI agent modules have `tokenLimit` = 50. If that
   is the output limit, the JSON reply can be cut off and Parse JSON will fail. Check the field
   in Make and raise it if needed.
6. **Near misses and the team summary are not used.** The prompt returns `near_misses`,
   `data_issues` and `team_summary`, but nothing writes them anywhere yet.
