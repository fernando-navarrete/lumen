# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Lumen is a Flutter desktop app (Linux only — see `linux/`, no other platform folders) that acts as a
GOG game library manager, downloader, and Proton launcher.

All GOG API access, downloading, verification/repair, save-cloud sync, and Proton-GE release fetching
are delegated to a Rust bridge consumed as the `gogdl_flutter` package (via `flutter_rust_bridge`),
pinned in `pubspec.yaml`. `lib/state/gog_backend.dart` declares a `GogBackend` interface abstracting
that bridge away from any particular implementation, and `lib/state/gog_state.dart`'s `GogState` — the
facade nearly everything else talks to — wraps a `GogBackend`. `lib/state/gogdl_backend.dart`'s
`GogdlBackend` is the implementation wired up in `gogBackendProvider` (`gog_state.dart`), which
`gogStateProvider` watches, adapting each `GogBackend` method to a `GogdlApi` call.

Bridge data types (`GameBuild`, `DownloadableProduct`, `ProtonRelease`, `ProtonReleasePage`,
`GameLinks`, `InstallSize`, `ProductRemoval`) are app-owned plain-Dart classes under `lib/models/`
(`DownloadableProduct.productType` is the app's own `ProductType` enum; `GameBuild` keeps only
`releaseDateTimestamp`, which the Builds tab formats with `formatReleaseDate`), not bridge-generated
ones — a new backend adapts its own types into these, not the other way around. The six job progress
unions (`ProtonDownloadProgress`, `VerifyDownloadProgress`, `DownloadGameProgress`,
`RepairGameProgress`, `DownloadSavesProgress`, `UploadSavesProgress`) are the exceptions: they stay
the bridge's own freezed unions, and their owning notifiers (`ProtonNotifier` in
`lib/state/proton_state.dart`; `DownloadsNotifier` in `lib/state/downloads_state.dart` for download,
verification and repair; `SavesNotifier` in `lib/state/saves_state.dart` for both save syncs) adapt
them directly. Each ends in a terminal `*_Cancelled` variant.

The six job streams each take an app-owned `JobCancel` (`lib/state/gog_backend.dart`: plain Dart,
`cancel()` plus `isCancelled`/`whenCancelled`). The bridge's `CancelToken` is native, so it appears
only in `GogdlBackend`, which makes one per job and forwards `JobCancel.cancel()` to it; the caller
owns the `JobCancel`. A cancelled job ends its stream with its `Cancelled` event and no error.

## Commands

This project uses **fvm** (Flutter Version Management) — always prefix Flutter/Dart commands with
`fvm`, not the bare `flutter`/`dart` binaries, so the SDK pinned in `.fvmrc` is used (CI reads the
same pin).

```bash
fvm flutter pub get                        # install dependencies
fvm dart format lib test tool              # format (CI fails on unformatted files)
fvm flutter analyze --fatal-infos          # static analysis / lints, as CI runs it
fvm flutter run -d linux                   # run the app (only Linux target exists)
fvm flutter build linux                    # build the Linux release binary
fvm flutter test                           # run the test suite (no native library loaded by tests)
tool/build_appimage.sh                     # build the release AppImage into build/appimage/
```

Tests live under `test/`, built against the `GogBackend` interface. `test/helpers/fake_gog_backend.dart`'s
`FakeGogBackend`, `test/helpers/fake_secure_storage.dart`'s `FakeSecureStorage` and
`test/helpers/container.dart`'s `createContainer()` (its `backendFactory:` builds a new fake each time
`gogBackendProvider` rebuilds, as after a sign-out) override `gogBackendProvider`,
`secureStorageProvider` and `sharedPreferencesProvider` with a fake (plus any extra `overrides`,
e.g. a `launchResolverProvider` with injected scan/`.info` seams), so a test never needs the Rust
bridge's native library loaded. Tests must never construct `GogdlBackend`/`GogdlApi()` directly or
call `RustLib.init()` —
either would require that native library, which isn't available in CI. Anything that touches
`lib/common/app_paths.dart` (Proton prefixes, the Proton install dir, the fake Steam compat client
dir) must never read or write under the real `lumenDataDir()`; `test/helpers/temp_data_home.dart`'s
`useTempDataHome()` points it at a temp dir for the test via `app_paths.dart`'s
`xdgDataHomeOverride` test seam. `test/flutter_test_config.dart` runs before every test file and
disables `google_fonts`' runtime HTTP fetch, so widget tests don't hit the network for the Onest
font (it silently falls back to the default font instead). Widget tests (`test/screens/`) use
`test/helpers/pump_app.dart`'s `pumpApp()`, which wraps a widget in a real `MaterialApp`/`Scaffold`
backed by a `createContainer()`-style `ProviderContainer` and sizes the test surface to a desktop
window; it doesn't call `pumpAndSettle()` itself because several screens show an indefinitely
spinning `CenteredLoader` while their first fetch is pending.

