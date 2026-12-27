# q-painleve-lean downstream branch

`downstream` is upstream `TauCetiProject/TauCetiReview` `main` plus the changes below, used by
`q-painleve-lean/QPainleve` (`[tools.review]` in its `tauceti.toml`, and the merge-sweep caller).
`main` of this fork mirrors upstream and carries nothing of its own.

Each change is one commit with a test. Remove a change once upstream carries the same fix.

| Change | Why | Files | Remove when |
| --- | --- | --- | --- |
| Request medium effort for Codex and Claude reviews | Trial a lower effort for QPainleve reviews. Explicit CLI values still override the defaults. Antigravity keeps its model tier. | `runner/pricing.py`, `tests/test_effort.py`, `REVIEWING.md` | the trial ends or Worker supplies the effort per reviewer |
| Search the pinned Tau Ceti dependency in QPainleve reuse reviews | The project template substitutes QPainleve for TauCeti. The CLI stages the dependency separately in `./dependencies/` for the same duplication checks. | `runner/cli.py`, `rubrics/reuse.md`, `tests/test_source_preparation.py` | upstream stages and searches pinned project dependencies |
| Measure "behind main" against the branch's current tip | The sweep compared a PR's head with its `baseRefOid`, the base tip GitHub recorded at the PR's last push. After main moved, that read 0, so a PR evicted twice was flagged "already includes current main" for a human instead of being updated onto main; no worker picks those up (QPainleve #14, #49, #79, #105 on 2026-11-22/23). `behind_base` compares with the base branch itself; the review-bound merge base still comes from `baseRefOid` | `runner/sweep.py`, `tests/test_sweep.py` | upstream's sweep measures how far a PR is behind the current base tip |
| Recognize the sweep's own App in its comments and queue removals | The sweep hardcodes Tau Ceti's App: `rebase_request_heads` trusts only `tauceti-review-bot[bot]` and `tau-ceti-bors[bot]`, and `RESERVATION_ACTOR` defaults to `tauceti-review-bot`. A downstream sweep posting as its own App (QPainleve: `qpainleve-automation[bot]`) therefore never saw its earlier recovery request and re-posted it on every run, and counted its own queue removals as evictions. The merge-sweep and merge-only workflows now record the minted token's `app-slug` as `RESERVATION_ACTOR`, and `recovery_authors()` adds that login | `.github/workflows/merge-sweep.yml`, `.github/workflows/merge-only.yml`, `runner/admission_policy.py`, `tests/test_sweep.py` | upstream derives the sweep's own login from its App instead of hardcoding Tau Ceti's |

## Taking a new upstream

```sh
git fetch upstream main
git switch downstream
git merge upstream/main          # never rebase or force-push downstream
uv run --python 3.12 python tests/test_sweep.py
git push origin downstream
```

Then, in QPainleve, move `[tools.review]` to the new `downstream` commit and regenerate the
workflows with `tauceti-tools doctor --conf tauceti.toml --fix workflows --apply`; merge the
resulting PR as an administrator (it changes human-owned files).
