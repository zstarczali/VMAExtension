# Changelog

All notable changes to the VMA extension are listed here.

## [0.1.6] — 2026-12-19

*VMA 2.6 – 2.7.0*: `.vas` projects, `.turbo_check` and UPIC pictures.

### Added
- **`.vas` projects, read-only**: *VMA: Open .vas Project as VMA Source* (editor title button on a `.vas`
  file, Explorer context menu, Command Palette) opens a C64 Visual Assembler project as VMA source with
  highlighting, outline and folding. The source is the project's `expertText` when it has one, else its `program`
  blocks converted one line each, in order (`GROUP` / `ENDGROUP` as `.region` / `.endregion`). The view refreshes
  when the `.vas` changes; the build commands refuse it (it is not a file on disk).
- The UPIC macros of VMA 2.7: `.upic_load "picture.upic"` (a directive with a picture file), `.upic_palette`,
  `.upic_init [shift]` and `.upic_show` (library macros) are highlighted, have snippets (`upic` inserts a whole
  program) and are read from `.vas` projects.
- `.turbo_check` (VMA 2.6) is highlighted and has a snippet.

## [0.1.5] — 2026-11-13

*VMA 2.3.0*: local labels named with their global label.

### Added
- **Go to Definition** on `Second.lp` (a local label named with its global label, which VMA 2.3 also takes as an
  absolute operand: `JMP Second.lp`, `LDA Second.lp+1,X`): on the local part it jumps to `Second`'s `.lp`, on
  the global part to `Second`.
- README: status badges (Marketplace, GitHub, the `vma` compiler).

## [0.1.4] — 2026-11-09

### Added
- The Ultimate 64 palette macros of VMA 2.2: `.u64_palette "file.vpl"` (a directive with a palette file),
  `.u64_palette_color index, $RRGGBB` and `.u64_palette_reset` (library macros) are highlighted and have snippets.
- `vma.searchDirs` also serves the palette file of `.u64_palette`.

## [0.1.3] — 2026-11-09

### Fixed
- The Marketplace package now carries this changelog (0.1.2 was uploaded without it).
- README: a *Getting started* section for the Marketplace install replaces the local `.vsix` instructions,
  which moved to *Building from source*.

## [0.1.2] — 2026-11-09

### Added
- **Folding**: `.region name … .endregion` and `; region` / `; endregion` (or `//`) comments fold as regions,
  so *Fold All Regions* (`Ctrl+K Ctrl+8`) and *Unfold All Regions* work on them; regions can be nested.
- `.macro … .endm`, `.if … .else … .endif` (each branch on its own), `.loop … .next`, `.for … .endf`,
  `.while … .endw`, `.repeat … .until` and `{ … }` blocks (Kick-style macros and scopes) fold too.
- A global label folds up to the next label of the same block; runs of full-line comments fold as comments.

## [0.1.1] — 2026-10-31

### Changed
- `vma.defaultOutputDir`, `vma.searchDirs` and `vma.d64AddFiles` are resolved to absolute paths: relative values
  are taken against the source's workspace folder (or the source's folder without a workspace), and
  `${workspaceFolder}` still works. The background build and the terminal command now agree whatever the
  current directory is.

### Fixed
- The output directory is created before a build when it does not exist (the compiler does not create folders).

## [0.1.0] — 2026-10-30

First release, modelled on the Ultimate Basic extension.

### Added
- Language `vma` for `.vma` and `.asm` files.
- **Syntax highlighting**: 6502 instructions, NMOS illegal opcodes and their aliases, long branches (`LBNE` …),
  `.abs` / `.zp` suffixes, labels (`name:`, local `.name:`, anonymous `-` / `+`, `@name`, `:macroLabel`),
  `* =` / `.pc =`, every directive and library macro, `{param}` placeholders, `$` / `%` / decimal / `'A'`
  numbers, `;` and `//` comments.
- **Snippets** for every directive and library macro, plus `program`, `irq`, `mainloop`, `clearloop`,
  `rasterwait`, `scope`, `.macrok` and more.
- **Formatter** (*Format Document* and *VMA: Format Document*): labels at block level, code indented, nested
  `.macro` / `.if` / `.loop` / `.for` / `.while` / `.repeat` / `.region` and `{ }` blocks.
- **Outline and Go to Definition** for labels, `.const` / `.label`, `.var`, `.macro`, `.region`, `.define` and
  `:macroLabel` names.
- **Build commands**: `.prg`, D64 disk image, Magic Desk `.crt`, debug symbols (`.sym` / `.vs` / `.dbg`),
  Exomizer — each with a *Run in VICE* variant; the debug run loads the `.vs` labels into the VICE monitor
  (`-moncommands`), a `.crt` is attached as a cartridge.
- **Tasks** (`Ctrl+Shift+B`) and the `$vma` problem matcher for the `FILE:LINE: message` errors of `vma`.
- Settings: `vma.compilerPath`, `vma.vicePath`, `vma.viceArgs`, `vma.defaultOutputDir`, `vma.searchDirs`,
  `vma.basicStub`, `vma.d64AddFiles`, `vma.diskName`, `vma.crtName`, `vma.exomizerPath`, `vma.exomizerMode`,
  `vma.exomizerSuffix`.

[0.1.3]: https://github.com/zstarczali/VMAExtension/compare/e126b5a...development
[0.1.2]: https://github.com/zstarczali/VMAExtension/compare/ede4b0b...e126b5a
[0.1.1]: https://github.com/zstarczali/VMAExtension/compare/56eb356...ede4b0b
[0.1.0]: https://github.com/zstarczali/VMAExtension/commit/56eb356
