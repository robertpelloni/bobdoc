# bobdoc

**BDK category library — text / documents.** One category library per domain: the domain's major libraries, held as pinned reference submodules, to be combined into a unified library under the BDK program.

## Status — Dec 29, 2026

**Staging: COMPLETE** (Dec 18, 2026). This repository is a pinned reference collection — the domain's major libraries held as git submodules at live-verified pins (table below). Combining them into a unified library is the long-term BDK program; no combining work has been run.

**Build state: PARKED by Robert's standing ruling.** The BDK build is parked — the pinned-submodule structure is intact and held for the build when Robert authorizes it. Parked is not abandoned, and nothing in this repository is under active development.

**Program:** BDK (Bob Development Kit), the library family of United Beats Technology Company (United Beats LLC). In the boblibs architecture spec (Dec 22, 2026), this collection is a Stratum-1 reference shelf. Program record: the BDK split registry, held by the BDK hub lane.

## Scope

Text and document processing: markup, PDF, Unicode (ICU lives here and is cross-referenced from bobtext).

## Reference submodules (6)

| Path | Source | Pin |
|---|---|---|
| libs/cmark | https://github.com/github/cmark.git | 7fe8904ee31fa24b772ae565c4908b1394850de6 |
| libs/icu | https://github.com/unicode-org/icu.git | 3c0552eff408975ece08742a11899ff8970d12f1 |
| libs/libxml2 | https://github.com/GNOME/libxml2.git | 3acad2a5e40c0aad4ba66d5233424e0916d74460 |
| libs/mupdf | https://github.com/ArtifexSoftware/mupdf.git | 205341086ef07f9ae030fa66e1d79fdd130049b4 |
| libs/pandoc | https://github.com/jgm/pandoc.git | 03adb596d015ea4a1878815e3514eaec7b727d1b |
| libs/poppler | https://gitlab.freedesktop.org/poppler/poppler.git | fc2bd44a8e03aa7b72f574b74d50d89f83c6fc39 |

Pins were live-verified at staging (Dec 18, 2026) and are read back from this repository's live tree for this rewrite. A pin is the version: a bump is a pin change, verified the same way.

## Build instructions

See [BUILDER-PROMPT.md](BUILDER-PROMPT.md). No build has been run; the parked state above governs.

## License

No LICENSE file in this repository as of Dec 29, 2026. Each pinned upstream carries its own license in its own tree; any combination built from this shelf inherits the strictest license among its members.
