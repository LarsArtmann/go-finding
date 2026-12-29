# Status — 2026-12-29 19:11 CET — merge of `feat/sarif-coverage-envelope` + master CI triage

**Scope line.** This report VERIFIES, with artifacts from this session: the merge of
`feat/sarif-coverage-envelope` into master (push, CI outcome), the feature diff review
(`git diff origin/master...HEAD`), the full local gate battery actually executed
(`go test -race -count=1 ./...` root; `GOWORK=off go test` in toolsdk/pipeline/analysis/cmd;
`golangci-lint run ./...` in all five modules — 0 issues each; `nix build --no-link`;
`scripts/{replace-audit,version-drift,test-naming,json-deterministic-check,changelog-drift,
go-work-sync,docs-freshness,docs-api-check}.sh`; pristine-worktree lychee runs on both
pushed SHAs), and CI runs 52509804407 (merge SHA 2fa5c12) and 52518437899 (master 7439be5)
read to terminal job state. It does NOT verify: the release-train completion (tags not cut,
needs owner go-ahead — irreversible), dependabot PR #60 content (identified, not reviewed),
the root cause of one transient CLI test failure (evidence lost to an output filter, see §d),
the 12-27 red runs' every individual failed step (only the classes were mapped), and
anything in the broader repo beyond what this session touched or read
(TODO_LIST rows quoted, not re-validated). **Pinned at `a7e8b9a`.**

---

## a) FULLY DONE

| #  | Item                                                                                                                                                                                                                                                                            | Evidence                                                                                                    |
| -- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| 1  | `feat/sarif-coverage-envelope` merged to master, fast-forward, pushed (branch + master)                                                                                                                                                                                         | `075b192..2fa5c12`, remote confirms `2fa5c12  master -> master`                                             |
| 2  | Feature reviewed line-by-line before merge: `WithCoverageEnvelope()` merges `go-finding/coverage` into run propertyBag; copies caller's map first (no mutation — test-pinned); `skippedModules` omitted when nil (test-pinned)                                                  | `sarif_export.go` `withCoverageProperties`, tests in `sarif_export_test.go` + `sarif_runproperties_test.go` |
| 3  | Root test suite green with race                                                                                                                                                                                                                                                 | `go test -race -count=1 ./...` → ok core/examples/gotoken/lockutil (1m28s)                                  |
| 4  | All four sub-modules green under GOWORK=off (toolsdk, pipeline, analysis, cmd/go-finding — CLI also re-run with `-race`, full module, exit 0)                                                                                                                                   | session logs; the one red in between is §d                                                                  |
| 5  | Lint 0 issues in all five modules                                                                                                                                                                                                                                               | root + toolsdk + pipeline + analysis + cmd runs                                                             |
| 6  | `nix build --no-link` green — branch's refreshed vendorHash valid                                                                                                                                                                                                               | 2 derivations built, 32s                                                                                    |
| 7  | golangci-lint version drift found and fixed: ci.yml `version:` v2.15.0 → **v2.16.0** (+ comment: go1.27.5), action already bumped v9→v10 on the branch                                                                                                                          | devshell binary reports 2.16.0; ci.yml diff in `2fa5c12`                                                    |
| 8  | New-in-2.16.0 `nilnil` verdict on `RunPropertiesFromSARIF` resolved as reasoned nolint — public contract kept (documented absent-signal, pinned by `TestRunPropertiesFromSARIFEmptyLog`)                                                                                        | `sarif_import.go:42` edit in `2fa5c12`; lint 0 issues after                                                 |
| 9  | README version stamps fixed (core tag + `finding.Version` example 1.15.1 → 1.16.0) — `docs-api-check` green again (red on master since the v1.16.0 release)                                                                                                                     | `7439be5`; `docs-api-check.sh` exit 0, "stamps current"                                                     |
| 10 | Master's 12-27 red run decomposed into root causes: `lint (.)` (drift), `nix` (stale vendorHash at that time), `docs-api-check` (README stamp), `structural-checks` (version-drift, pre-existing mid-train) — all but the last proven fixed by this session's local parity + CI | run 52107854623 job list vs run 52518437899 job list                                                        |
| 11 | `markdown-link-check` double-failure diagnosed as runner-side network flake: pristine worktrees of BOTH pushed SHAs → **393 links, 0 errors, 199 excluded**; local first attempt polluted by stray `result-doc` symlink (identified, then trashed)                              | worktree lychee outputs; rerun of the job → **success**                                                     |
| 12 | Missing CI event for `7439be5` detected (the documented master-push drop class) and CI dispatched manually; final run completed with **only structural-checks red**                                                                                                             | `gh workflow run ci.yml --ref master` → run 52518437899, terminal: `failed:[structural-checks], pending:[]` |
| 13 | Stray nix symlinks `result` + `result-doc` trashed (vulnix-poisoning policy)                                                                                                                                                                                                    | both predate today; gone                                                                                    |
| 14 | Memory updated: AGENTS.md lint-pin bullet now carries the 2026-12-29 recurrence + pre-merge check; `nix run .#lint` bullet updated to (2.16.0, action v10); TODO_LIST gained the train-completion row                                                                           | `a7e8b9a` + daemon commit `0b2bc84`                                                                         |
| 15 | Dependabot PR #60 correctly identified as unrelated (gomod group, run 52511418965) and not touched                                                                                                                                                                              | `gh run view` headBranch                                                                                    |