The bridge's native library is built by a Native Assets build hook that runs cargo, so
`pub get`/`analyze`/`test` need a Rust toolchain (rustup, the version pinned in the bridge's
`rust/rust-toolchain.toml`, currently 1.99.0) even though tests never load the library.
CI therefore runs in the shared `registry.ferlabs.io/infra/ci-images/flutter-rust:<flutter>-rust<v>-frb<v>`
image (the same one the bridge uses), pinned by digest in `.ci-image`. Its Rust must equal that bridge
pin and its Flutter `.fvmrc`: when either changes, the matching tag goes into `infra/ci-images` first,
then one MR moves `pubspec.yaml`, `.fvmrc`, `constraints.flutter` in `renovate.json` and the image.
Renovate only moves the image's digest (after ci-images' weekly rebuild).

CI (GitLab CI on `gitlab.ferlabs.io`, the instance runner, `.gitlab-ci.yml`) runs for merge requests and
`v*` tags — not for branch pushes or pushes to `main`. `lint` first runs `tool/check_bridge_pin.sh`
(`gogdl_flutter` is pinned by a `vX.Y.Z` tag that its GitHub mirror has at the locked `resolved-ref`),
then `dart format --output=none --set-exit-if-changed lib test tool` and `flutter analyze
--fatal-infos` (the rules live in `analysis_options.yaml`); `test` runs `flutter test`. Both first
run `tool/check_lockfile.sh` (every package in `pubspec.lock` comes from pub.dev, or is a git package
from `https://github.com/fernando-navarrete/` — the only git source allowed) and
`flutter pub get --enforce-lockfile`. CI fetches `gogdl_flutter` and its `gogdl-lib` from GitHub
over HTTPS with no key, so it proves a clone builds without LAN access. GitHub
(`fernando-navarrete/lumen`) is a read-only push mirror of `main` and `v*`; development stays on
GitLab. It also carries the releases users download, published only by `github-release` (below) and
immutable once published. `secrets` runs gitleaks (`.gitleaks.toml`, default rules, no allowlist) over the MR's
commits, or over every branch and tag on a `v*` tag pipeline. `bridge-lock` exports the pinned
`gogdl_flutter`'s `rust/Cargo.lock` pruned to the crates `cargo tree` resolves
(`tool/prune_cargo_lock.dart`, since the lockfile also lists optional crates nothing builds, like
`quinn-proto`), `scan` runs OSV-Scanner on it and `pubspec.lock` against `osv-scanner.toml` (accepted
findings, each with a `reason` and `ignoreUntil`), and `scan-gate` (`tool/osv_gate.dart`) fails on
any vulnerability left while only reporting RUSTSEC informational advisories. A weekly pipeline
schedule with `SCHEDULE=scan` runs just those three. A second schedule with `SCHEDULE=renovate` runs
only the `renovate` job, which opens one grouped minor/patch dependency MR per `renovate.json`
(managers `pub` and `gitlabci`; `gogdl_flutter`, the CI image tag and `.fvmrc` are bumped by hand
together, majors are off, 7-day release wait). It runs as the `renovate-bot` user shared with
`gogdl-lib` and `gogdl_flutter` (the `gogdl` group's `RENOVATE_TOKEN`), and its pipeline schedule
(Monday 05:00) must stay inside `renovate.json`'s `schedule` window, or it only refreshes the
Dependency Dashboard. `renovate-config` validates `renovate.json` on MRs that change it. `SECURITY.md` has the dependency rules. The header of
`.gitlab-ci.yml` describes every job.

Releases: `package` runs `tool/build_appimage.sh` in the CI image (needs its `libsecret-1-dev` and
`file`) and keeps `Lumen-<version>-x86_64.AppImage` plus its `.sha256`
and `.zsync` (the AppImage embeds update information pointing at the latest GitHub release's `.zsync`)
as artifacts; it runs on `v*` tags and is a manual job on MRs (never blocking). On a `vX.Y.Z` tag,
`publish` (after `lint`, `test`, `secrets`, `scan-gate` and `package`) fails unless the tag commit is
on `main` and `tool/release_notes.sh` passes — `pubspec.yaml`'s version equals the tag and
`CHANGELOG.md` has a non-empty `## X.Y.Z` section — then uploads the three files to the project's
generic package registry; `release` creates the GitLab release from that section with the three files
as links. Then `github-release` (`tool/github_release.dart`, with `GITHUB_RELEASE_TOKEN` scoped to the
`github-release` environment) waits for the push mirror to bring the tag to GitHub at the pipeline's
commit and publishes the same three files there: draft, upload, check the assets, publish, since the
repository's releases are immutable; a re-run finishes a leftover draft or only compares a published
release's files, and it is "Latest" only for the highest published `vX.Y.Z`, so an older-minor hotfix
never becomes the auto-update target. On MRs, the manual `github-release-dry-run` rehearses it without
a token against the latest GitLab tag's notes and registry files; the tool is unit-tested through
injected HTTP, `ls-remote` and sha256 seams in `test/tool/github_release_test.dart`. Every release
(and patch) therefore needs its CHANGELOG section before the tag; the rest of
the release checklist is in `ROADMAP.md`.

Docs: `ROADMAP.md` (what ships next), `GAPS.md` (open items only; delete one when it ships),
`CHANGELOG.md` (user-facing, per tag), `devlog/` (one file per minor release: decisions and
pitfalls, with its patches appended).

`main` is protected: nobody pushes to it, and every change goes through a merge request with a green
pipeline and resolved threads (semi-linear merge history, source branch deleted on merge). Branches are
short-lived. Enable the format pre-commit hook once per clone with
`git config core.hooksPath .githooks`.

## Architecture

### State management (Riverpod)

All app state lives in `lib/state/`, one file per domain (`games_state.dart`, `downloads_state.dart`,
`gog_state.dart`, `gog_backend.dart`, `gogdl_backend.dart`, `library_state.dart`, `launch_state.dart`, `proton_state.dart`,
`saves_state.dart`, `home_state.dart`, `account.dart`), plus four supporting files that aren't domains themselves:
`bridge_stream.dart` (`guardBridgeStream`, which every `GogdlBackend` stream is wrapped in so that an
error thrown after `onDone`, within a short grace period, still arrives as a stream error instead of
being silently dropped), `emit_throttle.dart` (`ThrottledTaskBuffer`, which `DownloadsNotifier`,
`ProtonNotifier` and `SavesNotifier` each use to throttle high-frequency progress-event state
replacements to ~10Hz with a trailing flush, so the final value in a burst is never dropped),
`shared_preferences_provider.dart` and `secure_storage_provider.dart`. Every domain follows the same
shape:

- An immutable, read-only **State** class (`GamesState`, `DownloadsState`, ...) exposing getters only.
- A `Notifier<State>` subclass that is the *only* thing allowed to mutate state, always by
  constructing a new state object (`state = XState({...state.map, key: value})`) rather than mutating
  in place — mutating a `const {}` map in place has caused real crashes. The task/game objects held
  inside these states (`ActivityTask`, `SaveTask`, `ProtonTask`, `RunningGame`) are immutable too:
  every field is `final`, and updates go through a `copyWith` using an `_unset` sentinel object (not
  `null`) for nullable fields, so "argument omitted" (keep the existing value) can be distinguished
  from "argument explicitly passed as `null`" (clear the field) — same pattern as
  `GameConfig.copyWith`.
- A top-level `xStateProvider` (`Provider` or `NotifierProvider`) with an explicit `name:` for
  debugging.

`GamesNotifier`'s keystroke-driven setters (`setLaunchArgs`, `setEnvVars`, `setLaunchWrapper`) update
state immediately but debounce the SharedPreferences write by 500ms, since each call otherwise
re-encodes and writes the *whole* `games` JSON; `flushPendingPersist` commits a pending write early
and is called from `GameSettingsTab`'s `dispose`/game-switch and from the notifier's own
`ref.onDispose` — the latter reads a plain mirror field rather than `state`, since Riverpod forbids
touching `state`/`ref` from inside an `onDispose` callback.

The persisted `games` JSON is versioned: `GamesNotifier` writes
`{"version": GamesNotifier.gamesSchemaVersion, "games": {...}}`, and `_load` runs the stored value
through `_migrations` — an ordered list of raw-map transforms, one per version step — up to
`gamesSchemaVersion` before decoding, so `_decodeGames` only ever has to read the current shape. A
bare pre-`v1.1.5` `games` map (no envelope) is treated as version 0. Version 2 added
`GameConfig.pendingInstallPath` (where an unfinished download writes, cleared by
`markInstalled`/cancel, so `installPath` keeps meaning "installed") and `ownsPendingInstallDir` (the
folder was empty or missing when the download started; only then may cancelling delete it, and never
one containing another game's install). Version 3 added `GameConfig.ownsInstallDir` (the installed
folder was created by Lumen's own download, carried over from `ownsPendingInstallDir` by
`markInstalled`; imports and older installs are false). Any future change to the per-game JSON shape
must bump `gamesSchemaVersion` and append a step to `_migrations`, rather than adding more
type-sniffing to the decoder.

`gogStateProvider` (`lib/state/gog_state.dart`) wraps a `GogBackend` (see "What this is" above); nearly
every other notifier reads it via `ref.read(gogStateProvider)`. Its methods follow a consistent
convention: try the backend call, log the failure via `logGogError` (`lib/common/gog_error.dart`,
which only prints in debug builds) and either `rethrow` or return `null`/empty — the same in debug
and release — callers are expected to handle `null` as "the operation failed."

`GogState.getOwnedGames` is filtered to real games by the bridge: DLC and other non-game products
the account owns don't come back in the list. That filtering is per-product, unordered and uncached
upstream, so `GogState` sorts the list before returning it.
Caching is not `GogState`'s job: `lib/state/library_state.dart` holds the GOG metadata as
`FutureProvider`s that are not `autoDispose`, so they live for the session and `ref.invalidate` is
the refresh/Retry — `ownedGamesProvider`, and the families `gameTitleProvider`,
`gameSummaryProvider`, `gameScreenshotsProvider`, `gameBuildsProvider`, `gameProductsProvider`
(keyed by `(gameId:, buildName:)`) and `protonReleasesProvider(page)`. A `GogState` `null` becomes a
thrown `MetadataUnavailableError` (an `AsyncError`); summary and screenshots keep `''`/`[]` on
failure. `gameTitleProvider` and `gameBuildsProvider` fetch through `metadataFetchLimiterProvider`, an 8-wide
`AsyncLimiter` (`lib/common/async_limiter.dart`), so a large library loads titles in parallel and
the grid fills in as each arrives. `gameUpdateProvider(gameId)` is the newest listed build when an
installed game's `selectedBuild` is an older listed one (null while loading, on failure, when the
installed build is delisted — the Builds tab's stale note — or for a game that isn't installed, which
never fetches builds); it drives the "Update available" badge and the Builds tab's Update action.
The library's Refresh is `libraryRefresherProvider`'s `LibraryRefresher.refresh()`: it calls
`GogState.clearCache()` (the bridge's `clearCache()`, which drops its memoized owned products, builds
and downloadable products; a failure is logged and the refresh goes on, and the Builds tab's Refresh
chip does the same before invalidating `gameBuildsProvider`), invalidates the titles that failed
(loaded ones are kept), every `gameBuildsProvider` and `ownedGamesProvider`, whose previous value
stays on screen meanwhile; it returns false if the owned list can't be fetched. Every provider passes
`retry: noRetry`, since Riverpod 3's automatic retry would hammer GOG and hang widget tests; Retry is
always an explicit invalidate. An empty owned list is real data
(upstream drops a game whose lookup failed, so it may be transient) — the empty state's Retry
invalidates. `readGameTitle(ref.read, id)` is the one-shot read for dialogs. Only the image links are
still cached inside `GogState`, because the hero banners and cards feed them straight to
`FutureBuilder`s: one `GameLinks` Future per game (`getGameLinks`, one request for both links), plus
the two derived `getBoxartLink`/`getBackgroundLink` Futures, each the same instance on every call.
`protonReleasesProvider(page)` yields a `ProtonReleasePage`: `hasMore == false` ends the list, and a
page whose releases were all filtered out but has `hasMore` still offers "Load more".

**Backend streams are single-subscription.** Each `GogState` job-starting method (verification,
download, repair, Proton download, save download, save upload) starts a new backend job and returns
a fresh stream on every call — none of them are cached — so only the owning notifier
(`DownloadsNotifier`, `ProtonNotifier`, `SavesNotifier`) may ever `.listen()` to the stream it
requests, and must not request another one for the same key while the previous stream is still in
use. UI code must never listen to the raw backend stream directly — it reads live progress from the
corresponding State object (`DownloadsState.tasks`, `ProtonState.tasks`, ...), which the owning
notifier updates on every event.

**`sharedPreferencesProvider`** (`lib/state/shared_preferences_provider.dart`) must be overridden in
`main()` with an already-resolved `SharedPreferences` instance *before* `runApp` — notifiers that
persist to prefs (`GamesNotifier`, `ProtonNotifier`) load their persisted state synchronously inside
`build()`. Don't reintroduce an async `SharedPreferences.getInstance().then(...)` load path; that
previously raced app startup and let the UI read/clobber empty state.

**Application ID.** The GTK `APPLICATION_ID` (`linux/CMakeLists.txt`) is `io.github.fernando_navarrete.Lumen`
(`lumenAppId`, `lib/common/legacy_prefs_migration.dart`; a test keeps the two equal). It names the
window class, the desktop file and icons under `linux/packaging/`, the SharedPreferences directory
and the keyring schema. Before `v1.5.0` it was `io.github.fernandonr189.lumen`, so `main()` runs
`migrateLegacyPreferences()` before loading prefs: it copies the old `shared_preferences.json` to the
new directory when the new one doesn't exist. The keyring token isn't carried over (users sign in
once). The window has a 960×600 minimum size and an icon (`tool/render_icons.sh` renders the PNGs
from the SVG).

**`secureStorageProvider`** (`lib/state/secure_storage_provider.dart`) is the single
`FlutterSecureStorage` instance `GogState` uses for the stored auth token, so a fake can stand in for
tests. `GogState` routes every read/write/delete through `_withKeyringErrors`, which maps
`flutter_secure_storage_linux`'s `Libsecret error`/`KeyringLocked` `PlatformException`s to
`KeyringUnavailableError` (`lib/common/keyring_error.dart`) with actionable text — no Secret Service
provider running, or a locked keyring — instead of letting the raw platform message reach the login
screen's `gogErrorText` snackbars.

**Sign out** is `Account.signOut` (`lib/state/account.dart`, Settings' "GOG account" card, which then
replaces the route with `App`). It refuses, naming what runs, while a download, verification, repair,
Proton download, save sync or game is running (paused tasks don't count); then `GogState.clearAuth()` (a
keyring failure stops there, still signed in); then invalidates `gogBackendProvider` (a fresh, unauthenticated
backend, so every library provider resets) and, because they `ref.read` `GogState` once in `build()`,
`downloadsStateProvider`, `savesStateProvider` and `protonStateProvider`, plus the nav, library selection and
search providers. Installed games, configs, prefixes and Proton versions are kept. Riverpod reuses a
`Notifier` instance across rebuilds, so fields assigned in `build()` must be `late`, not `late final`.

### Downloads, verification and repair

`DownloadsNotifier` (`lib/state/downloads_state.dart`) owns all three job kinds.

- **Cancel (verification and repair):** `cancel(gameId)` fires the job's `JobCancel`; the
  `Cancelled` event commits `TaskStatus.cancelled` — not a failure — and `onDone` leaves it alone, so
  a cancelled verification never marks the game installed.
- **Pause / cancel (downloads):** `pause(gameId)` (`Cancelled` commits `TaskStatus.paused` and
  `GameStatus.paused`, files kept) and `cancelDownload(gameId, {deleteFiles})` (discards the job,
  then optionally deletes the folder).
- **Resume:** `resumeDownload` always runs `repairDownload` — never `downloadGame`, since a killed or
  paused download's files are preallocated to full size and would pass its size check — as a
  `TaskKind.download` task with `resumed: true`; a failed resume goes back to `paused`. A
  `downloading` entry that has a `pendingInstallPath` loads as `paused` after an app restart (no
  auto-resume; the Downloads page lists it as "Paused — interrupted"), and `resumeDownload` fails
  without starting a job, clearing nothing, if that folder no longer exists.
- **Failure and Retry:** a download that fails with files in its folder also ends `paused` (an empty
  or missing folder resets the game to `notInstalled`), so the Downloads page's Retry is
  `retryDownload`: `resumeDownload` for a paused game, else a fresh `startDownload`; failed/cancelled
  repairs retry through `startRepair`. `clearFinished()` and the per-card dismiss go through
  `isDismissible`, which spares running and paused tasks and a failed download of a paused game.
  Failures record `jobErrorText` (`lib/common/gog_error.dart`), which maps `GogError.kind()` to
  Lumen's own wording and falls back to `gogErrorText`.
- **Builds and DLC:** a repair records its build (`setSelectedBuild`) only when it succeeds, so a
  failed Switch/Update keeps the old build and the badge; likewise the product set. On an installed
  game the DLC tab keeps a pending selection and its Apply calls `applyProductChanges`: removals
  first via `GogState.removeProducts` (keeping every wanted product; a failure rethrows with the
  config untouched, and success drops those ids from the config at once), then a repair with the
  full set for additions, whose ids are recorded only when it succeeds. It refuses while the game or
  a job for it runs (`ProductChangeError`); the `GAME` products can never be dropped. For a game that
  isn't installed the toggles still write the config.
- **Install folder:** always user-chosen via `DirPicker` (never under `lumenDataDir()`), through
  `pickDirectoryProvider` (`lib/common/directory_picker.dart`) so tests can override it. After
  picking, Install checks the folder's free space against `GogState.getInstallSize` in
  `lib/components/install_space_dialog.dart`: it blocks only when `diskBytes > free`, warns under 5%
  headroom, and never blocks on a failed lookup. Import, Resume, Retry and Update skip the check.

### Proton / launching games

Games run under an app-managed Proton-GE (not system Steam). Filesystem layout is centralized in
`lib/common/app_paths.dart` (XDG-based, under `lumenDataDir()` = `$XDG_DATA_HOME/lumen` or
`$HOME/.local/share/lumen`):
- Proton releases extracted to `<lumenDataDir>/proton/<tag>`.
- Per-game Proton prefixes at `<lumenDataDir>/prefixes/<gameId>` (the actual Wine prefix is the `pfx`
  subdirectory — Proton creates it on first run).
- A shared fake Steam client dir at `<lumenDataDir>/steam`, passed as
  `STEAM_COMPAT_CLIENT_INSTALL_PATH` (mirrors how Lutris/Heroic/non-Steam Proton launchers work).
- Per-game launch logs at `<lumenDataDir>/logs/<gameId>.log`, rotated to `<gameId>.previous.log`
  (one generation, overwritten) at the start of every launch.

`ProtonNotifier.removeVersion(tag, {deleteFiles})` (Settings' "Installed versions" list) deletes the
release directory first via `lib/common/safe_delete.dart`'s `deleteDirectoryGuarded` and only drops the
registry entry if that succeeds. That helper refuses `/`, `$HOME`, `lumenDataDir()`, their ancestors,
symlinks and non-directories, and is the only sanctioned recursive delete in the app: any other
deletion (cancelled downloads, uninstall) goes through it too.
`Uninstaller.uninstallGame` (`lib/state/uninstall.dart`) is the uninstall flow: it refuses while the game
runs, stops any job, optionally deletes the install folder (refused if it contains another game's install)
and the Lumen-owned prefix and logs, then removes the game's whole `GameConfig` entry; a failed delete
leaves the game installed.

`ProtonNotifier._load` (`lib/state/proton_state.dart`) validates the persisted `protonInstalled`
registry against disk on every load, via `executable_lookup.dart`'s `isExecutableFile` on each
entry's `proton` script: a release deleted (or on an unmounted drive, for a custom `targetDir`)
outside the app is hidden from `ProtonState.installed`/`defaultVersion` for that session — not
pruned from SharedPreferences — so it reappears on its own once the directory comes back.

What a game launches with is decided by `LaunchResolver` (`lib/common/launch_resolver.dart`), shared
by Play and the Settings tab, as a `LaunchTarget` (`lib/models/`: exe and optional `workingDir`, both
relative to the install root, plus `arguments` and a `source`). The order is: the user's override
(`GameConfig.executable`), then the primary play task from exactly `<installPath>/goggame-<gameId>.info`
(`lib/common/goggame_info.dart` — a `category: game` primary, else the first `game` task, else the
primary launcher; never globbed, since DLC and other products' `.info` files share the dir), then
`findExecutablesAsync`'s scan in an isolate (one candidate is used directly, several go to a picker).
`GameConfig.executable` is a *user override only*: set only from a picker, null means "auto", and auto
results are re-resolved on every launch and never persisted. An override that matches a play task
inherits that task's `workingDir`/`arguments`. A stale override (no longer on disk) is cleared and
falls back to auto with a message; a missing install folder stops resolution with its own message
and clears nothing. Launch args and the wrapper are stored as `List<String>` and edited as text
through `lib/common/shell_words.dart`'s `splitShellWords`/`joinShellWords` (POSIX-ish quoting, no
expansion).

`LaunchNotifier.launchGame` (`lib/state/launch_state.dart`) follows gogdl-cli's `runner.rs` recipe: a
one-time `proton run wineboot` to initialize a fresh prefix, then `proton run <exe> <target args>
<user args>` with cwd set to the target's `workingDir` when it has one, else the executable's parent
directory. Before any of that — wineboot included — the Proton binary and, if a launch wrapper is
set, its first token are validated with `lib/common/executable_lookup.dart`'s `isExecutableFile`/
`resolveExecutable` (a path checked directly, a bare name walked on `PATH`); either failure fails the
launch with a clear message before `pfx` is created or the log rotates. A non-zero `wineboot` exit
fails the launch (`"Prefix initialization failed (exit N) — see
the log"`) without spawning the game, and removes the just-created `<prefix>/pfx` so the next launch
retries init instead of running in a half-created prefix — "is initialized" is otherwise just "`pfx`
exists". Every launch writes the per-game log: a header (command, cwd, the user's env vars, the
target's source), wineboot's output, the game's stdout/stderr (only there, never Lumen's stdout) and a
footer with the exit code. The log is closed before the `exited`/`failed` state is committed, with
the pipe drain capped by `pipeDrainGrace`, and a log that can't be opened never blocks the launch.
`lib/common/game_log.dart` backs the "Open log" actions. The only env vars the tool itself injects
into the game are `STEAM_COMPAT_CLIENT_INSTALL_PATH`/`STEAM_COMPAT_DATA_PATH` — no WINEPREFIX, no
DXVK/winetricks setup. Every spawned process (wineboot, the game, `wineserver -k`, and `xdg-open` for
"Open log" and the login URL via `openExternallyProvider`) starts from `hostEnvironment()`
(`lib/common/host_environment.dart`) with `includeParentEnvironment: false`: the app's environment
minus `APPDIR`/`APPIMAGE`/`ARGV0`/`OWD` when run as an AppImage. The one deliberate exception is
`LaunchNotifier.stopGame`: it runs the release's
`files/bin/wineserver -k` with `WINEPREFIX=<prefix>/pfx` (the game's Windows processes are reparented
to init, so only wineserver can reach them), then escalates to SIGTERM/SIGKILL on the spawned pid
(never its process group, which is Lumen's own). That `WINEPREFIX` goes to `wineserver` only, never
to the game. A game the user stopped always ends `exited`, whatever its exit code. Otherwise, a
non-zero exit only counts as `failed` (`"The game exited immediately (code N)"`) when it happens
within `immediateExitWindow` (10s) of the process being spawned — a later non-zero exit, and a
launcher-style play task whose `proton run` returns within seconds of a successful start, both end
`exited` with the exit code kept.
If the game's `launchWrapper` config (`GameConfig.launchWrapper`) is non-empty, its tokens are
prepended to the `proton run <exe> <args>` invocation so the wrapper (e.g. `gamescope -f --`) becomes
the spawned process — mirroring Steam's launch-option wrappers. The wineboot init call is never
wrapped. This subsystem never talks to the bridge.

### Cloud saves

Save sync is two whole-job bridge streams (`GogBackend.downloadSaves`/`uploadSaves`), not per-file
calls. The bridge resolves GOG's save locations itself from `prefix` + `installPath`, so Lumen has no
known-folder mapping of its own: `prefix` must be the Wine prefix that contains `drive_c`, which is
`<protonPrefixPath>/pfx` (not the Proton prefix root), and `installPath` backs `INSTALL`-relative
locations. There is no automatic conflict resolution or timestamp comparison — download vs. upload
are two explicit, user-triggered directions (`SavesNotifier.downloadSaves`/`uploadSaves`). The bridge
never retries, so the first failure aborts the whole job. Download progress has a job byte total up
front; upload only reports a file count up front, so `SaveTask.progress` is bytes for downloads and
files for uploads. Cloud-save support isn't queryable ahead of time: a game with none completes with
zero files (`SaveTask.isEmpty`), or errors if it declares no cloud storage.

### UI structure

`login_screen.dart` → `home_screen.dart` (top nav bar switches between `library`, `downloads`,
`settings` pages via `navBarItemProvider`, a `NavBarNotifier extends Notifier<NavBarItem>` in
`lib/state/home_state.dart` — the single source of truth for the selected tab; `NavBar` and
`HomeScreen` both watch it rather than keeping their own copy) → `library_page.dart` →
`game_details_view.dart`. Which game is open, and which of its tabs, is `librarySelectionProvider`
(`lib/state/home_state.dart`, null = grid), so it survives nav switches; a refresh whose owned list
no longer has the game clears it. The details view tabs between Overview / Builds / Settings / DLC /
Saves for a single game. `game_action_buttons.dart` is the shared status-driven action row
(Install/Import while not installed, Play/Running once installed) reused in both the library hero
and the game header.

The login screen shows a `CenteredLoader` while the stored session restores, so a restored session
never builds the card. Its steps advance on app resume, focus and typing, never a timer; failures
show inline via `loginErrorText` (`gog_error.dart`), a pasted redirect URL is reduced to its code by
`extractLoginCode`, and the branding pane hides below `Breakpoints.loginSplit`.

The Overview, Builds and DLC tabs share one responsive side column: `lib/theme/breakpoints.dart`'s
`sideColumnWidth` (0 below `Breakpoints.compact` = 600, 280 up to `Breakpoints.wide` = 1200, 340
above) is applied by `lib/components/side_column_layout.dart`'s `SideColumnLayout`, whose
`LayoutBuilder` measures the tab, not the window.

Reusable presentational widgets live in `lib/components/`; theme constants (colors, decorations,
spacing, text styles) live in `lib/theme/` — dark theme only, `Onest` via `google_fonts`.
