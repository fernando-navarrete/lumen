# Devlog — CI/CD: merge requests, linting, dependency scanning, Renovate

Brought Lumen's CI/CD up to the level of `metatrader-dashboard` (same GitLab at `thinkcentre.home`, same
runner), 2026-10-06 to 07: dependency scans on every MR and weekly, lint as a merge gate, a protected `main`
and an MR workflow, then Renovate. Delivered as: a direct push to `main` (Phase 1, branch cleanup and
protection), MR 1 `ci/merge-requests` (Phase 2), the follow-up `ci/prove-gates-2` (the gates actually
exercised), and MR 2 `ci/renovate` (Phase 3). This file keeps the decisions and pitfalls that aren't obvious
from the diff.

## Decisions

- **Merge method: "Merge commit with semi-linear history".** The MR must be rebased onto `main`, so the pipeline
  tested exactly what lands, and `main` still gets one merge commit per MR with its phase commits underneath.
  **Squash: "Allow"**, used for CI and docs MRs and any MR with red/revert commits. Feature MRs keep their phase
  commits.
- **No pipeline on pushes to `main`.** `main` only receives a tree an MR pipeline already tested, and the runner is
  shared. Pipelines run for MRs, `v*` tags and schedules.
- **No required approvals.** Single developer; the gate is the pipeline plus resolved threads.
- **Vulnerability gate:** any OSV vulnerability in `pubspec.lock` or the bridge's `Cargo.lock` fails `scan-gate`
  unless listed in `osv-scanner.toml` with a `reason` and an `ignoreUntil`. RUSTSEC informational advisories
  (`unmaintained`, `unsound`, `notice`) are printed, never gating. A newly published advisory turns open MRs
  red until it's fixed or ignored, on purpose.
- **The bridge's `Cargo.lock` is scanned too.** Most shipped code is Rust, built by the Native Assets hook;
  `bridge-lock` exports the lockfile at the exact `resolved-ref` Lumen pins.
- **v1.4.0 has no release branch.** Each MR bundles several phases and leaves `main` releasable. A `v1.3.x`
  hotfix: branch from the `v1.3.0` tag, push the `v1.3.x` tag (its tag pipeline is the CI), then
  `git cherry-pick -x` onto a fresh branch from `main` through a normal MR. Never rebase the tagged branch.
- **Renovate:** managers `pub` and `gitlabci` only. `fvm` is off because `.fvmrc`, the CI image tag, the bridge's
  Rust pin and `pubspec.yaml` must move together; `gogdl_flutter` and the local `gogdl-flutter-ci` image are in
  `ignoreDeps`. `pubspec.yaml` has no `environment: flutter:` bound, so `renovate.json` carries
  `constraints.flutter` (kept equal to `.fvmrc`) to tell Renovate which Flutter to install for the lockfile
  update. No `lockFileMaintenance`: it would move transitive packages without the 7-day wait.

## Phase 0 — Investigation

- **OSV baseline** (OSV-Scanner v2.6.0): `pubspec.lock` clean. The bridge's `Cargo.lock` had one vulnerability,
  RUSTSEC-2026-0285 (`rustls` 0.23.43, fixed in 0.23.45, published 2026-10-05), accepted in `osv-scanner.toml`
  until a bridge release bumps it, plus two informational advisories (`anyhow` unsound, `adler` unmaintained).
- Informational advisories show as `vulnerabilities[].affected[].database_specific.informational` (a string, or
  `null` for real vulnerabilities). The OSV image has no `jq`, nor does the CI image, but the CI image has
  `dart`, so the gate is `tool/osv_gate.dart` with unit tests, run by `scan-gate` on the `scan` report.
- OSV exit codes: 0 clean, 1 findings, anything else (e.g. 127) is an error and must fail the job.
- Lint candidates: seven rules, 58 infos in total, all adopted in Phase 2.
- `pub get --enforce-lockfile` passes on a clean checkout.

## Phase 1 — Bootstrap (direct push)

Fast-forwarded `main` to `release/v1.4.0`, rewrote the v1.4.0 branching section for MRs, deleted
`release/v1.3.0`, `release/v1.4.0` and `restart`, then set up the GitLab side: semi-linear merge, pipelines and
threads must pass, skipped pipelines not counted as success, auto-cancel redundant pipelines, `main` protected
(no one pushes), `v*` tags protected. A dummy push to `main` was rejected.

## Phase 2 — Pipeline, lint, scan (MR 1 and 2g)

- Triggers: schedules, MR events, `v*` tags; a branch push with an open MR never runs (no duplicate pipeline).
- `lint`: `dart format --output=none --set-exit-if-changed lib test tool`, then `flutter analyze --fatal-infos`.
  Rules added: `unawaited_futures`, `cancel_subscriptions`, `close_sinks`, `avoid_dynamic_calls`,
  `prefer_final_locals`, `directives_ordering`, `always_declare_return_types`. `.githooks/pre-commit` checks
  format on staged files only.
- `tool/check_lockfile.sh` runs before `pub get`: hosted packages only from pub.dev, git packages only from the
  `gogdl` group on `thinkcentre.home`. `pub get` uses `--enforce-lockfile`.
