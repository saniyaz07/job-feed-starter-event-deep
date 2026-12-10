- What broke:
  1. `normalize_city` looked up `CITY_ALIASES` before lowercasing, missing `"Bangalore"`.
  2. `min_years` returned `nums[-1]` instead of the smallest number, misclassifying `"0-2 yrs"` and `"1-3 years"`.
  3. `dedupe` matched raw `(company, title, city)` case-sensitively and ignored city aliases.
- What changed:
  - Fixed `normalize_city`, `min_years`, and `dedupe` in `jobfeed/feed.py`.
  - Added `search(jobs, city=None, role_contains=None, fresher_only=True)` sorted newest first.
  - Added `app.py` with `GET /jobs?city=...&q=...` using FastAPI.
- What was thrown away / skipped:
  - Skipped the frontend track (only one track required) and did not deploy the API to a live host.