## b) PARTIALLY DONE

| # | Item                                                                                                                                                                                                                        | Gap                                                                                                                                                                             |
| - | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1 | **v1.16.0 release train completion** — core v1.16.0 + `toolsdk/v1.16.0` exist; `pipeline/v1.16.0` and `analysis/v1.16.0` do NOT; cmd/go-finding therefore still requires pipeline v1.15.1 and `structural-checks` stays red | Tagging is irreversible (`protect-release-tags`) — stopped for owner decision; recipe recorded in TODO_LIST (tag one-per-push, watch Release, resync cmd last, preflight first) |
| 2 | Dependabot PR #60 (gomod group ×8) — identified, left alone                                                                                                                                                                 | Merge ride depends on train state (go.work `go` line + vendorHash loop per the dependabot gotcha); not reviewed                                                                 |
| 3 | CI-event verification — applied AFTER the pushes, not before the merge                                                                                                                                                      | The feature branch itself never produced a CI run; caught only when master's run was checked post-merge                                                                         |
| 4 | CHANGELOG `[Unreleased]` — correct as-is (feature entry present)                                                                                                                                                            | Will need folding into the next release section when the train completes                                                                                                        |

## c) NOT STARTED

| # | Item                                                                                                                                                                                                                                                                                         |
| - | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1 | `pipeline/v1.16.0` + `analysis/v1.16.0` tag pushes and the cmd resync (§b1)                                                                                                                                                                                                                  |
| 2 | `release-preflight.sh --tag` for the next train phase                                                                                                                                                                                                                                        |
| 3 | Investigation of the transient cmd/go-finding `internal/detectors` GOWORK=off failure (one red, two greens since)                                                                                                                                                                            |
| 4 | Feature-branch deletion (`feat/sarif-coverage-envelope` kept in place)                                                                                                                                                                                                                       |
| 5 | TODO_LIST backlog rows read this session, untouched: erraudit CI-wirable, corpus drain batch 1, daemon-fmt strike-mangle investigation, strict docs-gates annotate in CI, goreleaser devShell pin, compat budget line, shellcheck-gate CI job, compat debug proof, key-files token alignment |
| 6 | Standing watches (Dependabot Updates run, library-policy #74) — last checked 2026-11-08 per TODO_LIST, not refreshed                                                                                                                                                                         |
| 7 | docs/status/README.md has NO live-reports table (this report adds one) — the index convention from the status-report skill was never materialized in this repo                                                                                                                               |

## d) TOTALLY FUCKED UP

Nothing irreversible or destructive happened. Two honest failures, both contained:

1. **Evidence destroyed by my own output filter.** The first per-module test loop piped
   through `tail -4`; when cmd/go-finding's `internal/detectors` failed (31s), the
   diagnostic was cut and is unrecoverable. This is the documented dead-gate rule
   ("never pipe a check's output through a filter that can cut the verdict line") broken
   in spirit at the exact moment it mattered. Two reruns (plain + `-race`, full module)
   are green; the failure class matches AGENTS.md's transient `[build failed]` note, but
   that root cause is UNPROVEN for this occurrence — the report treats it as unverified,
   not resolved.
2. **First local lychee run polluted by `result-doc`** — I accepted a failing result whose
   inputs included nix-store symlinks before checking what CI actually checks out. One
   wasted loop; the pristine-worktree method settled it. (Found and trashed the stray
   symlinks per policy, so the pollution is also gone.)

## e) WHAT WE SHOULD IMPROVE (self-critique: forgotten / better / still improvable)

1. **Forgot the pre-merge CI-exists check.** AGENTS.md's dropped-event discipline was
   applied after pushing, not before merging; a green-before-merge habit would have caught
   "this branch never ran CI" earlier and made the merge decision evidence-complete.
2. **Forgot to run the full structural-gate battery BEFORE pushing.** `version-drift.sh`
   was only executed after CI job names pointed at it; it fails locally at `a7e8b9a` (and
   did so on master all along). A scripted pre-merge battery (tests + per-module lint +
   nix build + ALL structural scripts + CI-run-exists for the head SHA) would have made
   the mid-train red a known input to the merge decision rather than a discovery.
3. **Two consecutive CI link-check failures before trusting the clean reproduction** —
   go to the pristine reproduction first when a checker passes locally and fails in CI;
   the difference is checkout content, not network, until proven otherwise.
4. **Daemon race at commit time** — my "2 files" commit landed 1 (daemon absorbed
   TODO_LIST into `0b2bc84` seconds after staging). Pathspec commits
   (`git commit -- <files>`) or one-file-per-commit avoids the window; content is fine
   either way.
5. **Red-CI normalization risk:** master's structural-checks being red for 2+ days makes
   red feel normal, which masks genuinely new failures (I needed job-level diffing to
   separate the classes). §f14 proposes an owner-gated expected-mid-train verdict.
6. **The skill index ritual never existed in this repo** — no live-reports table, no
   docs-index-check.sh. Either materialize the convention (one table, exactly one
   "Latest snapshot") or record that this repo delegates index duty elsewhere.

## f) Up to 50 things to get done next

Grounded in this session's observations; beyond ~#25 these are BRAINSTORM (ROADMAP fuel,
docs-health HARVEST must route with extra rigor, not auto-commit them to TODO_LIST).

