# PriceService History Log

## 2026-12-12 — Server2 test-runner admission

Talit hotfix `chg_priceservice_010`; Akasha task `6b11b33bde12668cdcff3a7d`.
Pinned Cryptofund20xShared to `237fd966852ae36a2aec2ba2b231d4357ebb0ca5`, matching the running image's library 1.1.64. Future image builds now use that fixed commit instead of a floating Shared dependency; this change does not advance the service to current Shared 1.1.79. Removed pytest from runtime `requirements.txt` and added the test dependencies to `requirements-test.txt`. Server2 run `77e0c569-5dda-4c9c-b6f2-b4985d6cca51` of `1b3032254f073fb4ad44eef7915e995970fbabf3` (2026-12-12T16:27:49Z to 16:37:28Z): passed, `33 passed in 1.20s`; evidence in `docs/investigations/evidence/`. An earlier attempt on the same commit (run `f1f52592`) aborted at launch with `prelaunch_admission_changed` after a Saver deploy and was re-run once. Tests were not run on this laptop. Later task `6b1d38a4faf6b7464a55ea75` converges the services on one Shared version.
