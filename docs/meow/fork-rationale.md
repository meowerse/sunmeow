# Fork rationale: why Sunshine and not Apollo

Moved from `CLAUDE.md` (old section 1). Read this before you propose a new base, a merge
of Apollo, or porting an Apollo feature. The numbers were measured on the dates given;
re-measure before acting on them.

`sunmeow` is based on **LizardByte/Sunshine** (`master`), not on ClassicOldSong/Apollo.

We evaluated Apollo (the fork whose features we wanted) and rejected it as a base
with measurements, not taste:

| Measurement | Value |
| --- | --- |
| Apollo behind Sunshine | 616 commits |
| Apollo fork point | 2025-09-26 |
| Commits touching Linux/Wayland/KMS/NVENC Apollo was missing | 146 (55 are `fix(…)`) |
| Commits touching Linux/Wayland/KMS/NVENC Apollo contributed | 14 |
| Files conflicting on a Sunshine→Apollo merge | 103 |
| Apollo's headline feature (virtual display) | **Windows only** |

Re-verified 2026-08-24 on full (non-shallow) history. If a shallow clone makes these
numbers collapse, run `git fetch --unshallow <remote>` before trusting anything.

Count conflicts by **paths only** — `git merge-tree --name-only` follows the path list with a
blank line and then an informational `Auto-merging`/`CONFLICT` block, so a naive `tail -n +2`
counts the commentary too and reports ~320 (or ~337 with stderr folded in) instead of 103:

```bash
git merge-tree --write-tree --name-only $APOLLO $SUNSHINE 2>/dev/null | sed -n '2,/^$/p' | grep -c .
git merge-tree --write-tree --name-only $APOLLO $SUNSHINE 2>/dev/null | grep -c '^CONFLICT'
```

The merge was attempted and aborted deliberately. It failed not on volume but on
**mutually exclusive API rewrites** — two examples that decided it:

```cpp
// src/crypto.h — cannot hold both
Apollo:    void add(p_named_cert_t &named_cert_p);  // underpins Apollo's permission system
Sunshine:  void add(x509_t &&cert);                 // Sunshine's rewritten cert handling
```

```cpp
// src/platform/linux/wlgrab.cpp — Sunshine fixed a real Wayland bug Apollo still has
Apollo:    img->frame_timestamp = frame_timestamp;
Sunshine:  img->frame_timestamp = current_frame->frame_timestamp;
```

`src/platform/linux/vaapi.cpp` was a full rewrite of rate-control selection on both
sides. There is no resolution that preserves both intents.

**Apollo remains a reference, not an ancestor.** To adopt an Apollo feature, port it
deliberately as an isolated module under the rules in `CLAUDE.md` section 2 — never by merging Apollo.

A remote pointing at Apollo exists for reading their implementation.
