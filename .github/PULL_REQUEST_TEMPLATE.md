## Summary
<!-- Briefly describe what changed and why. -->

## Verification

- [ ] `pre-commit run --all-files` (or `ruff check` and `ruff format --check`)
- [ ] `ty check src`
- [ ] `pytest`
- [ ] Checked against live Atlantic / Amuse Labs services (`pytest -m live` or `python scripts/live_check.py`, if applicable — never include cookies)
