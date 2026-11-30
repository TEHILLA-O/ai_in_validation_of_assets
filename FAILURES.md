# Failure modes, fixes, and results

Honest engineering notes for this project. Nothing here is invented for polish.

## What can go wrong

- **Wrong market inputs.** Prices, rates and multiples are typed in by the user and there is no live feed. Impact: a confident looking valuation built on a stale or mistyped number. Mitigation: every input sits on the assumptions sheet so it can be checked.
- **Discount rate close to the growth rate.** Impact: the terminal value blows up. Mitigation: the WACC versus growth grid makes the sensitivity visible.
- **Excel figures that do not match the app.** OpenPyXL does not calculate workbooks, so a formula could drift from the engine. Mitigation: formula checks run through the Decimal interpreter in `exports/excel/evaluate.py`, and sheets that hold engine values rather than formulas are labelled.
- **A PDF upload that seems to do nothing.** PDF text is not extracted, so an uploaded filing is stored but not turned into statements.
- **Sending data to a language model by accident.** Mitigation: the model provider is off unless a key is set and the user consents, and consent sends a prepared brief of calculated figures, not the uploaded files.
- **Losing the database.** The SQLite file is created in whatever directory the API is started from, so starting it somewhere else looks like an empty app.

## What went wrong

Nothing recorded beyond the limits above. The repository name describes the project more broadly than what it is, a DCF and forecasting tool.

## Results

- 1 November 2026: 35 pytest passed, the frontend built, and an API run covering login, a DCF on the synthetic Northline company, the 120 checks and the Excel export all worked. CI is green.
- Accuracy against real company filings or professional valuation models has not been measured.
