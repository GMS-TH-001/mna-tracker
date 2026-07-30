# Session Summary — MNA_Tracker Planning

Recap of the conversation that produced this project's plan and prompt, kept here so
context isn't lost between sessions.

## Request
Build an agent that searches M&A listing portals (BizBuySell, SynerBrokers,
extensible to more) to identify deals matching predetermined screening parameters,
authenticating to each portal via API tokens, and writing identified deals + their
listing links into a shared Google Sheet.

Sheet: https://docs.google.com/spreadsheets/d/15fB-06Vib6x11aAed1aAAxme9Sbx3dVsnZQD7V7rWk0/edit?usp=sharing

## Key decisions made
- **Platform:** Claude Code scheduled cloud routine (CCR), not n8n — chosen for
  speed since it already covers scheduling + Sheets access (via MCP) + adaptive
  parsing. n8n remains a fallback if plaintext-secret exposure or the need for
  finer-grained per-node retry/error handling becomes a real problem later.
- **Cadence:** once per day (exact time still TBD).
- **Portal auth:** API keys/tokens per portal (user already has these), embedded
  directly in the routine's prompt/config. User was explicitly warned this is
  plaintext, visible to anyone with dashboard/API access to the routine, and
  confirmed they're okay with that tradeoff.
- **Sheet auth:** Google Sheets/Workspace MCP connector (OAuth-based) — chosen over
  embedding a Google service-account JSON key, since MCP keeps the credential out of
  the routine's plaintext config.
- **Extensibility:** portal integrations follow an adapter pattern (authenticate →
  search → parse → normalize) so more listing sites can be added later without
  reworking the core agent logic.
- **Screening dimensions confirmed:** financial size (revenue, EBITDA, asking
  price), industry/sector, location/geography, plus user-specified extra criteria —
  exact values still to be provided.
- **Sheet columns confirmed:** core deal identifiers + financials + descriptive
  fields + broker/contact fields (full list in PROMPT.md).

## Environment findings
- Working directory is not a git repo.
- No scheduled cloud routines exist yet (`RemoteTrigger action:"list"` returned
  empty).
- No MCP connectors are currently connected — the Google Sheets/Workspace connector
  must be connected by the user at https://claude.ai/customize/connectors before the
  routine can write to the sheet.
- Available environment for the routine: `env_01SChFgBMyPEQQJ4DtpygrZd` ("Default").

## Deferred by user
User said: "I will give you these details later. Ask me later." — the following
should NOT be proactively re-asked, only picked up once the user volunteers them:
- BizBuySell API base URL / token / auth header format
- SynerBrokers API base URL / token / auth header format
- Finalized screening criteria values
- Preferred daily run time (Asia/Calcutta local time)
- Confirmation that the Google Sheets/Workspace MCP connector is connected

## Artifacts produced this session
- `IMPLEMENTATION_PLAN.md` — step-by-step build sequence and decisions log.
- `PROMPT.md` — canonical M&A Deal Sourcing Agent task spec (role, data sources,
  auth, screening criteria, deal fields, sheet output rules, process flow, operating
  constraints, open items).
- `SESSION_SUMMARY.md` — this file.

## Next steps (unchanged, waiting on user input)
1. User sends portal API details, finalized criteria, and preferred run time.
2. User connects the Google Sheets/Workspace MCP connector.
3. Set the Google Sheet's header row to match `PROMPT.md`'s Deal Fields section.
4. Draft the final routine prompt (PROMPT.md + finalized details), review with user.
5. Create the scheduled routine via `RemoteTrigger action:"create"`.
6. Manual test run, inspect sheet output.
7. Review first real daily run, tune filters/parsing as needed.
