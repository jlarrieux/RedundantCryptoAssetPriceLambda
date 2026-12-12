# PriceService — Project Status

**Last updated:** 2026-12-12 (chg_priceservice_010 — server2 test-runner admission; see Completed stage)
**Anchor:** main @ d88a099 (code change b72c97e, release d88a099) (v1.0.13, deployed and live-verified by 2026-11-05 16:40 CST, Nomad job version 43, 12/12 allocations running)
**Status:** active

> Descriptive, not normative. Specs/ADRs/README/Akasha win on conflict; disagreement means THIS file is stale.

## At a glance

| Question | Current state |
| --- | --- |
| Service health | 12/12 Nomad allocations running, deployment successful, `/price/weth`, `/prices` and `/` answered 200 on all 12 instances (job version 43, 2026-11-05 16:40 CST) |
| Current deployment | v1.0.13, digest `sha256:4eee7639928b408012e95bd75893da78f4ac8f5a7f5e900e7cd8b0a9a5598c68` |
| Latest change | `GET /transform-asset` and the hand-copied `transformer.py` mapping (24 of 57 keys drifted from PricePopulator's, two stale) are removed; the path now answers like any unknown path (404). Specified by the new `price-service-api-surface` capability. Akasha 6aea987a. |
| Verification | 33 passed twice (random order and `-p no:randomly`), matching the baseline; three Overlord mutants (re-adding the route, `/metrics` 500, `/` 204) each fail the named route test; `price_app.py` inside the running allocation equals the reviewed file (`2122f768…`), `transformer.py` absent, `APP_VERSION` 1.0.13; on all 12 instances `/transform-asset?asset=BTC` and `/nope` returned an identical 404 and `/price/weth` still carried `observed_at`. |
| Tests | Server2 passed (33 tests, see Completed stage); never run locally for this change. Test dependencies are isolated in `requirements-test.txt`; runtime requirements no longer install pytest. |
| Top risk | A caller the audit could not see (Nomad job files outside the repos, non-family repos, Elasticsearch access logs, requests older than the roughly 42-day metric retention) would now receive 404. Detect it in the Uvicorn access log; rollback is reverting `b72c97e` and redeploying. A hash written before PricePopulator v1.0.18 still lacks `observed_at` until its next 4-minute write; consumers must treat a missing key as unavailable. |

## What this project is

PriceService provides cached cryptocurrency prices. The authoritative definition
of done for the most recent change is [Akasha task
"PricePopulator/Ferengi: suppress persistent-failure alerting for
CoinGecko-delisted assets"](http://192.168.1.252:8686/api/items/6a95acef868bdef65eec6244)
in the Cryptofund20x project.

## Completed stage

**Server2 test-runner admission (2026-12-12, `chg_priceservice_010`, Talit hotfix; Akasha `6b11b33bde12668cdcff3a7d`).** Pinned Cryptofund20xShared to `237fd966852ae36a2aec2ba2b231d4357ebb0ca5`, matching the running image's library 1.1.64. Future image builds therefore switch from a floating Shared dependency to that fixed commit; this does not advance the service to current Shared 1.1.79. Removed pytest from runtime `requirements.txt` and added pytest 9.2.0 plus pytest-asyncio 1.3.0 in `requirements-test.txt`, with pytest's asyncio settings and plugin exclusion for runner compatibility. Added a hermetic root AWS test environment. Server2 run `77e0c569-5dda-4c9c-b6f2-b4985d6cca51` of `1b3032254f073fb4ad44eef7915e995970fbabf3` (2026-12-12T16:27:49Z to 16:37:28Z): passed, `33 passed in 1.20s`; evidence in `docs/investigations/evidence/`. An earlier attempt on the same commit (run `f1f52592`) aborted at launch with `prelaunch_admission_changed` after a Saver deploy and was re-run once. Tests were not run on this laptop. A later task, `6b1d38a4faf6b7464a55ea75`, converges the services on one Shared version.

**Stale transform copy and endpoint removed (2026-11-05, `chg_priceservice_009`, Full Talaria with a director, gpt-6-luna for all roles, merged 2026-11-05T22:27Z (2026-11-05 16:27 CST); change commit `b72c97e`, release `d88a099`, deployed v1.0.13, Nomad job version 43).** Akasha `6aea987a369f9e8777464dff`. PriceService's `transformer.py` was a hand copy of PricePopulator's mapping, reachable only through `GET /transform-asset`; the price endpoints never called it. The Overlord's read-only audit found no request for the endpoint in the roughly 42 days of metric history (zero `transform-asset` series under any job; the job's own series are `price_single` and `price_multiple`), no Grafana dashboard or alert reference, and no caller in nine family repos, so the route, its import and metrics, and the module were removed rather than realigned (aligning would keep a second copy of a mapping PricePopulator owns). The audit did not cover Nomad job files outside the repos, non-family repos or Elasticsearch access logs. The removed path now returns the same 404 status, content type and body as any unregistered path; `/`, `/price/<asset>`, `/prices` and `/metrics` are unchanged. Tests in `tests/test_price_service_logging.py` go through the real Quart app; the new main spec is `openspec/specs/price-service-api-surface/spec.md` and the README lists the remaining routes.

**Producer observation time returned by the reader (2026-11-03, `chg_priceservice_008`, Full Talaria with a director, gpt-6-luna for all roles, merged 2026-11-04T00:58:57Z (2026-11-03 18:58 CST); commits `a2a6b69` and release `c84afc9`, deployed v1.0.12, Nomad job version 42).** Akasha `6ae9bcf102b3a6140d174f38`. `price_single` copies `observed_at` into its response only when the Redis hash contains it; the key is omitted when absent, never `null`, never a request-time clock, never derived from the legacy `timestamp`. `GET /prices` keeps returning the raw per-asset hash, so it already carried `observed_at` and `timestamp` from the producer deploy on; this change makes that an explicit, tested contract and keeps the `{"prices": [success_dict, failed_list]}` envelope. New capability `price-observation-time`; tests in `tests/test_price_observed_at_api.py` drive the real Quart routes with Redis faked at the client boundary.

**Ambiguous failure metric split into two unambiguous counters (2026-09-16, `chg_priceservice_007`, Talit hotfix, genuine dual LGTM round 1, auto-merged; commit `c264efd`, deployed v1.0.11, Nomad job version 40).** Closes Akasha `6a8afa92f34fb84c8cd9a39e`, narrowed by an earlier partial fix (`chg_pricepopulator_006`'s `KNOWN_UNRESOLVABLE_ASSETS` allowlist). `price_service_complete_batch_failures_total{type="batch"|"single"}` conflated a genuine Redis pipeline failure signal with ordinary single-asset cache-miss noise under one counter name — a dashboard reading it unfiltered would see a misleading failure rate.

**Verified first, before deciding anything:** searched all 25-30 Grafana dashboards and all 69 Grafana alert rules for any reference to the old metric name. Zero matches anywhere — the one similarly-named alert ("Saver Batch Failure") queries a completely unrelated Saver-owned metric. No dashboard or alert currently reads this metric in any form, so the false-failure-rate risk this task worried about was not reaching anyone today.

**Given zero current consumers, restructured the metric now rather than leaving it ambiguous for a future dashboard author.** Split into `price_service_batch_redis_errors_total` (the genuine Redis error signal) and `price_service_single_cache_miss_total` (the ordinary cache-miss signal, same `KNOWN_UNRESOLVABLE_ASSETS` exclusion preserved). Same increment conditions, same call sites — purely a naming/structure change with zero behavior change. Live `openspec/specs/redis-batch-optimization/spec.md`, README, and tests updated; historical references (this file's own prior entries, archived OpenSpec changes, `investigation/` root-cause evidence) correctly left untouched.

Independently verified by the Overlord: full suite re-run fresh — 25 passed, matching the implementer's count exactly. Deployed v1.0.11 (job version 40, 12/12 healthy); live-verified via `nomad alloc exec` + a direct `curl` to the real allocation's own `/metrics` endpoint — both new counter names genuinely served, old name confirmed absent from deployed source.

**Debug `print()` statements converted to `logger.debug()` (2026-09-15, `chg_priceservice_006`, Talit hotfix, genuine dual LGTM round 1, auto-merged; commit `cef50da`).** Closes Akasha `69d97ee0df08d2f1594f0252`. Two leftover debug statements in `/price` and `/prices` dumped full request headers to stdout on every request, unconditionally — bypassing this file's own `CustomFormatter`/`TraceContextFilter` logging pipeline and its `INFO`-level gate entirely, so Filebeat shipped the resulting spam to Elasticsearch regardless of configured verbosity.

Converted to `logger.debug(...)`, matching the pattern already used elsewhere in the same handlers — silent by default at the configured `INFO` level, available on demand at `DEBUG`, and structured/trace-correlated like every other log line when it does fire. An existing test asserting the exact `logger.debug` call sequence was updated to account for the two new debug calls now appearing in it. Full suite: 24 passed, 0 regressions. Deployed v1.0.10, Nomad job version 39; live-verified post-deploy that the old raw `[DEBUG price_app` pattern no longer appears in a real allocation's logs, alongside genuine production traffic (`/prices?assets=weth,usdc` from Saver's own polling cycle).

**Release-path git push gap fixed (2026-09-14, `chg_priceservice_004`, Talit hotfix, genuine dual LGTM round 1, auto-merged; commit `171b1f3`).** Closes the PriceService slice of the fleet-wide consolidated task `6aa896cd41aedd9912183b8a`, applying the exact fix already proven in Ferengi/Saver/PricePopulator: `build_docker.sh` committed and tagged version bumps entirely locally, with no push step anywhere in the release path. Now runs `git push origin main` and `git push origin --tags` immediately after the local commit/tag step, warning and continuing on failure rather than aborting the build.

**All 7 historical tags** (`v1.0.1`-`v1.0.7` — this repo's entire tag history) were missing from `origin` before this fix, confirmed via `git ls-remote --tags`. Running the real `./build_docker.sh` caught up every one as a side effect of the new unconditional `--tags` push, alongside the new `v1.0.8` tag. Full suite independently re-run: 24 passed, 0 regressions.

**Deployed 2026-09-15** (Nomad job version 37, healthy) once server1's DNS issue was root-caused and fixed (Ferengi's `status.md`, Akasha `6aa896da41aedd9912183b8b`). No functional difference from v1.0.7: this change touches only `build_docker.sh`, zero application code.

**GitHub PAT/AWS credential build-args fixed (2026-09-15, `chg_priceservice_005`, Talit hotfix, genuine dual LGTM round 1, auto-merged; commit `8c26fe7`).** Closes the PriceService slice of `6aa8add341aedd9912183b93`. `Dockerfile`'s builder stage switched from a plain `ARG GIT_PAT` to a BuildKit `--secret id=git_pat,env=PAT` mount (already-multi-stage build meant no temp-file trick was needed, unlike PricePopulator's single-stage case). `ARG AWS_LIGHTSAIL_ACCESS_KEY_ID`/`ARG AWS_LIGHTSAIL_SECRET_ACCESS_KEY`/`ENV AWS_ACCESS_KEY_ID`/`ENV AWS_SECRET_ACCESS_KEY` deleted outright — confirmed dead (zero `boto3`/AWS usage anywhere in this codebase). `build_docker.sh` now `export`s `PAT` and builds with `sudo --preserve-env=PAT docker build --secret id=git_pat,env=PAT`.

Built image independently confirmed secret-free via safe length/grep-count checks only (`Config.Env`, `docker history`) — zero `SecretsUsedInArgOrEnv` warnings from `docker build` itself, down from 4. Full suite: 24 passed, 0 regressions. Deployed v1.0.9, Nomad job version 38, healthy.

The 2026-08-31 hotfix (Talit `chg_pricepopulator_006`, commit `ea0af35`) added a
5-symbol `KNOWN_UNRESOLVABLE_ASSETS` frozenset to `price_service.py`. A
single-price cache miss for `btrfly`/`cnc`/`dpx`/`jpeg`/`rdpx` — all confirmed
permanently delisted from CoinGecko — now logs a warning instead of
incrementing the failure counter; every other symbol's miss still increments
exactly as before. Release `v1.0.7` is deployed (job version 36, all 25
allocations healthy) and live-verified: the deployed container's
`price_service.py` was read directly and confirmed to contain the allowlist
before promotion, and a live before/after metrics scrape across three real
requests confirmed the counter behavior end to end, not just in unit tests.

The prior `69d97ed3df08d2f1594f0251` (INFO-log demotion) remains done and
unaffected by this change.

## Next tasks

- Watch the Uvicorn access log for any `404` on `/transform-asset` over the next weeks; a hit means a caller the audit missed and the endpoint should be restored (revert `b72c97e`).
- Monitor the source-volume reduction over normal traffic (carried over,
  unaffected by this change).
- Re-scope and re-size the remaining PricePopulator payload-log demotion slice
  (carried over, unaffected by this change).

## Work ledger

Akasha task `6aea987a369f9e8777464dff` is done through Full Talaria change `chg_priceservice_009` (2026-11-05); slice 4 of the follow-up to `6ae8970302b3a6140d174ed5` (transform_asset drift). The PricePopulator mapping is the only remaining copy.

Akasha task `69d97ed3df08d2f1594f0251` is done through Talit change
`chg_priceservice_002`. The overlapping cache-hit task was reconciled so it cannot
reopen PriceService work; its remaining candidate scope is PricePopulator only.
The related handler-accumulation task is already done. There are no blocking edges.

Akasha task `6a95acef868bdef65eec6244` is done through Talit hotfix
`chg_pricepopulator_006` (2026-08-31), run against PricePopulator as the
instantiation repo with this repo touched as an authorized cross-repo dependency
(the failure counter this task fixes is defined here, not in PricePopulator).
Split from a Red-sized parent (`6a8afa8bf34fb84c8cd9a39d`) the same day; the
sibling task (`6a95acd3868bdef65eec6243`, mapping fixes for lyra/xgrail/
stake_dao/ndx) does not touch this repo.

## Live state

On 2026-08-14, Nomad deployment `0396ccd8` completed job version 34 with 25/25
healthy allocations. Fresh allocation `8ac6b243` contains all six intended
`logger.debug` calls and no retained INFO form for the cache-hit or single-request
messages; this proves deployed-artifact content rather than health alone. Release
`v1.0.6` was pushed with ECR digest
`sha256:4e054780f73d83a5e8b2022e9b4c34a2295536b658f423cd9a406545fb5ecf4e`.
A live `/price/weth` request returned WETH price data, and Elasticsearch found zero
former hot-path message documents for that fresh allocation (verification window:
allocation start through 2026-08-14 20:38 UTC).

**Update 2026-08-31:** job version 36 deployed via canary (all 25 allocations
converged, old version-35 allocations stopped). ECR digest
`sha256:b5b7e11cbada350e5407c5fb6081e98e06182960def469079b16a0b2f887d877`. The
canary allocation's `/app/price_service.py` was read directly via
`nomad alloc exec` and confirmed to contain `KNOWN_UNRESOLVABLE_ASSETS` before
promotion. Post-promotion, a live metrics scrape before and after three real
`/price/<asset>` requests (`btrfly`, `jpeg`, and a fabricated unmapped symbol)
showed `price_service_complete_batch_failures_total{type="single"}` incremented
by exactly 1 — the two known-unresolvable requests did not increment it, the
genuinely unexpected one did. This was also added `force_pull = true` to the
live Nomad job spec (previously unset; PricePopulator's own job already had it)
to make future `:latest` redeploys of this job reliable.

## Findings & risks

The handler multiplier is closed. This release removes the PriceService
per-request INFO floor but does not address payload-rich PricePopulator logs,
debug `print()` calls, or log-volume alerting. Separately, the 2026-08-31
change confirmed a batch-path failure counter (`PRICE_SERVICE_FAILURE.labels
('batch').inc()`, incremented only on genuine Redis pipeline errors, not on
missed_assets) was never subject to the same inflation this fix addresses —
verified by reading `get_cached_prices_batch()` directly, not assumed.

## How to update this document

Akasha is authoritative for work state; Nomad and ECR are authoritative for live
deployment state; Git and `pytest -q` are authoritative for source and test
state. Refresh this document after a release, deployment, task-status change, or
material operational finding; update the header date and change phrase with every edit.
