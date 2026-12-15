# Improvement ledger

Why each mechanism exists, what a change was expected to do, and what it did. Rejected ideas stay.

## Root causes
- RC-1: an upstream service refuses or changes, and the script reports that as a real answer.
- RC-2: a wrong argument ends in a Python traceback instead of one line saying what to fix.
- RC-3: licence and data terms of the things we build on were linked, not carried.

## L1 · 2026-12-15 · Say "blocked" when Google blocks, never "no flights"            status: merged
- Root cause: RC-1
- Hypothesis: Google now answers the flight request with HTTP 200, an empty payload and an error code (seen: 9). `fetch` only
  knew the "ErrorResponse" form (code 13), so the new form fell through to "No priced flights found".
- Predicts: YVR to NRT prints a refusal and exits 1; a payload that really has no flights still says so. No other script moves.
- Change: flights.py, any reply without a payload counts as refused; retries stay as they were.
- Actual: YVR-NRT, LHR-JFK and a `dates` run all print BLOCKED and exit 1 (3 of 3). Also found: the old rate-limit message
  never printed, `show` crashed on None first. Prediction held.
- Lineage: extends the throttle check from the first flights version (49adb5e).

## L2 · 2026-12-15 · One-line errors for a bad date, time or zone            status: merged
- Root cause: RC-2
- Predicts: `--tz Nope/Zone`, `--date 17-12-2026` and a past or malformed flight date each print one line and exit non-zero.
- Change: argparse types in transit.py and gtfs.py, a date check in flights.py.
- Actual: 6 of 6 bad inputs give one line and exit 1 or 2. Tokyo plan and Kelowna GTFS lookups unchanged.

## L3 · 2026-12-15 · Carry the full licence of ported code, state the data terms            status: merged
- Root cause: RC-3
- Predicts: no code moves. NOTICE holds fli's whole MIT text (MIT asks for the notice itself, not a link).
- Actual: as predicted.

## Rejected
- R1 · 2026-12-15 · Read the Google Flights results page instead, as fli 0.11 does. A plain request gets Google's "Verifying"
  bot check; passing it means posing as Chrome and clearing cookies. This project does not go around bot checks.
