# Google Sheets layout

Spreadsheet: set `YOUR_SPREADSHEET_ID` in the Sheets modules after import.

## Stock Review (read by [45])

| Col | Field |
|---|---|
| A | Provisional stock ID |
| B | Make from source |
| C | Model from source |
| D | Year from source |
| E | Approved price (EGP) |
| F | Condition |
| G | Mileage |
| H | Color |
| I | Date Added |
| J | Status (`Available`, `Reserved`, `Sold`) |
| K | Source Images |
| L | Additional Notes |
| M | Matched-With |

## Orders Review (read [21], written [7] [24] [31] [42])

| Col | Field | Col | Field |
|---|---|---|---|
| A | Request ID | N | Currency |
| B | Client Name | O | Agreed Price |
| C | Phone Number | P | Agreed Year |
| D | Order Status | Q | **Order Type** (written) |
| E | Lost Reason (if lost) | R | Deposit required |
| F | Make | S | Deposit Amount |
| G | Model | T | Deposit Received |
| H | Condition | U | Update CRM |
| I | Mileage | V | Match Engine Button |
| J | Min Year | W | **Matched-With** (written) |
| K | Max Year | X | CRM Contact ID |
| L | Min Budget | Y | CRM Opportunity ID (lookup key) |
| M | Max Budget | Z | CRM contact link |

Module [24] fills a new row from GHL opportunity custom fields; their GHL field IDs are in the blueprint mapping.
