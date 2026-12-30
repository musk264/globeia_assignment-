# PaperTrail — order tracking
A small full-stack app for the Globeia internship exercise. React + TypeScript frontend, Express API, and SQLite via Node's built-in `node:sqlite` module. The operations dashboard and customer tracking are separate routes.

## Run locally
Install Node.js **24 LTS** and Git first. After cloning the repository or extracting the source folder, open its terminal and run these three commands:
```bash
npm ci
npm test
npm start
```
Open **http://localhost:3000**. Customer tracking is at **http://localhost:3000/track**. The server builds the UI automatically and seeds the database from `data/orders.json` on its first run. Tests use an isolated in-memory database and do not modify the demonstration database.

The default business date is **Monday 11 January 2027** in `server/config.ts`. Set `PAPERTRAIL_TODAY` to a different ISO date if needed; e.g. PowerShell: `$env:PAPERTRAIL_TODAY="2027-01-12"` before starting. Stop the server before deleting `data/orders.sqlite` to reset the demo. Data otherwise persists across restarts.

## App tour
- **All orders**: search by reference, customer or service; filter by stage and risk; see SLA target and customer deadlines.
- **Details**: enter staff name; advance exactly one stage, place on hold with a reason, or resume from hold. Every successful mutation records actor, action, old/new stage, reason and real UTC timestamp in SQLite.
- **Today's priority**: ranked actionable worklist and a separate blocked-order follow-up area.
- **Customer tracking**: enter matching reference and email. Only public status fields are returned, including a friendly message; no internal hold reason, customer email, duplicate flag or audit entries.

Try PT-1003 with `mei.tanaka@example.com` to see email normalization. Try PT-1009 to see a missing legacy hold reason. PT-1007/1008 are flagged as possible duplicates.

## Rules and decisions
1. **SLA** is calculated from the received date, excluding that date, weekends only. Due date is based on service target (10/7/3 working days); public holidays excluded from consideration as instructed. A target of 10 days for PT-1001 yields 7 January. Late means due date strictly before the demo date and not delivered. At risk means due today through the second following working day, inclusive. Delivered orders never appear late or at risk.
2. **Customer needed-by** is separate from SLA, not a new service target. It affects priority only. Dates are ISO strings and working-day calculations use UTC to avoid timezone problems.
3. **Hold** does not stop the SLA clock because the brief does not specify pausing. Resume restores the preceding stage and clears the active hold metadata; stageSince resets to the business date of the action. Delivered is terminal. Hold requires nonblank reason. A stale expected stage is rejected. The API accepts actions rather than user-controlled stage values; actions and audit inserts are atomic in a transaction.
4. **Untidy data**: normalize email case and trim whitespace. Use reference as primary key; never deduplicate by customer alone. Same email/service/received date indicates a possible duplicate, not proof; retain both references. PT-1009 has no original hold reason; display a warning and permit valid resume rather than fabricate information. No fictional pre-import history is generated.
5. **Audit dates**: the configured date is used for business status and risk; history uses actual clock timestamps for when the app's change was made.
6. **Security scope**: the brief says staff login is not needed; operations routes therefore assume an internal trusted demo. Do not deploy publicly with real customer data without authentication, authorization, rate limiting and appropriate privacy protections. The customer route uses POST and returns a generic mismatch error and explicit safe-field projection. Reference+email alone is not strong authentication.

## Part 2 — picking ten orders (under 200 words)
I rank open, actionable orders by the earlier of their service due date and the customer-needed date (if supplied). This prioritizes orders overdue or due soon and recognizes a customer's earlier deadline even when the service target is later. Ties are broken by SLA due date, stage-entry date, then reference so the result is reproducible. I exclude delivered and blocked orders, and show the latter in a separate follow-up list; a blocked order cannot be advanced until its blocker is resolved. Possible duplicates stay visible with warnings instead of being silently removed. If fewer than ten orders can be worked on, the queue returns fewer. This approach could pick badly if a quick, less urgent order could be completed before a long-running urgent order, or if an urgent hold can be resolved immediately. I'd ask the operations lead about expected effort, external dependencies and whether resolving holds counts toward her ten orders.

## Architecture and API
```
React (src/main.tsx) → JSON HTTP API (server/app.ts)
                       → pure rules (shared/rules.ts)
                       → SQLite store (server/db.ts)
```
| Method & route | Purpose |
|---|---|
| GET /api/orders?stage=RECEIVED&risk=AT_RISK | List and optional filters, with priority list |
| GET /api/orders/:reference/history | Audit history |
| POST /api/orders/:reference/change | JSON: action (advance/hold/resume), actor, reason for hold, optional expectedStage |
| POST /api/track | JSON: reference, email; public fields only |

The UI combines stage, risk and text search locally for the small dataset; API stage/risk filters are also available. Parameterized SQL avoids string interpolation. SQLite stores orders and history as two relational tables joined by reference.

## Tests
`npm test` checks 9 cases: working days and weekend receipt, risk boundaries and delivered state, hold and resume, terminal and stale transitions, sample data quality, priority ranking/cap, safe public projection, audit consistency, real HTTP paths and invalid actions. `npm run build` type-checks TypeScript and builds React. Automated tests are reproducible from a clean install.

Expected initial data: 12 orders, 11 open, 4 late, 4 at risk, 2 on hold, 9 actionable priorities. PT-1001 is highest priority; PT-1009 is late but blocked.

## New tool and AI disclosure — personalize before submitting
This project was implemented with substantial ChatGPT assistance. ChatGPT drafted the TypeScript/React/Express/SQLite code, automated tests and this README, built and ran the tests. One design change made during review was to remove the explicit operations-dashboard link from the public customer header; the API still must be protected with authentication in production. Do not claim that you personally wrote or checked code you have not reviewed.

**Candidate checklist:** Choose the tool that is genuinely new to you (for example TypeScript, React, or Node's SQLite module). Run the app and tests, edit a small rule yourself, then replace this paragraph with your actual new-tool learning experience: how you learned it, one thing that confused you, what you tried, and what you understand now. Add your actual AI usage and checks beyond the AI's own test run. Record your actual time spent, not an invented estimate. See `WALKTHROUGH.md` for the learning exercise and 3–5 minute recording outline.

## Limitations and next steps
A deliberately small demonstration, not production software. No staff authentication, pagination, notification delivery, concurrency version counter, business-holiday calendar, duplicate merge or manual SLA overrides. Priority assumes equal effort, ignores external timing, and doesn't automatically resolve holds. A true production implementation would add role-based access, migration management, immutable audit protection, optimistic versioning, rate limiting, accessibility testing, and operational feedback on queue ranking. An operations lead should validate the priority rule before rollout.
