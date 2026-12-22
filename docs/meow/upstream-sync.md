# Upstream sync: drift measurement and verified states

Moved from `CLAUDE.md` (old section 4). The sync rules are in `CLAUDE.md` section 4. Read
this when you plan a sync, check the submodules, or hit an `upload-pack: not our ref`
error. Dated states below are snapshots, not current facts.

### Measure drift against the ORIGINAL upstream — never against the fork you branched from

**A clean `git submodule status` proves nothing about currency.** A submodule's `origin` can
point at somebody's fork; it will report clean while sitting months behind the real project.
This is not hypothetical — it is exactly how Apollo's protocol core rotted (see `fork-rationale.md`).

So for every submodule, check *where it points* before you check whether it is current:

```bash
# where each submodule actually points
git show HEAD:.gitmodules | grep -E 'path|url' | paste - -

# measure the pin against the TRUE upstream, not against origin
# no remote needed, and unlike `remote add` this is safe to re-run
git -C third-party/moonlight-common-c ls-remote \
    https://github.com/moonlight-stream/moonlight-common-c.git HEAD
# compare that SHA with our pin:
git ls-tree HEAD third-party/moonlight-common-c
```

Beware: a submodule's checked-out `origin` may be a leftover from an older base even when
`.gitmodules` is correct. Trust `.gitmodules` at `HEAD`, not the remote in the working copy.

#### Verified good state — 2026-09-26, synced to Sunshine `e1e6700b`

Nine upstream commits on top of the 2026-09-24 state below. The protocol core did not move:
`third-party/moonlight-common-c` is still pinned `62e06638`, which is still `HEAD` on
`moonlight-stream/moonlight-common-c` as of 2026-09-26 (`git ls-remote`). Upstream bumped two
submodules, both verified equal to their originating project's `HEAD` on 2026-09-26:
`third-party/dockle` `c1bca82` -> `ce11c38` (`LizardByte/dockle`) and
`third-party/plasma-wayland-protocols` `382dfab` -> `c5ac4db` (`KDE/plasma-wayland-protocols`,
same SHA on `invent.kde.org`). Of the three `LizardByte-infrastructure/*` mirrors,
`wlr-protocols` (`bf4fc79`) equals freedesktop `HEAD` and `Simple-Web-Server` (`546895a`)
equals `gitlab.com/eidheim` `HEAD`, but **`wayland-protocols` (`ee78491`) is behind
freedesktop `HEAD` (`819004ad`)** — upstream's pin, unchanged by this sync, recorded as drift
rather than re-pinned by us.

#### Previous verified state — 2026-09-24, synced to Sunshine `c48e50e4`

Of the 16 submodules, **13 point at the originating project and 3 point at LizardByte's own
mirror org** (see caveats below). The protocol core is exactly at upstream HEAD:
`third-party/moonlight-common-c` -> `moonlight-stream/moonlight-common-c`, pinned `62e06638`,
which is `HEAD`/`refs/heads/master` on that remote as of 2026-09-24 (`git ls-remote`). It
arrived through upstream's own bump `019b1ba6` (`874ac95` -> `62e0663`, three RFI/IDR
loss-handling fixes: `d85371c`, `be43885`, `62e0663`). This sync also replaced the
`third-party/doxyconfig` submodule with `third-party/dockle` (upstream `3a8dcea0`).

The previous verified state (2026-08-24, base `a2b5da60`) had the same pin at `874ac954`,
then upstream HEAD as of 2026-08-18.

Moving from the Apollo base to Sunshine advanced this submodule **39 commits** and moved it
from `ClassicOldSong/moonlight-common-c` (a fork, pinned `c999436`, 2025-09-01) onto the
original project. Those 39 commits include the security fix `7b026e7 Harden RTSP handling for
malformed Session headers and oversized responses`, `518b244 Rewrite MbedTLS codepaths to use
the modern PSA APIs`, and nanors SIMD/GFNI + enet updates.

**Two caveats on "all legitimate upstreams":**

- Three submodules point at **`LizardByte-infrastructure/*`**, which is LizardByte's own
  mirror org rather than the originating project:
  `Simple-Web-Server` (originally `eidheim/Simple-Web-Server`), `wayland-protocols`, and
  `wlr-protocols`. These are vendored mirrors, not upstream. Treat them as a drift risk and
  re-check them on each sync.
- **`upload-pack: not our ref` means your module config is stale — it is NOT an upstream
  bug.** This bites on any clone that once tracked Apollo. `.gitmodules` at `HEAD` is correct,
  but `.git/modules/<path>/config` keeps the OLD remote (e.g. `ClassicOldSong/*`) and is not
  re-read automatically, so git asks the wrong server for a SHA it has never heard of. The
  pin itself is fine — verify with `git ls-remote <correct-url>` before blaming anyone. Fix:
  ```bash
  git submodule sync --recursive        # rewrites module configs from .gitmodules
  git submodule update --init --recursive
  ```
  `git submodule sync` skips deinitialised submodules; run `git submodule init <path>` first
  if you have deinitialised one. **Never "fix" this by re-pinning** — re-pinning to silence a
  local misconfiguration is how a fork silently drifts off upstream.

**"Moonlight upstream is dead" is false**, and acting on it would be a costly mistake. It is
now false of *every* repo in the org, including the one it used to be true of.
`moonlight-android` revived: last `master` commit **2026-09-02** (`98c12beb`), with 30 commits
in 2026-08/09 alone (verified 2026-09-03). The protocol core is actively maintained —
`moonlight-common-c` and `moonlight-qt` both had commits in August 2026.

Releases lagged the commits: as of 2026-09-03 `moonlight-android`'s newest GitHub release was
still v12.1 (2024-02-28). **Corrected 2026-12-22:** moonmeow's `docs/meow/upstream-sync.md`
records that v12.2 shipped on 2026-09-12, so the "ships patches, not versions" claim no
longer holds. Check commits when deciding whether something is maintained. That file also
records the resulting cherry-pick-not-merge policy for the Android client.
