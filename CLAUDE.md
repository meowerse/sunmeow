# sunmeow - agent rules

Host-side streaming server. Fork of **LizardByte/Sunshine** (`master`; our default branch is
`sunshine-base`). Read this before your first edit. Section numbers are cited from
`README.meow.md`, `TOUCHPOINTS.md` and `ci.yml`; keep them stable.

Upstream's `AGENTS.md` rules still bind and are imported here: doxygen on everything (the
build fails without it), localization only in `en`, `.clang-format`, tests for changed code,
the Windows msys2 build prefix, and no issues or PRs in the LizardByte org (ours go to
`meowerse/sunmeow`).

@AGENTS.md

Reference docs (read when the task needs them):
- `docs/meow/fork-rationale.md`: why Sunshine and not Apollo. Read before proposing a new base or porting an Apollo feature.
- `docs/meow/upstream-sync.md`: dated drift measurements and submodule states. Read when you plan a sync or check a submodule.
- `docs/meow/testing.md`: test inventory, known gaps, priorities. Read when you add tests.
- `docs/meow/TOUCHPOINTS.md`: registry of upstream edits. Read before editing an upstream file.
- `README.meow.md` (build and run), `docs/meow/going-live.md`, `docs/meow/viewport-following.md`: fork notes.

## 1. What this repo is

Based on Sunshine, not on ClassicOldSong/Apollo. Apollo was measured and rejected: 616
commits behind Sunshine, 103 conflicting files, mutually exclusive API rewrites (details in
`docs/meow/fork-rationale.md`). Apollo is a reference, not an ancestor: port a feature as an
isolated module under section 2, never by merging Apollo.

