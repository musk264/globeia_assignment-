# Understand and present PaperTrail

## 1. Start it
Install Node.js 24 LTS. Open a terminal in this source folder, run `npm ci`, `npm test`, `npm start`. Navigate to http://localhost:3000. The demo date is January 11, 2027. The JSON is intentionally messy, just as in the assignment.

## 2. Understand the code (beginner friendly)
- `data/orders.json`: source data supplied by Globeia.
- `shared/rules.ts`: the most important code. Each function has one purpose. `addWorkingDays` moves one calendar day forward, counts only Monday–Friday, and stops on the required target day. `riskFor` compares today's date with the calculated target. `applyChange` checks a rule before returning an updated order. `priorities` filters out blocked and delivered orders, sorts by earliest effective deadline, and takes ten.
- `server/config.ts`: one place for the fixed date.
- `server/db.ts`: uses SQLite, which acts like a small database file; opens the database, creates tables and imports each unique reference. An SQL transaction ensures the update and audit history are saved together or neither is saved.
- `server/app.ts`: HTTP endpoints. React sends a request, Express validates it, the database stores the result and returns JSON. The tracking endpoint returns safe fields rather than the whole record.
- `src/main.tsx`: React renders cards, orders, filters, drawer, priority queue and customer lookup. State variables track filter selections and inputs.
- `tests/rules.test.ts`: direct tests of small functions and the database.
- `tests/api.test.ts`: runs an actual temporary server and sends HTTP requests, proving validation doesn't depend on UI buttons.

## 3. A hands-on change before your interview
Try changing the fingerprint target from 3 to 4 in `shared/rules.ts`. Run tests and observe which tests fail. Change it back, then rerun tests. Explain why the existing assertions change. Next try the hold form with a blank reason through the API test; the backend must reject it even if UI validation is bypassed. This is a useful new-tool learning experience only after you actually do it.

## 4. Suggested demo recording (3–5 minutes)
Record your own screen, preferably with your voice. This is an outline, not a script to read verbatim. The optional captioned demo is based on actual app views; your own recording is stronger evidence of ownership.

- **0:00–0:35** — Introduce the problem: late orders and customer status questions. Show all-orders view and fixed demo date. Point out 12 records and the metrics.
- **0:35–1:05** — Filter Late, then At risk. Explain how the working-day due date is counted and why customer deadline is separate.
- **1:05–1:55** — Open PT-1003. Type your staff name, put the order on hold with a real demo reason, resume, advance and show audit history. Demonstrate duplicate warning on PT-1007 or missing reason on PT-1009.
- **1:55–2:35** — Show priority queue. Explain earlier of service target and customer deadline, separate blocked list, and one bad ranking case (different effort sizes).
- **2:35–3:00** — Visit customer tracking with PT-1003 / mei.tanaka@example.com. Show status and explain why internal reasons and history are not returned.
- **3:00–3:45** — Open `shared/rules.ts` and explain `applyChange` or `priorities` line by line, and show `npm test`. Mention what you learned, your actual AI use, and a next step.

## 5. Interview practice
**Why use SQLite?** Easy local setup, relational tables, persists between runs. Node 24 has a built-in SQLite API.

**How do you prevent stage skipping?** The server accepts only advance, hold or resume. Advance computes the next legal stage from the current database record. Delivered is terminal; held orders must resume first.

**Why is there a transaction?** If audit logging fails, the stage update rolls back. Otherwise the staff might see a changed order without who changed it.

**How do you calculate 2 working days?** Move one calendar day a time and count weekdays. Friday + two working days is Tuesday.

**Why not merge duplicate Priya records?** Matching details suggest a duplicate but references differ. Operations needs to verify before merging.

**What is the priority algorithm's weakness?** It ignores effort and dependency cost, so it may rank something urgent but difficult above a quick task.

**How is customer data protected?** Lookup checks both reference and normalized email; projection includes only safe fields. A production service needs more security: authentication, authorization and rate limiting.

## 6. Publish to your own GitHub
Use the included Git history bundle if available: `git clone papertrail-history.bundle papertrail`. Alternatively, use the extracted source and initialize a fresh Git repository yourself (history bundle is preferable). Create an empty repository in your GitHub account called `papertrail-order-tracker`, then in your local repo run:
```bash
git remote add origin https://github.com/YOUR_USERNAME/papertrail-order-tracker.git
git push -u origin HEAD:main
```
Replace YOUR_USERNAME with your real username. Read and update the README's candidate checklist truthfully, commit your own changes, push, and submit your actual repository URL and recording. Do not upload database files, dependencies, API credentials or unrelated files.
