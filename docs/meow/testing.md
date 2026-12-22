# Testing: inherited suite, known gaps, priorities

Moved from `CLAUDE.md` (old section 5). The rules and the gate are in `CLAUDE.md`
sections 5 and 6. Read this when you add tests or choose what to cover next.

**Corrections, 2026-12-22.** The inventory below was measured 2026-08-24 and is partly
stale. Against the current tree: `tests/unit/test_config.cpp` exists (Nvenc preset names and
config persistence), so `config.cpp` is partially covered, but parsing, defaults and
validation of untrusted input are still not; `tests/unit/test_stat_trackers.cpp` covers
`stat_trackers.cpp`; `tests/unit/platform/linux/test_misc.cpp` covers part of
`src/platform/linux/misc.cpp`; `test_nvhttp_client_auth.cpp` and `test_nvhttp_unique_id.cpp`
exist next to `test_http_pairing.cpp`. `tests/unit` plus `tests/integration` now hold 32
top-level test files, plus `tests/unit/meow/`, `tests/unit/platform/` and `tests/web/`.

Sunshine ships **25** test translation units under `tests/unit` + `tests/integration`
(GoogleTest; 26 `.cpp` under `tests/` if you also count the `tests_main.cpp` runner, which is
not itself a test, plus `tests/unit/platform/macos/test_av_audio.mm`, an Objective-C++ TU that
a `.cpp` glob misses). That is a real suite and we keep it green. But the coverage has holes
precisely where our hardware lives.

### Known gaps — re-verified 2026-08-24 against this base commit

**Core modules with no dedicated test (8 of 23 in `src/*.cpp`)** — some are still linked in
and incidentally exercised as dependencies of other tests (`config.h`, `globals.h`, and
`rtsp.h` are each included by other test TUs), so "untested" here means "nothing tests it on
purpose":
`cbs.cpp`, `config.cpp`, `globals.cpp`, `main.cpp`, `rtsp.cpp`, `stat_trackers.cpp`,
`upnp.cpp`, `video_colorspace.cpp`

> **`nvhttp.cpp` is NOT on this list — it is tested.** `tests/unit/test_http_pairing.cpp`
> (267 lines, `#include <src/nvhttp.h>`) drives all four pairing phases plus an
> out-of-order-call case. An earlier revision of this document listed it as untested; that was
> wrong, and it contradicted `CLAUDE.md` section 7, which tells you to run `test_http_pairing` on auth changes.
> The coverage is *partial*, not absent: `nvhttp.cpp` is ~1477 lines and the tests cover
> pairing, not the client-list / app-list / launch endpoints.

`config.cpp` is the settings parser — security-relevant and genuinely untested. Note that
`tests/integration/test_config_consistency.cpp` does **not** cover it: that test checks that
option names stay consistent across docs, the web UI, and config files. It never includes
`src/config.h` and never exercises parsing, defaults, or validation.

**`src/platform/linux/`: 13 of 14 files untested.** Only `wayland.cpp` has a test
(`tests/unit/platform/linux/test_wayland.cpp` — two cases, both on monitor mode selection).
Untested: `kmsgrab.cpp`, `wlgrab.cpp`, `vaapi.cpp`, `pipewire.cpp`, `portalgrab.cpp`,
`kwingrab.cpp`, `x11grab.cpp`, `cuda.cpp`, `graphics.cpp`, `vulkan_encode.cpp`,
`misc.cpp`, `publish.cpp`, `audio.cpp`

(An earlier revision said "12 of 14", which contradicted its own "only `wayland.cpp` has a
test", and omitted `audio.cpp` from the list. `tests/unit/test_audio.cpp` covers the
cross-platform `src/audio.cpp`, not the Linux backend. Likewise
`tests/unit/platform/test_common.cpp` and `test_virtualhid_input.cpp` are cross-platform.)

Partial coverage added 2026-09-24, by extracting the logic rather than testing the glue:
the metadata-cursor path in `pipewire.cpp`/`kwingrab.cpp` (SPA cursor parsing, the blend,
restore, pointer-mode choice, and the metadata-mode buffer handling driven with in-memory
`spa_buffer`s) is tested through `src/meow/cursor*.h` in `tests/unit/meow/test_cursor.cpp` and
`test_cursor_pipewire.cpp`, and the cropped upload in
`cuda.cpp` through `meow::viewport::cuda_upload_rect()` in `test_viewport_cuda.cpp`. The
PipeWire/Wayland/CUDA calls themselves remain untested without hardware; `tools/meow/*`
holds the probes used to verify them on a real machine.

`kmsgrab.cpp` is the path this project actually streams through on Wayland, and an
untested display-enumeration bug in it blacked out both monitors during development.
Upstream has since fixed that class of bug (`fix(linux/kms): use same methodology for
display name matching and list generation`) — with no test guarding it.

### Rules

1. **Every change to `src/meow/` ships with tests.** No exceptions, no "I'll add them
   after".
2. **Every bug fix starts with a failing test** that reproduces it. If you cannot
   write one, say so explicitly and explain why — do not skip silently.
3. **Touching an untested upstream module?** Add characterization tests for the
   existing behaviour *first*, so you can prove your change didn't alter it.
4. **Prefer testing real behaviour over mocks.** A test that asserts a mock was called
   proves nothing about whether streaming works.
5. **Display/capture logic must be testable without hardware.** Enumeration, name
   matching, and mode selection are pure functions over device descriptions — extract
   them so they can be tested. That is what would have caught the KMS bug.

### Priority order for new tests

1. `config.cpp` — parsing, defaults, validation of untrusted input. Fully untested today.
2. `nvhttp.cpp` **beyond pairing** — the client-list, app-list, and launch endpoints.
   Pairing is already covered by `test_http_pairing.cpp`; the rest of this security
   boundary is not.
3. KMS/Wayland display enumeration and selection.
4. `rtsp.cpp` — session setup.
5. Everything else.
