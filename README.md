<table width="100%">
<tr>
<td width="180" valign="middle" align="center">

<img src="https://raw.githubusercontent.com/ARKlight-Ecosystem/ARKlight/main/ARKlight-logo.png" alt="Rei">

</td>
<td valign="middle">
<div align="center">

# C_ARKlight Compiler Framework

**A C first compiler for building static websites where developers work
with a structured component API, No templating language, while the output remains ordinary, dependency-free `Hyper Text Markup Language` `Cascading Style Sheets` `JavaScript`.**

Stable by design. Callable from anywhere.

Motto: **Write Once, Compile Everywhere**

[![C](https://img.shields.io/badge/C-C11-A8B9CC?style=flat-square&logo=c&logoColor=white)](https://en.wikipedia.org/wiki/C11_(C_standard_revision))
[![License: GPLv3+](https://img.shields.io/badge/license-GPLv3%2B%20with%20linking%20exception-blue?style=flat-square)](./LICENSE)
[![Status](https://img.shields.io/badge/status-pre--alpha-orange?style=flat-square)](#status)
[![Website](https://img.shields.io/website?url=https%3A%2F%2Farklight.arklight-compiler.workers.dev%2F&style=flat-square&label=website)](https://arklight.arklight-compiler.workers.dev/)
[![GitHub Stars](https://img.shields.io/github/stars/ARKlight-Ecosystem/C_ARKlight?style=flat-square&logo=github)](https://github.com/ARKlight-Ecosystem/C_ARKlight)
[![Last Commit](https://img.shields.io/github/last-commit/ARKlight-Ecosystem/C_ARKlight?style=flat-square&logo=github)](https://github.com/ARKlight-Ecosystem/C_ARKlight/commits/main)
[![Website Source](https://img.shields.io/badge/website-source-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/ARKlight-Ecosystem/ARKlight.dev)

</div>
</td>
</tr>
</table>

## New here?

If you're deciding whether C_ARKlight is the right layer for you,
read in this order:

1. **[Proposal & Architecture](./docs/PROPOSAL.md)** — why this
   exists alongside the Python project, and how the two stay in sync.
2. **[Terminology](./docs/TERMINOLOGY.md)** — IR vs. `.arklight`, the
   one distinction every other doc assumes you already have.
3. **[Addendum](./docs/ADDENDUM.md)** — the `.arklight` file format,
   the compile-time model, and why the build is split the way it is.
4. **[Implementation Log](./docs/IMPLEMENTATION.md)** — the staged
   build-out, Stage -1 through Stage 8, if you want to see how this
   was actually built rather than just how it's meant to work.

Most people only need the [Overview](#overview) and [Get
started](#get-started) sections below — start there, and come back to
the docs above if you need the *why* behind a decision.

> [!WARNING]
> **Status: pre-alpha.** C_ARKlight is a work in progress — not even
> worthy of being called "alpha" yet. Interfaces, the `.arklight`
> format, and the staged backend layout can all still change. It
> tracks a pinned, already-released version of ARKlight on purpose
> (see [Where it fits](#where-it-fits)), so treat it as a slow-moving
> mirror of a fast-moving project, not a drop-in replacement yet.

---

## Table of contents

- [Overview](#overview)
- [Where it fits](#where-it-fits)
- [Status](#status)
- [Get started](#get-started)
- [The API](#the-api)
- [What v1 includes](#what-v1-includes)
- [Part of ARKlight](#part-of-arklight)
- [Docs map](#docs-map)
- [License](#license)

---

## Overview

C_ARKlight takes an already-built ARKlight site — normalized,
validated, expressed as intent, not markup — and turns it into real
files: HTML, CSS, JavaScript, and a sealed `.ark` bundle.

It does one job, and it does it in C: a small, dependency-free
library behind a stable ABI. No interpreter. No runtime. Just a
compiler, and a header any language can link against.

```c
ArkSite* site = ark_load_arklight(bytes, len, &err);
ArkBuildResult* result = ark_build(site, 0, &err);
ark_write_output(result, "ARK", &err);
```

That's the whole surface most callers ever touch. `bytes`/`len` here
are the contents of a `.arklight` file — the machine-facing encoding
of a site's IR. See
[`docs/TERMINOLOGY.md`](./docs/TERMINOLOGY.md) if "IR" vs.
"`.arklight`" isn't already familiar: short version, IR and
`.arklight` both exist and both matter, but for different readers —
IR is the human-facing, conceptual tree (what shows up in docs,
diagrams, and debug output), `.arklight` is the binary, machine-facing
encoding of that same tree (what's actually portable — versioned,
self-describing, safe to write to disk and hand to a different
process, possibly a different language's binding, later). Only
`.arklight` ever crosses this boundary; IR never does.

---

## Where it fits

ARKlight, the Python project, is where sites are authored and where
the language evolves — new components, new backend behavior, the
whole roadmap. C_ARKlight doesn't try to keep pace with that. It picks
up only what's already shipped, and stayed unchanged through another
release.

```
ARKlight (Python)  ──  moves fast, defines what's next
       │
       │  ships, then stays unchanged for a release
       ▼
C_ARKlight (C)     ──  moves slowly, on purpose
```

**C_ARKlight v1 tracks ARKlight v0.0431**, as released. Nothing newer,
nothing experimental. What that includes is below.

## Status

A work in progress. Not ready to sortie yet. Not even worthy to be referred as **Alpha** at the moment.

---

## Get started

```bash
cmake -S . -B build     # configure; each backend is its own CMake target,
                         #   linked into one libC_ARKlight at the end
cmake --build build      # libC_ARKlight.a / .so / .dll
ctest --test-dir build   # runs against ARKlight's own test fixtures
cpack --config build/CPackConfig.cmake
                         # packages the .so/.dll/.dylib + header + .pc file
                         #   (drop-in replacement for `make install`)
```

Zero external dependencies. No crypto library, no build system
dependency beyond CMake/CTest/CPack themselves. Internally the source
tree is modular — one directory and one CMake target per backend
(`core/`, `backends/html/`, `backends/css/`, `backends/js/`, and
later `backends/desktop/`, `backends/android/`) — but the externally
visible artifact is unchanged: one `libC_ARKlight.so`/`.dll`/`.dylib`
plus `C_ARKlight.h`. See
[`docs/ADDENDUM.md`](./docs/ADDENDUM.md) §4 for why it's
shaped this way.

---

## The API

```c
#include "C_ARKlight.h"

char* err = NULL;

ArkSite* site = ark_load_arklight(bytes, len, &err);
ArkBuildResult* result = ark_build(site, /* default backends */ 0, &err);

ark_write_output(result, "ARK", &err);
ark_pack("ARK", "site.ark", /* passphrase */ NULL, /* plain */ 0, &err);

ark_free_result(result);
ark_free_site(site);
```

One boundary in, one function to build, one to pack. Every language
binding — Python, JavaScript, anything with C FFI — talks to C_ARKlight
through the same `.arklight` file: the machine-facing encoding of a
site's IR, described in full in
[`docs/ADDENDUM.md`](./docs/ADDENDUM.md) §2, with the
broader architecture in
[`docs/PROPOSAL.md`](./docs/PROPOSAL.md).

C_ARKlight's own C frontend is the one exception: it builds and
consumes its own native `ArkNode*` tree directly, in-process, and
never round-trips through a `.arklight` file at all (`ark_load_root`,
`docs/PROPOSAL.md` §3.4).

---

## What v1 includes

Everything shipped in ARKlight v0.0431:

- The full component set — layout, text, forms, tables, media,
  responsive images, native widgets, and more. Around 87 components
  in total.
- HTML, CSS, and JS backends, including the intrinsic-responsive
  layout classes and the closed behavior/action vocabulary.
- Page metadata — title, description, favicon, Open Graph.
- Custom CSS classes via `site.style(...)`.
- `.ark` bundles — sealed by default, plain on request.

Nothing from ARKlight's in-progress work is here yet. That's
intentional — see [`docs/PROPOSAL.md`](./docs/PROPOSAL.md)
for the sync model, and
[`docs/IMPLEMENTATION.md`](./docs/IMPLEMENTATION.md) for how
this was built, stage by stage.

---

## Part of ARKlight

C_ARKlight is the backend. It doesn't author sites, and it isn't where
you'd go to write one. Except you have a stubborn preference for C and its syntax/semantic rules.

- **[ARKlight](https://github.com/ARKlight-Ecosystem/ARKlight)** — the Python
  package. Write your site here.
- **`@arklight/js`** — the JavaScript/TypeScript package. Same idea,
  for Node.

Both can run entirely on their own, in pure Python or pure JS. Both
can also link straight into C_ARKlight instead. Either way, the output
is the same.

---

## Docs map

All long-form docs now live under [`docs/`](./docs):

- [`docs/TERMINOLOGY.md`](./docs/TERMINOLOGY.md) — IR vs.
  `.arklight`, start here if a term is unclear.
- [`docs/PROPOSAL.md`](./docs/PROPOSAL.md) — architecture,
  sync model, C ABI surface.
- [`docs/ADDENDUM.md`](./docs/ADDENDUM.md) — the `.arklight`
  file format, the compile-time model, modular-internal build.
- [`docs/IMPLEMENTATION.md`](./docs/IMPLEMENTATION.md) —
  staged build-out, Stage -1 through Stage 8.
- [`docs/DESIGN-NOTES.md`](./docs/DESIGN-NOTES.md) — later backends
  (desktop, Android) and the internal GUI library they may share.
  Forward-looking notes only — nothing here is committed or built yet.

---

## Badge

If you built your site with ARKlight, feel free to show it off:

<p>
<img src="https://raw.githubusercontent.com/ARKlight-Ecosystem/ARKlight/main/arklight-badge.svg" alt="Built with ARKlight" height="72">
</p>

Markdown:

```md
[![Built with ARKlight](https://raw.githubusercontent.com/ARKlight-Ecosystem/ARKlight/main/arklight-badge.svg)](https://github.com/ARKlight-Ecosystem/ARKlight)
```

HTML:

```html
<a href="https://github.com/ARKlight-Ecosystem/ARKlight">
  <img src="https://raw.githubusercontent.com/ARKlight-Ecosystem/ARKlight/main/arklight-badge.svg" alt="Built with ARKlight" height="72">
</a>
```

---

## License

<a href="https://www.gnu.org/licenses/gpl-3.0"><img src="https://www.gnu.org/graphics/gplv3-127x51.png" alt="GNU GPLv3 Image"></a>

C_ARKlight is licensed under the
[GNU General Public License v3.0](https://github.com/ARKlight-Ecosystem/C_ARKlight/blob/main/LICENSE)
or later plus the **C_ARKlight Linking Exception** — its own terms,
distinct from ARKlight's (the Python project's scope carve-out doesn't
fit a linkable C library, which is exactly why this exception exists).
Full text: [`LICENSE`](./LICENSE) in this repository.

**Sites you build.** Compiling a site with C_ARKlight does not place
that site's source or output under the GPL, and you're not obligated
to carry a "Built with C_ARKlight" notice on it — with one exception:
if the output includes a verbatim or lightly-modified copy of
C_ARKlight's own GPL-licensed runtime fragment, that fragment stays
under this license and must keep its existing attribution comment
intact.

**Linking against C_ARKlight.** The Linking Exception lets an
Independent Module — any code that talks to C_ARKlight only through
the public interface in `include/C_ARKlight.h` — be conveyed under
terms of your own choosing, provided C_ARKlight's own source (and any
modifications to it) stays available under this license, and the
combined work keeps the attribution below.

**Forks of C_ARKlight.** If you convey the library's source, or a
work based on it, keep a visible "Based on C_ARKlight" or "Powered by
C_ARKlight" notice alongside the usual GPL notices.

**Logo and badge.** `ARKlight-logo.png` and `arklight-badge.svg` are not covered by the GPL grant above, and the ARKlight Additional Terms' scope section (`LICENSE`, "Additional Terms" §3) does not extend to them either -- that section only reaches the compiler's own source and the `arklight.js` runtime. You're welcome to display either image verbatim for the attribution use described in the [Badge](#badge) section above. Modifying them and distributing the result as "the ARKlight logo" or "the ARKlight badge," or using them in a way that implies endorsement by this project, is not covered by any license granted here.

**ARKlight's own license** lives in its own repository and is
unaffected by this one:
[ARKlight-Ecosystem/ARKlight `LICENSE`](https://github.com/ARKlight-Ecosystem/ARKlight/blob/main/LICENSE).