- `bridge-lock` → `scan` → `scan-gate`, also on the weekly `SCHEDULE=scan` schedule.
- `SECURITY.md`, the MR template, README "Checks" and CLAUDE.md updated.
- **Gate proof** (`ci/prove-gates-2`, squash-merged): a misformatted file turned `lint` red at `dart format`; an
  unused import turned it red at `flutter analyze`; dropping the RUSTSEC-2026-0285 ignore turned `scan-gate` red;
  each blocked Merge and was reverted before the last green pipeline. The weekly schedule was played by hand and ran
  only `bridge-lock`, `scan` and `scan-gate`, green.

## Phase 3 — Renovate (MR 2)

- `renovate.json`: weekly (before 6am Monday, America/Mexico_City), one grouped minor/patch/digest MR, majors off,
  `minimumReleaseAge: 7 days` with `internalChecksFilter: strict`, `osvVulnerabilityAlerts` and
  `vulnerabilityAlerts` with no age wait, `pinDigests` for `gitlabci`.
- `renovate` job: same pinned image as `metatrader-dashboard`, only on `SCHEDULE=renovate`, declares the
  `renovate` environment so the protected `RENOVATE_TOKEN` / `GITHUB_COM_TOKEN` reach no other job. Unlike
  metatrader it wrote the deploy key and `~/.ssh/config` first because `gogdl_flutter` was SSH-only (no longer:
  see `ci-cd-github-mirror.md`).
- Validated locally with `renovate-config-validator --strict`; the image has `git`, `ssh`, `ssh-keyscan`,
  `base64` and `install-tool`.
- **Still to verify after merge** (settings, no MR): create the token and variables, create the "Renovate"
  schedule, play it once, and watch the log for the lockfile-update step, the one thing Phase 0 couldn't prove.
  If it fails, disable the `pub` manager and record that here.

## Gotchas

- Deploy-key notes (gone since `ci-cd-github-mirror.md`, which moved `gogdl_flutter` to GitHub over HTTPS):
  `GOGDL_DEPLOY_KEY_B64` had to be masked but **unprotected**; a GitLab "File" variable mangled the multi-line PEM,
  hence base64; the Native Assets hook's scrubbed environment hid `SSH_AUTH_SOCK`, so the key went in
  `~/.ssh/config` with `git-fetch-with-cli = true`.
- The first attempt at proving the gates (`ci/prove-gates`) merged on its baseline pipeline before any gate was
  exercised; the proof was redone in `ci/prove-gates-2`.
- Renovate exits 0 when it aborts a repository (`Temporary error - aborting`), so the first scheduled run was green
  while doing nothing: the token had Guest access, which hides `default_branch`. The token must be Developer, and the
  `renovate` job now fails on that log text. A manual run outside "before 6am on monday" only refreshes the
  Dependency Dashboard, and releases younger than 7 days wait under "Pending Status Checks".
- `scan` itself fails only on scanner errors; vulnerability findings fail `scan-gate`.
- Bump the CI image tag in `.gitlab-ci.yml` and `constraints.flutter` in `renovate.json` whenever `.fvmrc` changes.

## Left for later

Tracked in `GAPS.md` §7: the accepted RUSTSEC-2026-0285 until the bridge bumps `rustls`; running `scan` in
`gogdl_flutter` and `gogdl-lib`; a release job with a Linux artifact on tags; MR coverage; digest-pinning the CI
image (needs a registry); `lockFileMaintenance`.

## ci-images migration (2026-11-12)

The CI image moved from the hand-built `gogdl-flutter-ci:flutter-3.47.2-rust-1.98.1-frb-2.13.0-r5` (built on the
runner host by the bridge's `ci/build-image.sh`, in no registry) to the shared
`registry.ferlabs.io/infra/ci-images/flutter-rust:3.47.2-rust1.98.1-frb2.13.0`, pinned by digest. It is the same
digest gogdl_flutter pins, since Lumen's Rust is the bridge's (`v1.5.0` → 1.98.1).

- Jobs pull it with `CI_JOB_TOKEN` (the `gogdl` group is on ci-images' job-token allowlist): no registry secret.
- The image trusts the ferlabs root CA, so `publish` and `github-release-dry-run` no longer run `.private-ca`. Only
  `release` keeps it (the third-party `release-cli` image).
- Renovate now opens digest MRs for the image after ci-images' weekly rebuild; the tag (Flutter, Rust, frb) stays
  a hand bump with the bridge. The `renovate` job needs `CI_IMAGES_REGISTRY_TOKEN` (read_registry on
  infra/ci-images, protected, masked, environment `renovate`) to read the digests.
- The image is Debian bookworm (glibc 2.36), like the old one, so the AppImage's glibc floor doesn't move.
- Closes the "CI image isn't digest-pinned" gap.

## Renovate opens MRs on its own (2026-12-26)

- The pipeline schedule ran Thursday 07:30, outside `renovate.json`'s "before 6am on monday", so every run was
  green but only refreshed the Dependency Dashboard; an MR needed a ticked dashboard box. It now runs Monday
  05:00 (America/Mexico_City), after `gogdl-lib` (04:00) and `gogdl_flutter` (04:30), which had the same mismatch.
- All three repositories run as one `renovate-bot` user through the `gogdl` group's `RENOVATE_TOKEN`: no project
  access token (each creates its own bot user). `GITHUB_COM_TOKEN` is still per project, and is now scoped to the
  `renovate` environment here too (it had been left at `*`).
- The `renovate` job matches the siblings' (cache under `.ci/renovate`, `entrypoint`, `pull_policy`) and also
  requires `"result": "done"`. It keeps its host-scoped git CA, since `pub` fetches the bridge from github.com.
- `renovate-config` validates `renovate.json`, on MRs that change it only.