Remote-name trap: remote names are local and have been the reverse of what you would guess
(`origin-upstream` was Sunshine and `upstream` was Apollo). Run `git remote -v` before every
fetch or merge: merging the Apollo remote pulls Apollo into the tree. In a fresh clone name
them `sunshine` (https://github.com/LizardByte/Sunshine.git) and `apollo`
(https://github.com/ClassicOldSong/Apollo.git).

## 2. Additive-only (prime directive)

Never modify an upstream file in place when you can add a new one. Apollo edited upstream
files freely and 11 months later could not merge 146 Linux/Wayland/KMS/NVENC commits.
In order, stop at the first that works:
1. New file in `src/meow/`. No upstream file changes.
2. Subclass or wrap an upstream type from `src/meow/`.
3. One-line hook in an upstream file that calls into `src/meow/`. No logic in upstream files.
4. Multi-line upstream edit: needs a `MEOW-TOUCH` entry (section 3) and a PR note on why 1 to 3 were impossible.

Forbidden without explicit human sign-off: renaming upstream symbols, files or namespaces;
reformatting or re-indenting upstream files; changing an upstream function signature;
drive-by cleanups in upstream code. Each turns a clean merge into a conflict.

## 3. Touch-point registry

Every edit to a file we did not create is marked in place and recorded in
`docs/meow/TOUCHPOINTS.md` (file, marker, why layers 1 to 3 were insufficient, date):

```cpp
// MEOW-TOUCH(clipboard): dispatch to our clipboard bridge
meow::clipboard::on_stream_start(session);  // <- the entire edit
```

Before every sync run `git grep -n 'MEOW-TOUCH'`: it lists the places a merge can hurt.
Keep it short; a growing registry means features are welded into upstream code. Files that
cannot carry a comment (JSON) are recorded in the registry without a marker.

## 4. Syncing with upstream

Monthly at minimum. Sync only from the remote that points at
LizardByte/Sunshine (check `git remote -v`):

```bash
SUNSHINE=<that remote>/master
git fetch <that remote>
git log --oneline HEAD..$SUNSHINE | wc -l                # how far behind
git merge-tree --write-tree --name-only HEAD $SUNSHINE   # conflicts, tree untouched
git branch backup/sync-$(date +%Y%m%d)                   # BEFORE resolving
git merge $SUNSHINE
```

- Never `checkout --ours/--theirs`, never `merge -X ours/theirs`: blanket-accepting a side
  is silent data loss. Read both sides of every hunk and keep both intents.
- If you cannot tell what a side meant, stop and ask a human. Delete-versus-edit and rename
  conflicts drop content most often; decide those out loud.
- Loss check after committing the merge: `git log --oneline HEAD..backup/sync-<date>` must print nothing
  (no commit of ours is missing), read `git diff backup/sync-<date>` for dropped lines, and
  `git grep -nE '^(<<<<<<<|=======|>>>>>>>)'` (no markers). Then run the gate (section 6):
  a merge resolution is new, unreviewed code.
- Submodules: a clean `git submodule status` proves nothing about currency. Check where
  each points (`git show HEAD:.gitmodules`) and compare the pin
  (`git ls-tree HEAD third-party/moonlight-common-c`) with
  `git ls-remote https://github.com/moonlight-stream/moonlight-common-c.git HEAD`.
  Trust `.gitmodules` at `HEAD`, not a clone's leftover remote.
- `upload-pack: not our ref` means a stale module config, not an upstream bug. Run
  `git submodule sync --recursive`, then `git submodule update --init --recursive`. Never
  fix it by re-pinning.

## 5. Testing

1. Every change to `src/meow/` ships with tests (GoogleTest, `tests/unit/meow/`).
2. Every bug fix starts with a failing test; if you cannot write one, say why.
3. Touching an untested upstream module: add characterization tests first.
4. Prefer real behaviour over mocks: a mock-was-called test proves nothing about streaming.
5. Make display and capture logic testable without hardware (pure functions over device
   descriptions). `tools/meow/` holds the on-hardware probes.

The Linux capture backends and `rtsp.cpp` have little or no coverage; see
`docs/meow/testing.md` for the current gaps and priorities.

## 6. The gate: run before every push

```bash
cmake -B build -G Ninja -DBUILD_TESTS=ON
cmake --build build
./build/tests/test_sunshine        # full suite must pass
```

The gate, CI and `README.meow.md` use `build/` (gitignored), not upstream's `cmake-build-` prefix.

Nothing is pushed on a red gate. For any change to capture, encoding or input, also stream
once and confirm picture and keyboard work. CI (`ci.yml`, pull requests and pushes to
`sunshine-base`) builds on Arch with CUDA and docs off, runs `npm test` and the suite with
the hardware-bound suites excluded; it does not cover the NVENC path.

The test binary never sees your real config: `tests/meow/config_sandbox.cpp` points
`XDG_CONFIG_HOME` (and `HOME` on macOS) at a fresh `mkdtemp` directory before static
initialisation, because suite runs once destroyed live pairings. Consequence on a desktop
session: `EncoderVariants/EncoderTest.*` capture through the XDG portal and block on its
screencast consent dialog until someone answers it. Answer the dialogs, or run
`--gtest_filter=-EncoderVariants/EncoderTest.*` (CI excludes the same suite) and say so in
the report. Never point the tests at the real config directory.

## 7. Security

This server accepts network connections and injects input into the host desktop. Treat every
boundary as hostile.
- Never weaken pairing or auth to ease development, not even temporarily.
- Validate all network input: client-supplied resolutions, codecs and paths reach real APIs.
- Never log secrets: no keys, PINs, tokens or certificates.
- `upnp` stays off by default: it punches a hole in the router and defeats a Tailscale-only deployment.
- Bind narrowly: a server on `0.0.0.0` leaves only a firewall between it and the LAN.
- New dependencies need justification in the PR; each is attack surface.
- On any change near auth, run `test_crypto`, `test_http_pairing` and `test_confighttp` and say so in the PR.

## 8. Working in parallel

One feature per branch, each confined to its own `src/meow/` module. Two agents must not
edit the same upstream file in a cycle: coordinate through `TOUCHPOINTS.md`. Rebase on the
synced base before opening a PR; never merge a stale branch.

## 9. Reporting

Report verified (ran it, output shown), assumed (not checked) and not done (and why).
"Should work" is not a status; name every skipped step, since a hidden skipped gate stops
anyone else from checking.
