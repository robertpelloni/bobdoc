# bobdoc

**bobdoc — the text / documents category library** of the b[lib] family.

Status: **STAGING (2026-12-18)** — repository created and reference submodules
pinned under Robert's Dec 18, 2026 direction. No combining work has been
done; it follows the stabilization gate (library/tooling/language first).

One category library per domain, each combining that category's major
libraries as pinned reference submodules — these become "the libs for the
other software eventually": the standard library layer the rest of the stack
(btk/bobui, blang, bobwm, bobos) builds on. Registry:
`~/workspace/explorer-os-split/SPLIT-REGISTRY.md`, §8. Build instructions:
[BUILDER-PROMPT.md](BUILDER-PROMPT.md).

## Reference submodules (`libs/`)

| Path | Source | Pin |
|---|---|---|
| libs/pandoc | jgm/pandoc | 03adb596d015ea4a1878815e3514eaec7b727d1b |
| libs/cmark | github/cmark | 7fe8904ee31fa24b772ae565c4908b1394850de6 |
| libs/mupdf | ArtifexSoftware/mupdf | 205341086ef07f9ae030fa66e1d79fdd130049b4 |
| libs/poppler | https://gitlab.freedesktop.org/poppler/poppler.git | fc2bd44a8e03aa7b72f574b74d50d89f83c6fc39 |
| libs/icu | unicode-org/icu | 3c0552eff408975ece08742a11899ff8970d12f1 |
| libs/libxml2 | GNOME/libxml2 | 3acad2a5e40c0aad4ba66d5233424e0916d74460 |

poppler has no GitHub home; pinned at its canonical freedesktop GitLab.
