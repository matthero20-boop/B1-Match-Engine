# B1 MatchEngine (Make.com)

Make.com scenario that matches B1 Performance motorcycle requests against the stock sheet using an AI agent, then writes the result to Google Sheets and GoHighLevel.

- **Trigger:** one webhook, called by the "Match Engine" button on the Orders Review sheet or by a GoHighLevel workflow.
- **Matching:** the whole Stock Review sheet plus the customer's request go to a Make AI agent with the MatchEngine prompt (`prompts/`). The agent returns up to 3 matches and 3 near misses as JSON.
- **Output:** matched stock IDs and the order type (In-Stock / Pre-Order) go to the request's Orders Review row and to the GHL opportunity's custom fields. Opportunities that aren't on the sheet yet are added first.

```
blueprint/match-engine.blueprint.json   the scenario, ready to import (IDs replaced with placeholders)
prompts/matchengine-system-prompt.md    the AI agent's system prompt
docs/flow.md                            module-by-module flow, routes and what gets written
docs/sheets.md                          Stock Review and Orders Review columns
docs/known-issues.md                    bugs found in the current version
examples/                               webhook payloads and a sample agent reply
scripts/sanitize.py                     clean a fresh export before committing
scripts/describe.py                     print the module tree of a blueprint
```

## Import into Make

1. In Make: **Create a new scenario → ⋯ → Import Blueprint** → choose `blueprint/match-engine.blueprint.json`.
2. Re-select the connections when Make asks: Google Sheets, HighLevel (location B1) and the Make AI agent connection. The webhook gets a new URL. Update the sheet's Apps Script and the GHL workflow to call it.
3. In every Google Sheets module, replace `YOUR_SPREADSHEET_ID` with the B1 spreadsheet.
4. In [24] (Add a row), column Z, replace `YOUR_GHL_LOCATION_ID` in the contact link.
5. Run once with `examples/webhook-from-sheets.json` (Run once → send the payload to the webhook URL).

## Updating the repo after changing the scenario in Make

```bash
# Export from Make: ⋯ → Export Blueprint, save as raw/match-engine.raw.json (git-ignored)
python3 scripts/sanitize.py raw/match-engine.raw.json
python3 scripts/describe.py          # quick look at the module tree
git diff blueprint/                  # review what changed
git commit -am "MatchEngine: <what you changed>"
```

Copy `scripts/sanitize.local.example.json` to `scripts/sanitize.local.json` (git-ignored) with the real IDs once. `sanitize.py` then swaps the spreadsheet ID, GHL location ID and account email for placeholders, and warns if it sees anything that looks like a key or token. Make blueprints don't contain connection secrets, only connection numbers.

## Known issues

See `docs/known-issues.md`. In short: a stray space in `" matches_found"` makes every request come out as `No_Matches`, and the two GHL routes map `status` instead of `matches`. Fix them in Make, re-export, and commit.
