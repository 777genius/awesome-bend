# Awesome Bend [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[<img src="media/logo.png" align="right" width="128" alt="Bend">](https://bend-lang.com)

> High-level language for massively parallel CPU and GPU programs, with an affine dependent type system.

This list is **current Bend**: `bendlang/bend`, 2.0.x. It is not Bend 1 (`HigherOrderCO/Bend1`, `cargo install bend-lang`, `bend run-cu`).

Catalog updated: **11 November 2026** (targeted additions reviewed 23 November 2026). Latest stable release: [Bend 2.0.41](https://github.com/bendlang/bend/releases/tag/v2.0.41) (verified 27 December 2026).

```sh
curl -fsSL https://bend-lang.com/install.sh | sh
```

The official release also supports Homebrew (`brew install bendlang/bend/bend`) and Nix (`nix profile install github:bendlang/bend`). Run `bend version` before trying a project with a specific compiler requirement. For checking untrusted source, use the installed `bend` rather than `bun bend2/main.ts` from a checkout: the latter reads project `bunfig.toml` and `.env`, while the installed CLI ignores them. This is not a sandbox.

Hub packages are pinned to content hashes (`import 0x…/file.bend`); names and versions are aliases (`import name@version/file.bend`). Names of 12–64 characters can be claimed; shorter names are auctioned. The hub has search, hot/new, and posts. Use a published import below, or clone projects without one.

Compiler behavior and APIs change between releases. Check each package's documented requirements and the [official release notes](https://github.com/bendlang/bend/releases) before updating a working pin; publication on the Hub does not establish compiler compatibility.

**Bend 2.0.41 highlights:** CLI diagnostics include source locations; `Window.scale` supports display-native pixels; checker indexing and core `Nat`, `String`, `Map`, and file I/O operations receive performance improvements. The release also fixes checker/verdict, JavaScript module export, native runtime, and formatter issues. See the release notes linked above for details. These compiler changes do not imply that every listed package supports 2.0.41.

The previous [2.0.40 release](https://github.com/bendlang/bend/releases/tag/v2.0.40) introduced Hub README uploads, `bend-cache`, `Array.get_unchecked`, `U32.popcount`, `U32.ctz`, and positioned file writes, and fixed a nonterminating equality proof.

## Contents

- [Official](#official)
- [Catalog](#catalog)
- [Packages](#packages)
- [Tools](#tools)
- [Packaging](#packaging)
- [Learning](#learning)
- [Demos](#demos)
- [Benchmarks](#benchmarks)
- [Papers](#papers)
- [Community](#community)
- [Related](#related)

## Official

- [Bend](https://github.com/bendlang/bend) - Compiler, `Base` library, guide, demos, and papers.
- [Lab](https://bend-lang.com/#lab) - In-browser playground.
- [Hub](https://hub.bend-lang.com/packages) - Content-hash registry with optional names (`import name@version/file.bend`), search, and hot/new rankings; [news and posts](https://hub.bend-lang.com/) are listed separately. `?hub=` can point a local hub at the same page.
- [BendAI](https://bend-lang.com/bendai) - Official proving agent for `LAWS.bend` / `PROOF.bend`.
- [Base](https://github.com/bendlang/bend/blob/main/bend2/base.bend) - Bundled standard library, also printed by `bend base`.

- [BendHub guide](https://hub.bend-lang.com/guide) - Official publishing, naming, laws, and foreign-code guidance, with a separate [public API reference](https://hub.bend-lang.com/api).

## Catalog

- [Bend Packages](https://777genius.github.io/bend-packages/) - Independent community catalog combining curated Awesome Bend entries and official Hub publications, with exact-name search, Hub popularity and update rankings, source-only filters, and verified copy-imports. Latest named imports are offered only after manifest and file SHA-256 checks; reviewed compatibility pins remain available. Hash-only imports are immutable; publication integrity does not establish compiler compatibility.
- [bend-catalog](https://kbrianps.github.io/bend-catalog/) - Live hub index: every hash, laws, size, and import line ([repo](https://github.com/kbrianps/bend-catalog)).
- [Bend Docs](https://bendlib.github.io/bendlib/) - Generated API docs, checker status, and law search for BendHub packages ([repo](https://github.com/bendlib/bendlib)).

- [JendHub](https://jend.leeeet.dev) - Search engine for BendHub and Base definitions, with package and usage filters and plain-text results ([repo](https://github.com/LeeeeT/JendHub)).

- [Bend 2 Package Ecosystem](https://github.com/lilalittle/bend-packages) - Independent weekly registry snapshot with a curated overview and generated alphabetical package index; check import versions against the live Hub.

## Packages

Entries below identify pinned Hub packages and files. When using a reference in Bend source, add a module alias: `import name@version/file.bend as Lib`. Check each project's compiler requirements and tested versions; the Tools section includes compatibility matrices.

The [daily freshness report](https://github.com/777genius/awesome-bend/actions/workflows/freshness.yml) lists optional updates. Keeping a working pin for a documented compatibility reason is fine.

- [gauss](https://github.com/pjdotson/gauss) - Experimental unit-aware engineering calculation engine with SI dimensions.
- [unsga3-bend](https://github.com/AppSprout-dev/unsga3-bend) - U-NSGA-III optimiser with constrained problems, on the hub as `import unified-nsga-iii@0.2.2.0/lib.bend`; the [0.2.3 release](https://github.com/AppSprout-dev/unsga3-bend/releases/tag/v0.2.3) documents custom problem evaluation and a consumer check on Bend 2.0.40 for Hub 0.2.3.0. The older pin remains until the new file checksum is independently verified.
- [bend-lemmas](https://github.com/caiodomingues/bend-lemmas) - Reusable Nat, List, and Bool lemmas for `PROOF.bend` files.
- [bend-tty](https://github.com/caiodomingues/bend-tty) - Terminal raw mode, key decoding, colour detection, and Unicode display-width operations, with proved pure laws and native and Bun lanes; requires Bend 2.0.40.
- [scrapanium](https://github.com/0x5f3759df-fs/scrapanium) - HTTP/1.1, HTTP/2, and TLS WebSockets via a native transport.
- [openai-bend](https://github.com/gouveags/openai-bend) - Typed OpenAI Responses client through a localhost TypeScript SDK companion, on the hub as `import bend-openai-sdk@0.1.0.1/openai.bend`; requires Bend 2.0.34+.
- [anthropic-bend](https://github.com/gouveags/anthropic-bend) - Typed Anthropic Messages client through a localhost TypeScript SDK companion, on the hub as `import bend-anthropic-sdk@0.1.0.1/anthropic.bend`; requires Bend 2.0.34+.
- [bend-codec](https://github.com/777genius/bend-codec) - RFC 4648 hex, Base64, and UTF-8, on the hub as `import bend-encoding@0.2.0.0/hex.bend`.
- [bend-parse](https://github.com/777genius/bend-parse) - Cursor, digits, and finish, on the hub as `import bend-scanner@0.1.0.0/parse.bend`.
- [bend-time](https://github.com/777genius/bend-time) - Gregorian dates, Instant, Duration, Period, ISO week, `P`/`PT`, RFC 3339 subset, IANA zones, and RFC 9557. Release v0.6.0 adds calendar quarter bounds and day-of-year helpers in its source checkout; the Hub core remains `import bend-datetime@0.4.0.1/date.bend`, checked on Bend 2.0.28, 2.0.34, and 2.0.36; zone `import 0x5118d7c8d8a6cbdfca48647d1a5a6fde/zone.bend` still depends on the older core.
- [shake](https://github.com/Emerging-Patterns/shake) - CLI argument parser for flags, options, and nested commands, on the hub as `import shake@0.8.0.0/main.bend`.
- [bend-sha256](https://github.com/Giulio2002/bend-sha256) - SHA-256 with machine-checked proofs against FIPS 180-4, on the hub as `import 0xda83506fb9f059ead7afcfa2f498df5f/sha256.bend`.
- [bend-json](https://github.com/rootagi/bend-json) - JSON parser and serializer with JSON Pointer, NDJSON, machine-checked laws, and regression examples, on the hub as `import 0xf776c27e08f75fc19a070c691bcbb111/json.bend`.
- [bend-net](https://github.com/naoeosavio/bend-net) - HTTP/1.1, HTTP/2, HTTPS, DNS, TLS, and WebSockets, on the hub as `import 0xd66ee682d4ce8c656782ca9e0e4634cb/http.bend`.
- [eztoml](https://github.com/Emerging-Patterns/eztoml) - TOML parser and renderer for Bend 2, on the hub as `import emerging-eztoml@0.10.0.0/main.bend`.
- [ezjson](https://github.com/Emerging-Patterns/ezjson) - JSON for Bend 2, on the hub as `import ezjson@1.4.0.0/main.bend`.
- [mylsm](https://github.com/FabianVegaA/mylsm) - Experimental durable LSM key-value store; 0.6.0.2 provides cursors, snapshots, backups, and a coordinated local owner, with explicit migration from 0.5 storage; validated on Apple Silicon macOS with Bend 2.0.40, with Linux compatibility still open. Hub `import mylsm-lsm-store@0.6.0.2/mylsm.bend`.
- [bend-tui](https://github.com/caiodomingues/bend-tui) - Terminal widgets, full-screen and inline CLI loops, with proved frame-shape and redraw laws; requires Bend 2.0.40 and bend-tty at `f57032b` or later.
- [toon_bend](https://github.com/Dicklesworthstone/toon_bend) - JSON ↔ TOON codec and CLI, golden-tested against the original.
- [ezhttp](https://github.com/Emerging-Patterns/ezhttp) - HTTP/1.1 client and server with auth, cookie, and CORS helpers, on the hub as `import ezhttp@0.24.0.0/main.bend`; requires Bend 2.0.38+.
- [ezaudio](https://github.com/Emerging-Patterns/ezaudio) - PCM clips, WAV codecs, and limited MPEG-1 Layer III support for Bend 2, on the hub as `import emerging-ezaudio@0.6.0.0/main.bend`; the earlier `mp3_pair` guarantee was withdrawn.
- [ezimg](https://github.com/Emerging-Patterns/ezimg) - PNG and baseline JPEG codecs for Bend 2, on the hub as `import emerging-ezimg@1.4.0.0/main.bend`; JPEG defaults and the return type of `count` changed in this version.
- [bend-collections](https://github.com/Giulio2002/bend-collections) - Verified containers, numeric utilities, and growing proved cryptography (SHA-3, BLAKE2/BLAKE3, Argon2id, ChaCha20-Poly1305, AES-GCM, X25519, Ed25519, secp256k1), on the hub as `import bend-collections@1.0.0.0/src/containers/hash_table.bend`.
- [bend-mathlib](https://github.com/bendlib/bendlib) - Machine-checked arithmetic, list, sorting, string, and algebra lemmas, on the hub as `import bend-mathlib@0.8.1.0/nat.bend`; upstream 0.8.1.1 confirms the older pin still works on Bend 2.0.40; 0.8.2.0 adds 29 reversed lemmas and is checked with Bend 2.0.40.
- [BendSR](https://github.com/k3ybladewielder/BendSR) - Parallel symbolic regression, on the hub as `import 0x07516e23611e5287ce89bcff661be83f/BendSR.bend`.
- [bend_tensors](https://hub.bend-lang.com/n/bend-tensors) - Dense linear algebra with shapes in the types, on the hub as `import bend-tensors@0.0.0.2/bend_tensors.bend`.
- [stiff](https://github.com/fraylabs/stiff) - Experimental native HTTP, routing, streaming, and SQLite-backed local state; version 0.6.1 targets Bend 2.0.36 (0.6.0 remains for Bend 2.0.35).
- [bendygrad](https://github.com/KapioKai/bendygrad) - Tinygrad front-end in Bend 2: views, buffers, autodiff, and SGD.
- [bend-machines](https://hub.bend-lang.com/0x9fc0cec754888f0fecabce899ddf2ee5/main.bend) - Root-of-Lisp, Core, STG, and STG→C in one hub package, `import 0x9fc0cec754888f0fecabce899ddf2ee5/main.bend`.
- [bend-kit](https://github.com/paymog/bend-kit) - Independently published Bend 2 packages for codecs, collections, networking, storage, cryptography, services, proto3 codecs with typed `protoc` generation, and binary64 soft-float. Bytes `import bend-kit-bytes@0.3.3.0/bytes.bend`; HTTP `import bend-kit-http@0.38.5.0/http.bend`. The alpha project requires Bend 2.0.38 or newer and Bun 1.4.2 on macOS or Linux (including WSL); use the dependency pins of the receiving package when passing typed values; laws do not cover the C or JavaScript host effects.
- [V](https://hub.bend-lang.com/n/near-v-framework) - Data structures and architecture as types. Arc `import near-architecture@0.9.1.0/arc.bend`; V `import near-v-framework@0.7.0.0/v.bend`.
- [jonlib](https://github.com/jonathanperis/jonlib) - Graphics, image-codec, and math library inspired by raylib; requires its pinned Bend 2.0.39 checkout and compiler overlay.
- [bend-lawful-stdlib](https://hub.bend-lang.com/n/bend-lawful-stdlib) - Typeclass-style Ord, Semigroup, and Group with their laws, `import bend-lawful-stdlib@0.1.0.0/src/class.bend`.
- [ber](https://github.com/FabianVegaA/ber) - Version-controlled data on MyLSM with certified merges, on the hub as `import ber-core-store@0.1.2.0/ber.bend`.
- [bend-parallel](https://github.com/costamatheus97/bend-parallel) - Parallel prefix sums, histograms, and a stable counting sort, on the hub as `import bend-parallel@0.1.0.0/scan.bend`.
- [bend-schema](https://github.com/nohzafk/bend-schema) - JSON schema checker whose core is proved in Bend, used from TypeScript or Bend, with an optional Effect v4 codec adapter and tested JSON Schema 2020-12 export; exported schemas omit refinement predicates and runtime budgets. Hub `import bend-schema-lib@0.4.1.0/core.bend`.
- [wordlib](https://github.com/Yazington/wordlib) - Machine-word laws on the hub as `import 0xb13667d52aa56e002b4d09883d7fce3e/PROOF.bend`; checkout also includes list laws and a sum prover.
- [bend-over](https://github.com/subtleGradient/bend-over) - SQLite and JavaScript interop with native, Bun, and browser examples. SQLite `import bend-over-sqlite@0.1.0.1/sqlite.bend`.
- [bend-trace-context](https://hub.bend-lang.com/n/bend-trace-context) - W3C Trace Context propagation for Bend, Node, and browsers, with proved protocol rules and context generation. Hub `import bend-trace-context@0.2.0.0/trace_context.bend`; requires exactly Bend 2.0.34.
- [bend-csv](https://github.com/nohzafk/bend-csv) - CSV parser with quoted and multiline fields, custom separators, a TypeScript bridge, and machine-checked core laws. Hub `import bend-csv-parser@0.1.0.1/core.bend`; requires Bend 2.0.35.
- [raptorq-bend](https://github.com/hotschmoe/raptorq-bend) - RFC 6330 RaptorQ encoder and decoder with parallel multi-block object support and Rust reference vectors.
- [bend-merkle-tree](https://github.com/adust09/bend-merkle-tree) - Hash-generic, capacity-bounded Merkle trees with SHA-256 and independent golden vectors; requires Bend 2.0.34.
- [bend-ml](https://github.com/nuxyel/bend-ml) - Shape-typed tensors over flat arrays with proved shape laws, parallel CPU and GPU products, byte-level BPE with a proved round trip, and a binary weights reader (foreign C and JavaScript), with CPU MNIST and GPT-2 demos; requires Bend 2.0.40. Tensor `import bend-ml-tensor-array@0.1.21.0/main.bend`; the hub packages also include `import bend-ml-tensor-gpu@0.1.5.3/main.bend` and `import bend-ml-binary-read@0.2.0.1/main.bend`, and the list-based tensor and autograd packages are frozen.
- [bend-smtp](https://github.com/kbrianps/bend-smtp) - SMTP client with TLS, OAuth, DKIM, SMTPUTF8, and attachments; its pure core has a machine-checked proof that cleaned addresses and headers carry no CR or LF; native build only (C effects over OpenSSL), tested with Bend 2.0.36, on the hub as `import 0x650cd729029c76d9f6151ee977dc0ae8/smtp.bend`.
- [bender-http](https://github.com/RevCBH/bender-http) - HTTP/1.1 and HTTPS client and CLI with a proved pure codec; uses the sibling bender-dns checkout and is tested on Linux with Bend 2.0.32 and OpenSSL 3.
- [bender-dns](https://github.com/RevCBH/bender-dns) - TCP DNS stub resolver, OS resolver delegation, and a CLI, with proved codec laws; tested on Linux with Bend 2.0.32.
- [bend-zcash-blake2b](https://github.com/Giulio2002/bend-zcash-blake2b) - Proved parameterized BLAKE2b with a C library and Rust blake2b_simd adapter; incremental buffering and host glue are tested, not proved.
- [gax-bend](https://github.com/jobstijl/gax-bend) - Geometric algebra with generated kernels proved against a multivector specification, geometric APIs, and a ray-tracing demo; uses Bend 2.0.35, with GPU experiments on the upstream HIP branch.
- [bend-stream](https://github.com/kbrianps/bend-stream) - RTSP and RTMP clients as sessions that give frames (H.264, H.265, AAC, and G.711 over both), with MPEG-TS and FLV recording, TLS, and reconnection; its laws check RFC vectors and prove that no RTSP request field carries CR or LF; play only, native build only (C effects over OpenSSL), requires Bend 2.0.36+, on the hub as `import 0x2355f41b6f5561f50104a75ccca27cf7/rtsp.bend`.
- [Chromi](https://github.com/amage-si/chromi) - Experimental AMAGE 2D renderer with a CPU reference, retained frames, and a Vulkan GPU path through Voltra; tested on Bend 2.0.37 with Linux X11/XWayland.

- [chelokot/bend-math](https://github.com/chelokot/bend-math) - Experimental exact mathematics with checked rational ordered-field, polynomial-identity, and inequality-certificate laws; its general Cauchy-real model remains incomplete.

- [BendKV](https://github.com/littleBro/BendKV) - Experimental Redis-compatible RESP2/RESP3 key-value server with proved command, storage, and session laws; implements a Redis subset and requires a dedicated patched Bend 2.0.35. Licensed Apache-2.0.

- [Bendvy](https://github.com/dearlordylord/bendvy) - Experimental Bend 2 entity-component system with typed queries, schedules, deferred commands, and native/browser examples; its API remains in progress. Licensed MIT or Apache-2.0.

- [Stelliferous](https://github.com/Kaz9487/Stelliferous) - F32 tensor library with source-level convolution proofs against a fixed FP32 specification, on the hub as `import stelliferous@0.0.3.0/tensor_f32.bend`; checked on official Bend 2.0.37; the upstream v0.0.4 release moves to Bend 2.0.40 and states that 0.0.3 cannot be imported on Bend 2.0.38 or newer. Its training package (convolution, batch norm, activation, and pool layers) is in the same package as `import stelliferous@0.0.3.0/tensor_training.bend`.
- [bend-edit-distance](https://github.com/jware-solutions/bend-edit-distance) - Experimental Edlib-style edit distance and alignment library and CLI, on the hub as `import bend-edit-distance@0.2.2.0/lib.bend`; requires Bend 2.0.37+ and implements only part of Edlib.

- [bend-sat](https://github.com/sebastian-griego/bend-sat) - Experimental SAT solver with watched literals, first-UIP learning, and a proved result checker with DPLL fallback; validated on a pinned Bend 2.0.37 macOS arm64 setup. No license file is provided.
- [bendtorch](https://github.com/aaaxn/bendtorch) - Experimental F32 tensor library with shape-indexed storage, tensor autograd, losses, and SGD, with MNIST training checked against PyTorch. Hub `import bendtorch-core@0.1.0.0/src/tensor/core.bend`; requires its pinned Bend compiler checkout.
- [bend-osdev](https://github.com/ScottMoore0/bend-osdev) - MIT-licensed operating-system libraries: file systems, archives, compression, ELF, partition tables, network headers, capability and LSM policy models, and kernel data structures, each with laws, `--verdict`-accepted proofs, and differential tests; pinned to Bend 2.0.39 and published incrementally on the hub as `bend-osdev-<package>` (for example `import bend-osdev-bytes@0.1.1.1/bytes.bend`).
- [bend2-libs](https://github.com/nicolas-abril/bend2-libs) - Text, XML, CSS, PNG, JPEG, TrueType, SVG-render, byte, archive, and HTTP/1.1 libraries from nicolas-abril's demos onto the hub under the `gralha-` prefix (for example `import gralha-text-scan@0.1.0.1/scan.bend` and `import gralha-ustar@0.1.0.0/ustar.bend`); requires Bend 2.0.37+. The current proved archive packages additionally need a Base with `Nat.mod.go` (merged 18 November 2026); their full checks can use about 6 GB of memory.
- [bentdelta](https://github.com/michaelsproul/bentdelta) - VCDIFF (RFC 3284) delta encoder and decoder compatible with xdelta3, with a machine-checked round-trip law covering targets under 2 GiB less 1 MiB; no license file is provided.
- [MailBend](https://github.com/albertc71/MailBend) - Linux IMAP/SMTP connector for AI agents with a CLI and MCP server, kernel-checked pure mail-policy laws, and Rust TLS helpers; password login only, with iCloud live-tested; pins Bend 2.0.35.
- [bend-keccak](https://github.com/Giulio2002/bend-keccak) - Ethereum Keccak-256 with packed arrays and a kernel-checked sponge refinement proof, on the hub as `import 0x48cee57f42dae6ba4c727fbf982cdd4d/keccak.bend`.
- [bend-visgraph](https://github.com/aaaxn/bend-visgraph) - Visibility graphs of time series ported from ts2vg, natural and horizontal with directed and weighted edges, on the hub as `import bend-visgraph@2.0.0.0/visgraph.bend`; requires Bend 2.0.37.
- [mlbend-hf](https://github.com/adeerkhan/mlbend-huggingface) - Hugging Face dataset client with dataset metadata, file trees, file bytes, and rows-server reads over JSON HTTP, on the hub as `import mlbend-huggingface@0.1.1.0/main.bend`.
- [mlbend-datasets](https://github.com/adeerkhan/mlbend-datasets) - scikit-learn's benchmark datasets fetched from Hugging Face at run time, with pure estimators over the returned values, on the hub as `import mlbend-datasets@0.1.6.0/main.bend`.
- [mlbend-metrics](https://github.com/adeerkhan/mlbend-metrics) - Regression and classification metrics (MSE, MAE, RMSE, accuracy, precision, recall, F1) with an `ALL PROOFS CHECK` gate and no `@unsafe`, on the hub as `import mlbend-metrics@0.1.0.0/main.bend`.
- [bend-env](https://github.com/adeerkhan/bend-env) - Project and environment manager: a manifest, lockfile, and pinned package environment resolved and verified against BendHub; no package-hub release of its own.
- [Bendo](https://github.com/opencoredev/bendo) - Pre-alpha Hono-style web framework with routing, parsing, JSON, and validation proved in `LAWS.bend`, plus a typed TypeScript client; pins Bend 2.0.38 and is not published on the hub.
- [BendTorch](https://github.com/nuxyel/BendTorch) - Typed layers with forward and backward passes, losses, optimizers and checkpoints over bend-ml's tensors, trained step for step against PyTorch twins on MNIST, a two-layer Llama and SmolLM2 (135M to 1.7B), with structural laws checked by `--verdict` and parallel CPU and GPU builds of the same layers, on the hub as `import bendtorch@2.1.0.0/main.bend`; requires Bend 2.0.40. Upstream 3.0.0.0 documents general-rank tensors, broadcasting, and gradient accumulation; the older import remains pending independent verification of the new file checksum.

- [bend-frame](https://github.com/lukaszsamson/bend-frame) - Experimental columnar dataframe library with lazy plans, schema checks, and CSV ETL; import from a checkout, tested with Bend 2.0.39.
- [Element libraries](https://github.com/jonasporto/element-bend-libs) - Bend 2 browser-engine libraries for HTML, URLs, TLS, cryptography, HTTP, compression, and more; the HTML tree builder implements a subset. Hub `import element-html@0.1.0.0/parse.bend`.

- [bend-arrow](https://github.com/Cameron-Lyons/bend-arrow) - Table queries, Parquet read/write, and Arrow IPC streams in Bend 2.0.40, with native and PyArrow interoperability tests; the query engine and database format are library-specific, and SQL and interchange type coverage are partial.

- [bend_html](https://github.com/gramrconsulting/bend_html) - Pure typed HTML construction and rendering with proved escaping and list and table shape laws; raw markup is an explicit escape hatch, and the separate kernel verdict has not been run.

- [bend-tpu](https://github.com/hu00yan/bend-tpu) - Experimental tensor offload over TCP from Bend 2 to a JAX worker on Google TPU, with a NumPy fallback and protocol laws; not a native compiler backend, and the colocated TPU configuration lacks end-to-end timing results.
- [bend-libs](https://github.com/hhefesto/bend-libs) - Web backend libraries for HTTP, routing, JSON, static files, Markdown, hashing, and rate limits, with documented proofs and mutation checks; uses local path imports and a pinned Bend 2.0.39 toolchain. No license file is provided.
- [bend-zip](https://github.com/hhefesto/bend-zip) - Deterministic uncompressed ZIP creation, sequential ZIP reading, and capped streaming raw DEFLATE inflation; differential tests against Haskell zip-archive and zlib are documented on Bend 2.0.39. Reads from a checkout; extracted CRCs are not verified and the output cap can be exceeded by up to 64 KiB.

- [bend-mem](https://github.com/midbant/bend-mem) - Deterministic arena and fixed-size pool allocators, typed buffers, SIMD batch ECS with spatial hashing, zero-copy Vulkan/OpenGL compute pipelines, built-in 2D debug overlay, and CRC32 binary snapshots; tested with Bend 2.0.41, with machine-checked `std430` alignment and snapshot header proofs in `PROOF.bend`.
- [tamandua](https://github.com/Marcux777/tamandua) - Experimental CSV tables and machine-learning feature preparation, including filtering, imputation, category encoding, and F32 matrices; source examples and differential test scripts target Bend 2.0.40, with joins and grouping planned.

- [bend-pg](https://github.com/hhefesto/bend-pg) - PostgreSQL client through the external `psql` executable, with transaction scripts, JSON results, and laws covering query-script construction; the source checkout requires sibling libraries and pins Bend 2.0.39.

- [bend-qt](https://github.com/Bobini1/bend-qt) - Native Qt Widgets and Qt Quick bindings with widget, filesystem explorer, and QML examples; distribution artifacts include the Qt runtime and target Bend 2.0.40.

## Tools

- [bolt](https://github.com/Emerging-Patterns/bolt) - Linter, checker, and LSP written in Bend, with a VS Code extension, on the hub as `import bolt@1.28.0.0/main.bend`; upstream releases starting at 1.65.0 use `bolt check` and `bolt format` in place of the old lint and format commands.
- [tree-sitter-bend2](https://github.com/nicolas-abril/tree-sitter-bend2) - Tree-sitter grammar with highlight, symbol, and indent queries.
- [bend2-fuzzer](https://github.com/nicolas-abril/bend2-fuzzer) - Differential fuzzer for Bend's interpreter, JavaScript and C backends, with optional Metal and CUDA checks.
- [bend-fmt-lsp](https://github.com/bendlang/bend/tree/main/tools/bend-fmt-lsp) - Official formatting-only language server (full document, no diagnostics).
- [bURL](https://github.com/rosdyana/bURL) - HTTP/1.1 and HTTPS client with DNS in Bend and a proof-checked parser.
- [godot-bend](https://github.com/aricarmo/godot-bend) - Proof-of-concept GDExtension for writing Godot games in Bend.
- [bendirstat](https://github.com/kirillleventcov/bendirstat) - Disk-usage analyzer with a parallel scan and a zoomable treemap.
- [teamy-bend](https://github.com/TeamDman/teamy-bend) - Independent Rust implementation of a Bend 2 subset.
- [snap](https://github.com/Emerging-Patterns/snap) - Process runner (`run` / `start` / `par`), on the hub as `import snap@1.5.0.0/main.bend`.
- [bend-init](https://github.com/gouveags/bend-init) - CLI that scaffolds a law-backed starter project, on the hub as `import 0x1e0cc3677d46304c29af14dfd5553385/main.bend`.
- [fire-bend](https://github.com/JonasLoos/fire-bend) - Experimental indentation-based syntax that compiles to Bend.
- [zed-bend](https://github.com/chhoumann/zed-bend) - Zed development extension with Tree-sitter highlighting and diagnostics, completion, navigation, and rename through `bolt lsp`.
- [bend-mode.el](https://github.com/davidawad/bend-mode.el) - Emacs major mode with Eglot formatting and Flymake diagnostics.
- [bend2-language-support](https://github.com/CaioWing/bend2-language-support) - VS Code diagnostics, completions, and snippets.
- [bend2-vscode](https://github.com/nuxyel/bend2-vscode) - VS Code client with a standalone language server.
- [davidawad/tree-sitter-bend2](https://github.com/davidawad/tree-sitter-bend2) - Tree-sitter grammar and queries for Bend 2, shared by Helix, Neovim, and the separate bend.vim plugin.
- [bend-grammar](https://github.com/gouveags/bend-grammar) - TextMate grammar with tokenizer regression tests.
- [beads_bend](https://github.com/Dicklesworthstone/beads_bend) - Local-first issue tracker port, golden-tested against the original, still early.
- [bendc](https://github.com/Lulzx/bendc) - Self-hosting Bend 2 compiler targeting C, with a type checker, parallel CPU runtime, and Metal GPU backend.
- [bend2-lsp](https://github.com/don2e4/bend2-lsp) - Standalone language server: diagnostics, hover, go-to-definition, and formatting.
- [Giulio2002/bend-vscode](https://github.com/Giulio2002/bend-vscode) - VS Code highlighting, autocomplete, compiler diagnostics, and `.bend` file icons.
- [bend-idea](https://github.com/dearlordylord/bend-idea) - IntelliJ IDEA 2025.1+ plugin with completion, navigation, refactoring, formatting, proof workflows, and optional diagnostics from a separately configured Bend compiler; available on the JetBrains Marketplace.
- [bendler](https://github.com/lukaszsamson/bendler) - Call Bend from Elixir through a supervised CPU port or an experimental NIF; supports exactly Bend 2.0.36.
- [bend-frontend](https://github.com/ind-igo/bend-frontend) - Checks full Bend and exports a typed `Core.Program` for backends.
- [bend-evm](https://github.com/ind-igo/bend-evm) - EVM backend: contracts in Bend, certified IR, and Yul lowering.
- [FabianVegaA/tree-sitter-bend](https://github.com/FabianVegaA/tree-sitter-bend) - Tree-sitter grammar for Bend 2 syntax.
- [web3signer_bend](https://github.com/eserilev/web3signer_bend) - Web3Signer-compatible Ethereum consensus remote signer, with slashing-protection laws.
- [knot](https://github.com/MatheusBBarni/knot-node-tooling) - JavaScript package manager, TypeScript transformer, and bundler written in Bend 2. Published as `@matheusbbarni/knot`; test runner still planned.
- [jev-fabric](https://github.com/fabric-runtime/jev-fabric) - Native process orchestration with bounded logs and typed Jev decisions, preserving provider JSON, refusals, and provenance, with opt-in image references and long context; version 0.8.1 requires Bend 2.0.38 when building from source.
- [bend-ldd](https://github.com/nohzafk/bend-ldd) - Agent skill for law-driven Bend 2: state laws, falsify them, prove them, then mutate the core.
- [bend-falsify](https://github.com/nohzafk/bend-falsify) - Falsifies Bend 2 laws on literal instances and checks each proof against a mutant, with optional bounded parallel mutation checks.
- [bend-emit](https://github.com/nohzafk/bend-emit) - Compiles a pure Bend core to a typed ES module with named exports and TypeScript declarations; version 0.5.2 bundles Bend 2.0.41 source and requires Bun, but generated modules need neither Bend nor Bun at runtime; the generated JavaScript is not independently proved.
- [BendVerify](https://github.com/kingcharlezz/bendverify) - Proof-carrying compiler optimisation: a Lean-checked equivalence proof before any benchmark.
- [kbrianps/bend-vscode](https://github.com/kbrianps/bend-vscode) - VS Code highlighting, live diagnostics, hover, and formatting, with bend2-lsp bundled.
- [bendcheck](https://github.com/Yazington/bendcheck) - Property-based testing with generators, shrinking, and a `lawcheck` script for `LAWS.bend`. Library `import 0x738b30530890e825e0ab81092b94cbfc/check.bend`.
- [PedroVIOliv/bend-crater](https://github.com/PedroVIOliv/bend-crater) - Hub package type-checking matrix for Bend releases from 2.0.8 onward ([live matrix](https://pedrovioliv.github.io/bend-crater/)); records errors, timeouts, unsafe annotations, and missing dependencies, not runtime compatibility.
- [costamatheus97/bend-crater](https://github.com/costamatheus97/bend-crater) - Nightly Hub compatibility matrix for recent releases and upstream main, with checker timings and CPU/JS lane comparisons.
- [bend2-nvim](https://github.com/nuxyel/bend2-nvim) - Neovim completion, navigation, diagnostics, formatting, and a compiler-backed Proof Explorer.
- [IlyaGulya/bend2-zed](https://github.com/IlyaGulya/bend2-zed) - Zed development extension with Bend 2 highlighting and the Rust bend2-lsp-rs language server, pinned to v0.7.0 with import completion and indexed symbol auto-import.
- [ericfode/zed-bend2](https://github.com/ericfode/zed-bend2) - Zed development extension with Tree-sitter highlighting and a bundled compiler-backed language server.
- [ProofPack State](https://github.com/bkase/proofpack-state) - Read-only Git object reachability, missing-object, and retention queries with a proved set-algebra core; pins Bend 2.0.32, and a community rerun on 2.0.40 reported a duplicate `U32.popcount` declaration.
- [Bend verdict investigation](https://github.com/leo-guinan/bend-verdict-investigation) - Reproducible probes for Bend 2.0.32's checker and BendTT kernel, including a reported mismatch that the kernel rejects.
- [bend2-lsp-rs](https://github.com/IlyaGulya/bend2-lsp-rs) - Rust language server with navigation, completion, diagnostics, and formatting; version 0.7.1 supports multiple compiler diagnostics on verified Bend 2.0.37-2.0.40 builds across macOS, Linux, and Windows on x86_64 and ARM64, and 2.0.32-2.0.36 on Apple Silicon macOS. Windows enhanced checks need a native source build; other compiler builds use CLI diagnostics. Bend and optional bend-lint are installed separately.
- [Bend for Hermes](https://github.com/kvnloo/bend-native) - Hermes plugin for Bend proof verification with hashed receipts and offline replay; requires Bend 2.0.32+ and Lean 4.34.0.
- [lawcheck](https://github.com/bendlib/bendlib/tree/main/tools/lawcheck) - Finds and shrinks counterexamples to Bend laws, with mutation testing and optional checker/native comparison; tested on Bend 2.0.39.
- [eco-build](https://github.com/amage-si/eco-build) - Experimental cached, parallel native C build helper for the AMAGE ecosystem; supports official Bend 2.0.37.

- [bend-lint](https://github.com/MattCozendey/bend-lint) - Per-project checker-backed linter and formatter with Bend rules, editor overlays, and skipped-rule diagnostics; requires Bun 1.4.3 according to its README, and the 0.3.10 source pins Bend 2.0.41. Windows uses a Bend fork; `--fix` applies only proved fixes, while `--fix-dangerously` can change behaviour.

- [bend-tools](https://github.com/viridale/bend-tools) - Shell and Python helpers for emitted-C reference counts, per-law checks, proof diagnostics, and native benchmarks; pinned to Bend 2.0.36.
- [baton](https://github.com/Flip-Engineering/baton) - Command-line coordinator for native Claude Code, Codex, DeepSeek Harness, Muse, and OMP sessions, with agent teams, Git worktrees, and shared knowledge, written in Bend 2.
- [bend-python](https://github.com/lucaswiman/bend-python) - Experimental CPython extensions from Bend 2, with laws checked during the build; published on PyPI, tested on Linux x86_64, and pinned to Bend 2.0.28.
- [cha](https://github.com/mintktkr/cha) - Forge CLI for Gitea, Forgejo, and GitHub with issue, pull-request, and run commands, written in Bend 2 with proved laws; source builds require Bend 2.0.39.
- [bird](https://github.com/bangedorrunt/bird) - Command-line client for reading and posting to X, rewritten in Bend 2 with a pure law-proved core and shell/network effects at the edge.
- [reflex](https://github.com/monotykamary/reflex) - Mac menu-bar and phone companion for monitoring and routing terminal coding-agent sessions, with a Bend 2 routing core and proved safety laws; requires Apple Silicon and Bend 2.0.37.
- [bend-cad](https://github.com/Phylliida/bend-cad) - Experimental CAD sketch-solver design with Bend source for geometry and constraint solving, machine-checked with a `PROOF.bend` gate against a local Bend checkout.
- [helix-bend](https://github.com/davidawad/helix-bend) - Helix language entry, highlight queries, and install script for the pinned Bend 2 grammar; Helix has no plugin system, so it is configuration rather than a plugin.
- [bend.vim](https://github.com/davidawad/bend.vim) - Vim and Neovim plugin with a classic syntax layer and optional Tree-sitter highlighting built from the pinned `tree-sitter-bend2` grammar.
- [bend-cli](https://github.com/viridale/bend-cli) - Command-line interface library: one declaration yields help, typed argument decoding, shell completions, and man pages, with the behavior stated as Bend laws; on the hub as `import cli@0.3.0.0/cli.bend`, requires Bend 2.0.40+.
- [bend-ipp](https://github.com/davidawad/bend-ipp) - Pure IPP (RFC 8010/8011) codec over byte lists, tested against Bend 2.0.38; not published on the hub.
- [bend-iac](https://github.com/erayack/bend-iac) - Proof-oriented infrastructure-as-code planner for Cloudflare that returns an authorized, ordered plan or a blocked explanation, with three safety laws checked by `PROOF.bend`; uses a pinned Bend checkout.
- [bendbis](https://github.com/hhefesto/bendbis) - Experimental Bend-in-Bend compiler for a subset of Bend 2, with native C emission, parallel CPU execution, a CUDA lane, and published comparisons against Bend 2.0.40; it is not self-hosting, and templates, most effects, JavaScript, and full F64 arithmetic remain unsupported.

- [bend-cache](https://github.com/bendlang/bend/tree/v2.0.40/tools/bend-cache) - Official development-only proof cache for `--check-only` using Bun; run the uncached compiler and `--verdict` before submission or merge.
- [typed-sql](https://github.com/Cameron-Lyons/typed-sql) - Offline SQL schema checker, typed Bend function generator, and migration runner for SQLite and PostgreSQL, tested with Bend 2.0.40; supports a subset of SQL.
- [Wirequill](https://github.com/Cameron-Lyons/wirequill) - Native protoc plugin written in Bend for proto3 types, binary codecs, and all four gRPC call shapes; tested on Linux with Bend 2.0.40 and protoc 36.2, with cleartext HTTP/2 transport.

- [RustyBends](https://github.com/Josephur/RustyBends) - Cargo build helper that checks Bend 2 laws, locks and mutation-tests them, and emits a subset of pure functions and data types as Rust; the generated Rust is tested separately and kernel checking is configurable.

- [cata](https://github.com/hhefesto/cata) - Rule-based Haskell-to-Bend translation using GHC's typed syntax, with checker-gated output, a ledger of unsupported definitions, and example laws generated from GHC results; requires Nix and a companion checkout.
- [bendsidecar](https://github.com/Gwushor/bendsidecar) - Go library for running Bend 2 programs in separate processes, with cached or prebuilt binaries, timeouts, and file transport; experimental Unix support with Go 1.27 and Bend 2.0.40.
- [Bend syntax for TerminalCode](https://github.com/Tim-kieboom/trcode-plugin-bend-syntax) - Syntax highlighting plugin using a WebAssembly Tree-sitter grammar for Bend 2.0.36; requires TerminalCode 0.11.0 or newer.

- [bend2lean](https://github.com/alstrup/bend2lean) - Translates pure Bend definitions and proofs to Lean 4 for independent kernel checking; skips effectful and unsupported definitions, and was tested with Bend commit `0e2f38f7` and Lean 4.35.
- [bend-lint-rules](https://github.com/davidawad/bend-lint-rules) - Additional dead-definition, complexity, and call-graph lint rules for the upstream bend-lint, with fixtures and a Rust wrapper; pins Bend 2.0.38.
- [pubend](https://github.com/drawmeanelephant/pubend) - Markdown publication compiler with graph validation, link resolution, deterministic HTML output, and ordinary checker proofs on Bend 2.0.40; the separate kernel verdict is not green.

- [hvm5bis](https://github.com/hhefesto/hvm5bis) - HVM4 interaction-calculus interpreter ported to Bend 2.0.39, with differential tests and kernel-checked arithmetic laws; the full interaction semantics are tested rather than proved, and licensing of the port is unresolved.
- [mugen](https://github.com/hhefesto/mugen) - Terminal AI chat with a persistent binary summary tree, local tools and subagents, using Claude Code or API-backed providers; the Nix build pins upstream Bend 2 and targets Linux x86-64 and ARM64.

- [bend-fpga](https://github.com/pfrommerd/bend-fpga) - Experimental hardware DSL, Verilog compiler, and IEEE 1364 simulator in Bend, with a counter and LC4 testbeds; the end-to-end compiler correctness theorem is still open.

- [bend-vk8s](https://github.com/chenhunghan/bend-vk8s) - Kubernetes cluster runner and virtual-cluster syncer written in Bend, with microVM and Linux native modes, published conformance logs, and macOS and Linux builds.

- [canonical-bend](https://github.com/nicolas-abril/canonical-bend) - Quantity-aware proof and program hole filling with the Canonical type-inhabitation search engine, with optional language-model refinement via `--refine`; uses a pinned Bend 2 checkout and checks candidates with the ordinary checker, not an independent kernel verdict.

- [Blend](https://github.com/dmbarbour/blend) - Source-to-source compiler for static objects, inheritance, overrides, and family-specific laws in Bend 2; includes generated examples and a checker and kernel-verdict test gate, and currently installs from source.
- [The Git Inn](https://github.com/bazer/the-git-inn) - Experimental Linux CLI for sharing independent Git clones among developers and coding agents, with SQLite reservations, recovery and tested concurrency rules; source builds use Bend 2.0.41. Use disposable clones first.
- [bend-emit-cl](https://github.com/nohzafk/bend-emit-cl) - Compiles pure Bend definitions to Common Lisp for SBCL, with typed code generation, conformance tests, and native graphics demos; pins Bend 2.0.41. Bend proofs do not independently verify the generated Lisp.

- [bend2rattle](https://github.com/audreyt/bend2rattle) - Translates Bend 2 programs and laws for Rust and WebAssembly, with read-back checks, AnTT proofs, and optional mutation and cross-backend tests. Version 0.6.0 adds shared immutable WebAssembly values and parallel verification; pins Bend 2.0.41 and requires Bun 1.4.4+. Rattle machine-code verification is separate and was not run for 0.6.0.

- [bend-bridge](https://github.com/BryanCE/bend-bridge) - TypeScript-to-Bend type generator, proof and compilation pipeline, and typed JavaScript bindings with runtime boundary checks; requires Bend 2.0.40+ and TypeScript 7.1+, with source-built package tarballs and a payment-state example documented.

- [bend2blood](https://github.com/caiodomingues/bend2blood) - Experimental Bend-to-Blood source compiler with CPU parallelism, native effects and upstream test-suite comparisons; requires Bun and Blood 0.0.22, with GPU execution, windows and audio unsupported.
- [bend-wasm](https://github.com/r33drichards/bend-wasm) - Experimental browser compiler for a subset of Bend 2, generating WebAssembly and WebGPU from a shared traversal plan; requires Node.js 22.18+ and a pinned Bend 2.0.39 checkout, with bounded recursion and restricted language coverage.

## Packaging

Do not use nixpkgs `bend`. That package is Bend 1.

- [nicolas-abril/bend2-nix](https://github.com/nicolas-abril/bend2-nix) - Nix flake that builds Bend from pinned upstream source.
- [y0usaf/bend2-nix](https://github.com/y0usaf/bend2-nix) - Nix flake wrapping the official Bend 2.0.5 archive and Bun, with a script to update the pin; verified on x86_64 Linux.
- [ez](https://github.com/Emerging-Patterns/ez) - Project management for Bend, on the hub as `import ezx@1.15.0.0/main.bend`.
- [bend.nix](https://github.com/lukasl-dev/bend.nix) - Unofficial Nix flake tracking Bend 2 `main`, with NixOS and Home Manager modules, an overlay, and optional CUDA support.
- [Official Nix flake](https://github.com/bendlang/bend/blob/main/flake.nix) - Installs verified Bend release archives on Linux and macOS (`nix profile install github:bendlang/bend`).

## Learning

- [Guide](https://github.com/bendlang/bend/blob/main/guide/GUIDE.md) - Language guide, also printed by `bend guide`.
- [bend2-from-zero](https://github.com/nohzafk/bend2-from-zero) - From-scratch tutorial ([book](https://nohzafk.github.io/bend2-from-zero/)), including probes that are supposed to fail.
- [aprendendo-bend2](https://github.com/erickweil/aprendendo-bend2) - Short examples in Portuguese.
- [Bend, Explained](https://raunak-11.github.io/bend-explainer/) - Interactive beginner explainer of parallelism, laws, and proofs ([repo](https://github.com/raunak-11/bend-explainer)).
- [bend2.dev](https://bend2.dev/) - Independent reference with worked examples, proof and parallelism tutorials, and installation instructions pinned to Bend 2.0.41.
- [bend-math](https://github.com/lilalittle/bend-math) - Small executable example of symbolic differentiation and forward-mode automatic differentiation, with a machine-checked agreement proof.

- [Bend 2 pocket workshop](https://np.github.io/bend-workshop/) - Independent browser workshop with the checker, compiler, proof-hole goals, and proof tools in one page, including a phone interface ([repo](https://github.com/np/bend-workshop)); uses a pinned compiler checkout.

- [bend-tutorial](https://github.com/Ivo-Balbaert/Bend-Tutorial) - Hands-on tutorial with code samples and exercises for beginners coming from Python; the upstream README documents testing with Bend 2.0.40.
- [bend2-intro-with-life](https://github.com/Nasu726/bend2-intro-with-life) - Japanese beginner's book that teaches Bend 2 by building a Game of Life, with downloadable PDF and sample code.
- [bend2-spike](https://github.com/YSRKEN/bend2-spike) - Japanese Bend 2 verification notes: a small proved HTTP server, language probes, benchmark data, and slides covering Bend 2.0.34-2.0.36.
- [bend-pitfalls](https://github.com/rofrol/bend-pitfalls) - Single-file list of Bend 2 language and compiler pitfalls found in real projects, each entry tagged with the compiler version it was seen with.

- [Bend 2 proof workflow](https://builtwithbend.com/blog/bend-2-proof-workflow) - Worked example with positive and negative controls on Linux x86-64; the ordinary checker passed but the kernel verdict failed on Bend 2.0.39, whereas the 21 November retest passed both on Bend 2.0.40.

- [Bend 2 CPU parallelism](https://builtwithbend.com/blog/bend-2-cpu-parallelism) - Native range-sum exercise with deliberately incorrect partitions, checked on Bend 2.0.40 across requested CPU thread counts; not a performance benchmark.
- [Bend 2 file I/O](https://builtwithbend.com/blog/bend-2-file-io) - Native file creation, read-back, close, and failure-control walkthrough on Bend 2.0.40 for Linux x86-64.
- [Bendoom random table](https://builtwithbend.com/blog/bendoom-random-table) - Small source-reading exercise testing cursor wraparound and out-of-range lookups with stock Bend 2.0.26 on Linux x64; the native game uses a patched compiler.

- [Bend 2 HTTP server](https://builtwithbend.com/blog/bend-2-http-server) - Native socket-server and framework walkthrough with response checks on Linux x86-64, using Bend 2.0.39 for the official demo and 2.0.38 for Bendo; not a throughput or kernel-verification benchmark.
- [Bend 2 package imports](https://builtwithbend.com/blog/bend-2-package-imports) - Worked search, import, and result-checking exercise for a byte-to-hex function, tested with Bend 2.0.35 and 2.0.37 on Linux; not a survey of package compatibility.

- [Bend 2 editor tools](https://builtwithbend.com/blog/bend-2-editor-tools) - Source-reviewed comparison of editor extensions and standalone LSP, distinguishing installed and bundled compilers; October and November reviews, not a hands-on compatibility test.

- [aoc-bend-2026](https://github.com/JosePedroDias/aoc-bend-2026) - Advent of Code exercises with daily proof gates, a pure drawing library, and practical language notes and runnable examples; an ongoing learning project with AI-assisted solutions.
- [Project Elastica](https://github.com/larok00/project-elastica) - Early Project Euler solutions in Bend 2 with separate laws, proofs, and a shared repeatable CPU timing harness.

- [Bend 2 map lookup](https://builtwithbend.com/blog/bend-2-map-lookup) - Worked example distinguishing an absent map key from a stored zero with `Map.has` and `Map.get`, tested on Bend 2.0.40; the database comparison reviews the documented API, not persistence at runtime.
- [Bend 2 formal verification](https://builtwithbend.com/blog/bend-2-formal-verification) - Community audit of 17 proof entry files on Bend 2.0.40, comparing ordinary and kernel checks, reporting two failures, and explaining proof boundaries.
- [belajar-fv](https://github.com/algonacci/belajar-fv) - Indonesian tutorial using Bend laws and proofs as models for JavaScript conformance tests and deliberately introduced bugs, documented on Bend 2.0.40.

- [Holy Trinity Testing](https://github.com/Eris-Margeta/holy-trinity-testing) - Formal-methods tutorial and CLI combining TLA+, Lean 4, and Bend 2; its WAL replay example uses Bend 2.0.40, concrete crash scenarios, a prediction table checked against Python tests, and a deliberately broken model. Uses the ordinary checker, not a kernel verdict.

- [Bend 2 from JavaScript](https://builtwithbend.com/blog/bend-2-javascript) - Tested ES-module and browser-bundling examples on Bend 2.0.40 and Node.js 24.22.1, covering host value conversion, in-place arrays, and recursion limits; module export behavior changed in 2.0.41.

- [Porting to Bend 2](https://builtwithbend.com/blog/bend-1-vs-bend-2) - Tested migration walkthrough for a parallel sum on Bend 2.0.41, covering typed definitions, termination, integer overflow, and insufficient recursion fuel; Linux x86-64 results, not a speed benchmark.

- [Bend 2 at the SF Lean Meetup](https://www.infoq.com/news/2026/12/bend-formal-autoresearch-loops/) - InfoQ's 27 December 2026 report on CPU and GPU execution, law-driven AI coding, and the distinction between the everyday checker and the verified Lean kernel.

## Demos

### Official demos

- [Winning Is Impossible](https://github.com/bendlang/bend/tree/main/demos/app_win_is_bug_2d) - 2D game plus a proof the player cannot win.
- [Slash Boss](https://github.com/bendlang/bend/tree/main/demos/app_slash_boss_3d) - 3D boss-fight demo.
- [Rollback netcode](https://github.com/bendlang/bend/tree/main/demos/io_rollback_netcode) - Deterministic multiplayer networking example.

### Community demos

- [bend-vmm](https://github.com/chenhunghan/bend-vmm) - ARM64 virtual machine monitor with Bend device models and a C host layer for Hypervisor.framework and KVM; building requires Bend 2.0.40 and macOS Apple Silicon or Linux ARM64.
- [metal-bending](https://github.com/AdrielSantana/metal-bending) - Verified examples and CPU vs Metal measurements on Apple Silicon.
- [bend2-tar-demo](https://github.com/nicolas-abril/bend2-tar-demo) - Tape archive and gzip CLI with a byte-identical C twin.
- [bend2-svg-demo](https://github.com/nicolas-abril/bend2-svg-demo) - SVG viewer, renderer, and editor for native and web.
- [bend2-bendquest-demo](https://github.com/nicolas-abril/bend2-bendquest-demo) - Cooperative multiplayer RPG with a Bend server and client.
- [qmdb-bend2](https://github.com/patrick-ogrady/qmdb-bend2) - Membership-proof checker for the QMDB authenticated database.
- [portal-bend](https://github.com/danielhe4rt/portal-bend) - Raycaster with shootable portals, momentum, and a visible body crossing.
- [raytracing-bend2](https://github.com/aguspiza/raytracing-bend2) - Ray tracing in a weekend, ported from Nim, with parallel lets.
- [bend-night-train](https://github.com/kvcop/bend-night-train) - WebGL night-train scene rewritten as a Bend tile rasteriser.
- [bendoom](https://github.com/eliesgalvira/bendoom) - Playable Doom shareware episode with bundled assets, native releases, a browser build, and a Nix flake; Freedoom support beyond the first episode is incomplete.
- [crud-api-bend](https://github.com/patote85/crud-api-bend) - In-process HTTP CRUD API with a file-backed store.
- [bend-playground](https://github.com/krymancer/bend-playground) - Interactive Bend 2 simulations and browser essays covering ray tracing, physics, neural networks, neuroevolution, and reinforcement learning.
- [bend-2-mandelbrot](https://github.com/tomc98/bend-2-mandelbrot) - Mandelbrot explorer on Apple Silicon with Metal and deep zoom.
- [bend-voxel](https://github.com/aivv73/bend-voxel) - Editable voxel sculpture scene with native CPU/GPU rendering, material-aware carving, and an additional Vulkan renderer; requires Bend 2.0.39, with X11 headers on Linux.
- [bend2craft](https://github.com/lennix1337/bend2craft) - Minecraft-inspired voxel sandbox with shared Bend rules, a WebGL browser client, and a native CPU-rendered client.
- [birc](https://github.com/zw3rk/birc) - Terminal IRC client written in Bend 2, with TLS, IRCv3 history, tabs, and inline media.
- [Eldergrove Faire](https://github.com/RedLynx101/eldergrove-faire) - RollerCoaster Tycoon-style park sim with sixteen machine-checked laws.
- [bend-voxel-bench](https://github.com/OkeyAmy/bend-voxel-bench) - Luanti terrain ported to Bend, with a CPU voxel world and a live race against C++.
- [BendJVM](https://github.com/MatheusBBarni/bendJVM) - Java 8 class-file interpreter in Bend, with bounded reflection, annotations, and interface proxies, differentially tested against `java`.
- [bend-craft](https://github.com/costamatheus97/bend-craft) - Fixed-point voxel game with generated terrain and first-person interaction. GPU measurements use an experimental CUDA-over-HIP compiler fork.
- [Peggie Bend Lab](https://github.com/absolukie/peggie-bend-lab) - Procedural peg-board generator with a proof that every requested cell produces exactly one target peg.
- [Rift Chess Bend 2 preview](https://github.com/HaileyStorm/rift-chess-bend2) - Browser preview of a Bend-rendered chess experiment; source and proofs remain in the main Rift Chess repository.
- [Bendcraft](https://github.com/AdrielSantana/bendcraft) - Walkable voxel world with weather, flowing water, and proofs; currently needs its dedicated Bend compiler branch for the documented performance and features.
- [Three Bodies](https://github.com/AdrielSantana/three-bodies) - Interactive gravitational simulation with software binary64 physics, GPU rendering, and a checker-verified theorem for a fixed figure-8 integration run; requires Bend 2.0.34+.
- [kbrianps/bendoom](https://github.com/kbrianps/bendoom) - Doom and Doom II with menus, saves, OPL and General MIDI music, and PWADs, whose demos play tic for tic as in Chocolate Doom; native build, or in the browser at [kbrianps.com/bendoom](https://kbrianps.com/bendoom/); tested with Bend 2.0.36.
- [bocht](https://github.com/ckluis/bocht) - Native HTTP backend with auth, WAL storage, REST, and MCP; current source targets Bend 2.0.35.
- [shellOS](https://github.com/ckluis/shellOS) - Desktop shell with rendering and UI state in Bend and native effects; documented macOS arm64 build uses Bend 2.0.35.

- [llama.bend](https://github.com/nuxyel/llama.bend) - SmolLM2 inference (135M, 360M, 1.7B) with shape-typed weights and cache laws, read from the downloaded `model.safetensors` and tested against Transformers, on the CPU and the GPU; on the hub as `import bend-ml-llama@0.3.0.0/main.bend`; requires Bend 2.0.40.
- [rubend](https://github.com/yuzyayvri/rubend) - 3×3 Rubik's cube solver written in Bend 2 with proved cube rules and pruning-table generators, plus a Three.js workbench; requires Nix and Bend 2.0.37.
- [bendSVM](https://github.com/CrocSwap/bendSVM) - Bounded Bend 2 to Solana SBF compiler and SDK with six applications, including batch settlement and paged queues, and source-law and SMT refinement checks; the deployed binary is not formally verified. Requires a pinned Bend checkout and platform-tools; the [8 December external-alpha run](https://github.com/CrocSwap/bendSVM/actions/runs/48167910565) failed.

- [framebender](https://github.com/luiscleto/framebender) - VCF variant normalizer with machine-checked laws and comparisons against bcftools; requires Bend 2.0.40+, clang, libdeflate, and samtools.
- [episteme](https://github.com/Emerging-Patterns/episteme) - Local retrieval over books, chats, and Git history, returning cited source paragraphs selected by reader models; its MCP server has no built-in authorization, and the default reader needs a CUDA GPU.
- [Bend Agent Studio](https://github.com/jaykobdetar/bend-agent-studio) - Local browser studio for reproducible reinforcement-learning experiments, episode replay, and learner comparisons; training requires Bend 2.0.40 and Node.js 24+.
- [wordle-bend](https://github.com/rbmr/wordle-bend) - Exact Wordle-style decision-tree solver with eight machine-checked laws, a CLI, and benchmarks; requires Bend 2.0.40 and Clang 19+, and search is exponential.

- [Ember: Bend Grounds](https://github.com/apodgaiko/bend-grounds-demo) - Local four-player autobattler with a Bend 2 engine, bots, native HTTP server, browser UI, and agent API; uses a pinned upstream compiler checkout and a macOS development baseline.
- [bend-freecell](https://github.com/JosePedroDias/bend-freecell) - Freecell rules, terminal game, parallel beam-search solver, and HTTP server in Bend 2, with finite deal laws and a Python reference; beam search is not a completeness proof.

- [cl-cordis](https://github.com/nohzafk/cl-cordis) - SBCL component framework with Bend 2.0.40 decision cores for activation, dependency changes, and reversible effect ledgers; the emitted Lisp runs without Bend and proofs cover the decision cores, not all host effects.

- [sudoku-engine-bend](https://github.com/sh4869221b/sudoku-engine-bend) - Sudoku solver, generator, difficulty rater, and CLI with source proofs, independent tests, and a checksum-locked Linux x86-64 toolchain using Bend 2.0.40.
- [bend2-life](https://github.com/dicenull/bend2-life) - Conway's Game of Life with a proved bit-packed transition core, standalone browser demo, and native macOS application; uses Bend 2.0.40.
- [maze-generator-bend](https://github.com/hop-/maze-generator-bend) - Five maze-generation algorithms with parallel variants, a 304-case test matrix, proof-checking targets, and documented Zig timing comparisons; requires Bend 2.0.40.

- [Terrarium](https://github.com/antomanc/terrarium) - Voxel wallpapers generated from GitHub activity, with shared Bend scene logic for native and browser rendering and checked discrete lighting laws; geometry, colours, and the separate kernel verdict are not covered.

- [Gaudium](https://github.com/Josephur/Gaudium) - Experimental Intel Gaudi 2 inference engine with a Rust host and a Bend 2 decision core for resource accounting and request routing; proofs cover the core, not the device kernels.

- [Proven Mobile Core](https://github.com/eliesgalvira/proven-mobile-core) - Experimental 5G AMF and SMF decision core in Bend with laws for codecs and session state, a Rust network edge, and a NixOS VM test harness; pins Bend 2.0.39 on Linux x86-64. Cryptographic correctness and host effects are not proved, and the author warns that the code has not been human-reviewed.

- [The Rules](https://github.com/James-AdaptIntel/proved-rules) - Executable models of ten selected UK, EU, and financial regulatory rules, with Bend 2.0.41 laws, kernel checks, mutation tests, and JavaScript modules; proofs cover the encoded models, not the correctness of their legal interpretations.

- [blood-bend](https://github.com/davidghatley/blood-bend) - Parallel two-pair ledger demo on Bend 2.0.41 with conservation and empty-source laws, native execution, and a Python runner that rejects a deliberately incorrect transfer using the ordinary checker; the Blood-language host integration is planned.

- [snake-game-bend](https://github.com/davisantx/snake-game-bend) - Native Linux Snake game with classic and wraparound walls, parallel quadtree rendering and sixteen source laws for input, movement and scoring; uses Bend 2.0.41 and X11.

## Benchmarks

- [Official benchmarks](https://github.com/bendlang/bend/tree/main/bench) - Compiler, proof-checker, CPU, and GPU workloads used for Bend's published charts, including a parallel histogram benchmark with C, TypeScript, and Lean comparisons.
- [bend-bench](https://github.com/wakamex/bend-bench) - Independent CPU/OpenMP and GPU/CUDA comparisons, with reproducible output checks and separate startup and workload measurements. Non-ML results measure Bend 2.0.3, with a separate 2.0.26 comparison; newer ML comparisons against PyTorch use pinned upstream main.
- [eco-bench](https://github.com/amage-si/eco-bench) - Reproducible AMAGE Eco and GPUI comparisons with raw logs and methodology; measured on Bend 2.0.35 with X11/XWayland, without native Wayland results.

- [Bend checker eval](https://github.com/bendlang/checker-eval) - Official 20-task experiment comparing Claude Opus 5.5 with and without checker feedback, with per-task records and a kernel-verdict acceptance gate.
- [FlashProve verifier](https://github.com/AbdelStark/flashprove-bend-verifier) - CPU verifier for FlashProve inference proofs with paired Lean and Bend benchmarks and public fixtures; upstream reports kernel rechecking of the standalone verifier and proofs of selected arithmetic and decoding laws on Bend 2.0.40, not a general proof of equivalence to Lean acceptance.

- [bend-groth16](https://github.com/0xAndoroid/bend-groth16/tree/main/bend2) - BN254 Groth16 prover in Bend 2.0.5 with arkworks reference checks and CPU, Metal, and CUDA measurements; the [published comparisons](https://github.com/0xAndoroid/bend-groth16/blob/main/docs/benchmarks.md) report substantial end-to-end performance deficits against established provers.
- [bend-isg](https://github.com/mhanii/bend-isg) - Experimental symbolic-planning workloads comparing Bend, Python, C, and OpenMP with matching outputs; published CPU measurements use four virtual CPUs, and GPU timings are not yet available. No license file is provided.

- [MetalBend](https://github.com/nuxyel/metalbend) - Seventeen ML workloads, including convolution training, with bitwise output oracles, handwritten C comparisons, compiler-release regression bisection, and published CPU/CUDA measurements; CI checks outputs rather than GPU performance, and the convolution oracle does not cover its discarded input gradient.

- [bend-lab](https://github.com/adeerkhan/bend-lab) - Machine-learning experiment corpus using Bend and BendTorch, with diffusion, flow matching, and transformer comparisons against reference implementations; the documented compiler is Bend 2.0.38 and not every experiment has full parity coverage.

- [proof-carrying-media-bench](https://github.com/Amarel-Taylor-Scott/proof-carrying-media-bench) - Procedural video and audio comparison with recorded render and verification timings from 25 December 2026; seven Bend laws passed the ordinary checker, but the separate kernel verdict failed because the installed Lean version was incompatible. The implementations differ in visual output.

## Papers

- [BendTT](https://github.com/bendlang/bend/blob/main/paper/BendTT.pdf) - Affine dependent type theory.
- [BendRT](https://github.com/bendlang/bend/blob/main/paper/BendRT.pdf) - Parallel runtime for CPUs and GPUs.
- [bendtt.lean](https://github.com/bendlang/bend/blob/main/bend2/bendtt.lean) - BendTT kernel and its proofs in Lean, used to recheck proofs with `bend PROOF.bend --verdict`.

- [Características Funcionais na Verificação de Propriedades em Bend 2](https://github.com/Mateus-Gabardo/bend2-verification) - Portuguese academic case study of an inventory-reservation regression missed by five unit tests but caught by two general laws; [implementation and logs](https://github.com/Mateus-Gabardo/bend2-verification-impl) use Bend 2.0.40.

- [BendEDA](https://github.com/JoeyHammoth/bendEDA) - Research harness for comparing agent-written RTL verification with locked specifications and Bend 2 models; trace conformance works, but the study is in its bootstrap phase and has no final comparative results.

- [Quarter Prime Certificate](https://github.com/Jaredcastorena/quarter-prime-certificate) - Computer-assisted next-prime separation certificate with independent Python and JavaScript reproductions and eight kernel-checked laws on Bend 2.0.38; the full analytic argument is not a Bend kernel proof.
- [Learn formal verification: TLA+ and Bend 2](https://github.com/derangga/learn-fv) - Comparative study of idempotent payments and stock reservation with Bend 2.0.40 proofs, bounded TLC model checks, and Go conformance tests.

## Community

- [Discord](https://discord.bend-lang.com) - Official chat.
- [X](https://x.com/bendlang) - Official account.
- [Reddit](https://www.reddit.com/r/bendlang/) - Official subreddit.
- [Issues](https://github.com/bendlang/bend/issues) - Bug reports and language discussion.
- [Built with Bend](https://builtwithbend.com) - Independent project directory with source links ([repo](https://github.com/LVTD-LLC/built-with-bend)); check each project's Bend version because historical Bend 1 examples also appear.

## Related

- [Bend 1](https://github.com/HigherOrderCO/Bend1) - Previous language (HVM2). Programs do not carry over.
- [awesome-bend (archived)](https://github.com/naoeosavio/awesome-bend) - Tools and editor plugins for Bend 1.

## Contributing

Contributions welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).