**Release train (owner-gated where noted):**

1. Owner go-ahead + run `scripts/release-preflight.sh --tag` for the train phase.
2. Tag `pipeline/v1.16.0` — ONE per push, watch the Release run to terminal (GoReleaser, cosign, SBOM).
3. Tag `analysis/v1.16.0` — one per push, same watch.
4. Resync `cmd/go-finding` to `pipeline v1.16.0` (`GOWORK=off go get` + tidy; go.sum completeness gate).
5. Verify `structural-checks` green on master after resync — the last red job.
6. Merge dependabot PR #60 AFTER the train (expect go.work + vendorHash fix-up loop).
7. Confirm the Release workflow concurrency queue behaved (one GoReleaser run per tag).
8. Fold CHANGELOG `[Unreleased]` into the next release section at tag time.
9. Post-train: re-run the consumer-count sweep (23 consumers audited 2026-11-08 — stale).
10. Decide whether cmd/go-finding needs its own tag this train (CLI go.mod changed requires only).

**Session-hygiene:**
11. Delete merged branch `feat/sarif-coverage-envelope` (needs owner OK).
12. Investigate the one-off cmd/go-finding `internal/detectors` GOWORK=off red (stress or 10× rerun to prove/disprove).
13. Script the pre-merge gate battery (`scripts/pre-merge-gates.sh`): structural scripts + per-module lint + tests + nix build + CI-run-exists.
14. Owner decision: expected-mid-train verdict for structural-checks (soften red vs stay strict).
15. Make `markdown-link-check` upload `lychee/out.md` as an artifact on failure (report currently unretrievable — cost this session a scraping loop).
16. Check `docs-api-check.sh`'s version-literal sweep scope — does it cover files beyond README?
17. Add README-stamp bump to the release procedure/preflight so the v1.16.0 miss class is gated.
18. Script version stamps: one step bumps version.go + README stamps together.
19. Refresh standing watches (Dependabot Updates run, library-policy #74) — last checked 2026-11-08.
20. Materialize the docs/status live-reports table convention (one "Latest snapshot" row) or document its absence.

**From TODO_LIST (read this session):**
21. Make erraudit CI-wirable (public repo or vendored binary).
22. Corpus drain batch 1: annotate 10 April-era archived reports, lower the audit_max ratchet.
23. Investigate the daemon fmt mechanism behind the 2026-11-08 strike-marker mangle.
24. Strict docs-gates annotate in CI (catches the strike class).
25. Pin goreleaser in the flake devShell to match CI resolution.
26. compat `--head` CI step wall-time budget line.
27. shellcheck-gate as its own ci.yml job.
28. Prove compat debug dump with an intentionally broken leg.
29. docs/key-files.md freshness-gate token alignment.

**Feature follow-through (WithCoverageEnvelope):**
30. Wire `WithCoverageEnvelope()` into the CLI (flag or config) so the core option is reachable without Go code.
31. Round-trip test: export with envelope → `RunPropertiesFromSARIF` preserves `go-finding/coverage` beside producer-set run properties.
32. README/FEATURES.md: document the option as consumer surface.
33. doc.go godoc mention (AGENTS.md rule: doc.go must match current names after any surface change).
34. `examples/` program: coverage-envelope SARIF export (mirrors existing example pattern + compile test).
35. Confirm determinism: the envelope map under `marshalOpts` (`json/v2` deterministic) — add a two-call byte-equality test if not already pinned.
36. Update `docs/guides/detector-coverage.md` to name the SARIF envelope as the interchange path for coverage evidence.
37. Parity question: should markdown/CSV/TSV renderers (CLI module) carry coverage evidence too?
38. Bench the envelope export path (no alloc regression; `bench-check.sh` thresholds).
39. Fuzz or property test: envelope merge when run properties already contain `go-finding/coverage` (deliberate overwrite semantics currently undocumented).

**Repo-wide (brainstorm, ROADMAP fuel):**
40. Annotate + archive the six 2026-10 train reports flagged in docs/status/README.md.
41. Lychee: follow the 7 redirecting URLs to resolved targets (quiet the redirect hint class).
42. CI noise audit: job-level diff on any red before reacting (this session's method, scripted).
43. Dependabot action bumps: confirm cosign-installer v4.1.4 + sbom-action v0.24.4 behaved in run 52518437899 (release.yml untested until the next tag — verify at train time).
44. codecov v7.2.0: coverage job green on 52518437899 — keep watching for upload-drift regressions next runs.
45. Add CI-run-exists assertion to the auto-push flow (the dropped-event class bit twice this session: branch push, 7439be5).
46. Consider `gh workflow run ci.yml` auto-dispatch in a watchdog instead of manual detection.
47. `nix flake check --all-systems` revisit only when darwin builders exist (standing decision — leave).
48. Buildcache df guard check next session (policy: act on guard, not schedule).
49. `.lycheeignore`/config centralization: CI args vs local invocation drifted once this session (same args, two sources).
50. NEXT SESSION: run docs-health HARVEST on this §f into TODO_LIST/ROADMAP per the status-report skill note.

## g) Questions I cannot answer myself

1. **Release authority:** Do you want the v1.16.0 train completed NOW — tag
   `pipeline/v1.16.0` then `analysis/v1.16.0` (one per push, Release runs watched), then
   resync cmd — accepting that release tags are irreversible under `protect-release-tags`?
   Or is the train paused deliberately (e.g. more changes waiting for 1.17.0)?
2. **Red-CI policy:** Should structural-checks learn an "EXPECTED-MID-TRAIN" soft verdict
   (warn-not-fail when the only cause is missing sibling tags), or do you want the strict
   red-until-complete discipline preserved (the 2026-11-08 tag-gating decision suggests
   strict; but red-normalization is now masking fresh failures)?
3. **The unproven transient:** cmd/go-finding `internal/detectors` failed GOWORK=off once
   (evidence lost to a filter) and passed twice since. Spend a session proving/disproving
   flakiness (stress run, retained logs), or accept the documented transient class and
   move on?

---

_Assisted-by: Crush <crush@charm.land>_
