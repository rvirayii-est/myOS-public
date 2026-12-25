# Test evidence

Recorded evidence, not re-run on 2026-12-26 (this was a docs-only update; no tests were run).

| Date | Commit | Command | Result | Source |
| --- | --- | --- | --- | --- |
| 2026-10-15 | 011f5c9 | `python -m unittest discover -s tests` | README states 52 tests; no captured output is kept in this repository, so treat the pass state as `UNVERIFIED` | `README.md` quick start |
| 2026-12-26 | 31185a3 | static count of `def test_` in `tests/test*.py` | 52 test methods, matching the README count | file check only, no run |

## Not run, and why
- Unit tests: not run on 2026-12-25 or 2026-12-26; both sessions changed docs only, on a shared machine.
- `tests/retrieval_eval.py`, `tests/verify_briefing.py`, `tests/demo_world.py`: helper and evaluation scripts, never recorded as run.
- No CI: the repository has no `.github/workflows`, so there is no automated run on push.

The last code change is 011f5c9 (`f7137b3` only added the license). Re-run the unit tests and record the output here before claiming they pass.
