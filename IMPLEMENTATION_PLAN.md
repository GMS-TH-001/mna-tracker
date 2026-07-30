# MNA_Tracker — Implementation Plan

## Goal
A daily automated agent that searches M&A listing portals (BizBuySell, SynerBrokers, extensible to more), screens deals against predetermined criteria, and writes matching deals into a shared Google Sheet.

Google Sheet: https://docs.google.com/spreadsheets/d/15fB-06Vib6x11aAed1aAAxme9Sbx3dVsnZQD7V7rWk0/edit?usp=sharing

## Decisions made so far
- **Execution platform:** Claude Code scheduled cloud routine (CCR) — chosen over n8n for speed; can migrate later if plaintext-secret exposure or error-handling granularity becomes a real problem.
- **Portal auth:** API keys/tokens per portal, embedded directly in the routine prompt (user explicitly accepted the plaintext-in-prompt tradeoff after being warned).
- **Sheet auth:** Google Sheets/Workspace MCP connector (OAuth-based) — chosen over embedding a service account JSON key.
- **Cadence:** Once every day (exact local run time TBD).
- **Screening dimensions:** industry/sector, financial size (asking price, revenue, EBITDA), location/geography, plus user-specified extra criteria.
- **Sheet columns:** core deal fields + financials + descriptive + broker/contact fields (full list finalized in Sheet setup step below).
- **Portal architecture:** adapter pattern (authenticate → search → parse → normalize) per portal so new sources can be added without touching the core logic.

## Outstanding inputs needed from user (provide whenever ready)
1. BizBuySell API details — base URL, token/key, auth header format.
2. SynerBrokers API details — base URL, token/key, auth header format.
3. Final screening criteria values — industries, price/revenue/EBITDA ranges, geography, other filters (seller financing, years in business, max multiple, etc.).
4. Preferred daily run time (Asia/Calcutta local time) — will be converted to UTC cron.
5. Confirmation that the Google Sheets/Workspace MCP connector is connected at https://claude.ai/customize/connectors.

## Step-by-step build sequence

### 1. Connect Google Sheets MCP connector
User connects the Google Sheets/Workspace connector via https://claude.ai/customize/connectors. Required before the routine can write to the sheet.

### 2. Set up the Google Sheet header row
Header row to match agreed fields, e.g.:

| Column | Description |
|---|---|
| Source Portal | BizBuySell / SynerBrokers / etc. |
| Listing ID / URL | Unique identifier + direct link (dedupe key) |
| Date Found | Date the agent first identified the deal |
| Deal Name / Title | Listing title |
| Industry / Sector | |
| Location / Geography | |
| Asking Price | |
| Revenue | |
| EBITDA / Cash Flow | |
| Multiple | Asking Price / EBITDA, if derivable |
| Description | Short summary |
| Broker / Firm | |
| Broker Contact (phone/email) | |
| Status | New / Reviewed / Passed / etc. (manual column, agent only sets "New") |

### 3. Draft the final routine prompt
Self-contained prompt for the cloud agent, embedding:
- Portal adapter instructions (auth method + endpoints per portal)
- Screening criteria (finalized values)
- Sheet dedupe/update-vs-append logic (keyed on source + listing URL/ID)
- Process flow: authenticate → search → parse/normalize → filter → dedupe against existing sheet rows → write new/update changed → log a run summary
- Operating constraints: never log tokens, respect rate limits, never write malformed/partial rows

This prompt will be reviewed with the user before the routine is created.

### 4. Create the scheduled routine
Via `RemoteTrigger action:"create"`:
- Daily cron expression (converted from user's local run time to UTC)
- `job_config.ccr` with the finalized prompt, model `claude-sonnet-5`, and the Google Sheets MCP connector attached
- `environment_id`: `env_01SChFgBMyPEQQJ4DtpygrZd` (Default environment)

### 5. Test run
Trigger one manual run (`RemoteTrigger action:"run"`) and inspect the sheet output before trusting the daily schedule.

### 6. Review and tune
Check the first live scheduled run, adjust filters/parsing/field mapping as needed based on actual portal data shapes.

## Notes / tradeoffs on record
- Plaintext portal tokens in the routine prompt are visible to anyone with dashboard/API access to the routine. Accepted for now; revisit via n8n's encrypted credential store if this becomes a concern.
- No MCP connector option exists for BizBuySell/SynerBrokers directly — their auth must live in the prompt/config, unlike Sheets access.
- Minimum cloud routine interval is 1 hour; daily cadence is well within range. Cron runs in UTC — user's local timezone is Asia/Calcutta.
