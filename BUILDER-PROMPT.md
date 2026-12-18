# bobdoc Builder Prompt

> **Provenance — read first.** Robert (Dec 18, 2026) directed that this
> program's builder prompts follow the **bob prompt #1** pattern, same as
> btk's. That canonical text was searched for on Dec 18, 2026 — workspace
> files, saved memory and past conversations, and GitHub code search across
> robertpelloni's repositories — and **was not located**. It is NOT
> reproduced, paraphrased, or substituted here. The slot below stays
> reserved for it, exactly as in the btk builder prompt.

## BASE PROMPT SLOT — BOB PROMPT #1

[NOT LOCATED as of 2026-12-18 — awaiting Robert's canonical text. Do not
improvise a substitute and call it bob prompt #1.]

## Project build instructions (Robert, Dec 18, 2026)

You are building **bobdoc** — the text / documents category library of the b[lib]
family, under the same pattern as blib and btk.

1. **Combine the category.** Take each library under `libs/` as reference,
   extract what is best in it, unify overlapping ideas into one
   implementation per idea, and bring the result into the family under the
   family naming — the improve/mix/rename treatment Robert gave his own
   toolkit line.
2. **Port to the major languages, simultaneously** — C, C++, Rust, Go, C#,
   Java, TypeScript, Python — one language-neutral core contract,
   per-language shells, and a parity matrix kept current in the same
   commits as the code. blang is the language layer this work targets.
3. **These are the libs for the other software eventually.** bobdoc is part
   of the standard library layer the whole stack builds on: generic first,
   standalone, reusable, minimal-assumption — never shaped around a single
   consumer.
4. **Licences are load-bearing.** Record provenance per component: source
   library, pin, licence, and what was taken (idea, behaviour, or code
   where permitted). Absorption never means licence-stripping.
5. **Honesty of state; working rhythm** — the same rules as the btk builder
   prompt: verified facts distinct from claims, tests asserting real
   behaviour, commit and push when automated checks pass, stop and report
   on any failure.
6. **Stabilization gate.** Combining work in this repo follows the gate
   Robert set Dec 18: library/tooling (btk/blib) and language (blang)
   stabilize first.

---

## Build instructions — added Dec 18, 2026 (documentation only; no build run)
## Toolchain
CMake for cmark, libxml2, and poppler; ICU builds with its configure/CMake flows; MuPDF is a plain Makefile (needs the X11/font dev packages for its full build); pandoc is Haskell — Cabal or Stack with a provisioned GHC, and is the long pole.

## Build order (against the pinned references)
1. `libs/cmark` (CMake). 2. `libs/libxml2`. 3. `libs/icu` (ICU4C). 4. `libs/mupdf` (`make build=release`). 5. `libs/poppler` (CMake, against system FreeType/fontconfig — rendering engines live in bobgfx). 6. `libs/pandoc` last (Cabal: `cabal build`; it consumes cmark-class parsing behaviour for comparison).

## Entry points
Per library in-tree defaults as above; pandoc via Cabal/Stack only — never a hand-rolled GHC invocation.

## Verification a builder runs first
1. Pin audit against .gitmodules and registry §8. 2. Each library's own tests green (cmark's spec suite, libxml2's suite, ICU's intltest, poppler's render tests). 3. Golden documents: a fixed Markdown + XML + PDF corpus rendered/parsed by every applicable tool, outputs diffed against stored goldens.

**Standing constraints on any future build:** the pinned references are
read-only inputs — never edit inside a submodule; all combined code lands in
this repo's own tree. Licences are load-bearing: record provenance per
component before absorbing anything. Any failure stops and is reported;
nothing is claimed built on the strength of a command merely having run —
verification output is the evidence.
