# Changelog

All notable changes to this repository. Dates are `YYYY-MM-DD`.

This file is not translated: it is a historical record that grows with each version, and
translating it would mean two histories that drift apart.

## [1.2.1] — 2026-12-30

The package this recipe makes has now played a party on an Xbox Series X too, with the four players set to COM, and it goes well. The recipe, the patches
and the package are the same as in 1.2.0.

### Changed

- `README.md` and `docs/HOW-IT-WORKS.md` have what was measured and tried there with this package. Until now part of it came from the package of version
  1.1.0.

### Still the same

- Nobody has played it with a controller yet.

## [1.2.0] — 2026-12-30

**The game goes from v0.2.3 to v0.2.6.** The guide was followed again from an empty folder, and the package that came out was tested again on an Xbox
Series S, and in part on an Xbox Series X,
before this version went out.

### Changed

- **A part of a character no longer flickers for an instant** with the smooth motion the game comes with, and when the turn changes the curtain closes
  over the map too, and not only over the spaces and the characters.
- **The keyboard's keys are in Controls**, next to the controller's. They could not be changed before.

### Fixed

- `docs/HOW-IT-WORKS.md` did not name `controls.json` among the files the game leaves on the console.

### Still the same

- The antialiasing's fix, the four scripts and the patches: they went into the new version without a change.
- Nobody has played it with a controller yet.

## [1.1.0] — 2026-12-30

**The recipe, made again: the one before could not be followed.** It asked for a `uwp/` project that this repository described but did not carry. Now
everything is either here or is fetched at a fixed commit, and the guide was followed from an empty folder to the package, and the package on the
console, before this version went out.

### Fixed

- **Specks and dashes at the seams, with the antialiasing on**, which is how the game comes. On the console the renderer was asking for a point of
  each pixel that the hardware does not look at. In the opening, the loose dots in each photo go from 384 to 47, about as many as with no antialiasing
  (`docs/HOW-IT-WORKS.md`, "The antialiasing").
- **The game's own patches for its libraries now go in.** The recipe used to mark them as applied without applying them.

### Changed

- **Four scripts, one after another:** `preparar.ps1`, `roms.ps1`, `compilar.ps1` and `empaquetar.ps1`. They leave a log of every step and stop at the
  first one that fails, saying which.
- **MSYS2 and LLVM 19 are no longer needed.** The part that goes in the N64's own code is compiled with the clang inside Zig, which the first script
  fetches.
- The changes to the game and its libraries are five patches in `patches/`, with what each one does written at the top. The tools that used to make
  them on the fly are gone: `parche_uwp_build.py`, `parche_data_path.py`, `resolver_conflictos.py` and `sellar.cmake`.
- The console's side of the program is here too: `src/main.cpp` and `package/Package.appxmanifest`.
- All the documentation is written again, in both languages, with two new pages: `docs/DEPENDENCIES.md` and `docs/ASSETS.md`.
- `LICENSE` says what it covers now that `patches/` carries lines of other people's work, and has the MIT notices of RT64 and plume. It said that none
  of Daniel Worley's changes were here.

### Added

- **Tried on an Xbox Series S**, for the first time: it runs as it does on the Series X (`docs/HOW-IT-WORKS.md`, "How it runs").
- The package comes out with your certificate and with pictures of its own, drawn by the recipe; `docs/ASSETS.md` says how to put yours.
- A seed package, for when the console says there is no room (`docs/INSTALL.md`).
- The game leaves on the console what it did when it started, how many frames per second it ran at and any crash, in files the portal shows.

### Still the same

- The game is v0.2.3. Its authors have gone on since then; this recipe stays with the version it was made with.
- Nobody has played it with a controller yet.

## [1.0.3] — 2026-11-03

### Changed

- **Passages that introduced a fact as "the same as in the other port" now state the fact.** They
  named no repository, so there was nothing for the reader to go and look up, and the fact itself
  went unsaid. The docstring of `tools/parche_uwp_build.py` credited worleydl's UWP forks — which it
  should — and a port of ours, which the reader cannot look up.

  Still said, because the reader can act on it: everything that is **not** ours — the upstream
  project, the third-party forks, the files taken under their own license — and the sentences that
  place this port among others without naming any, which stand on their own.

## [1.0.2] — 2026-11-03

### Changed

- **This repository no longer explains itself by pointing at other repositories of this
  catalogue.** Comments and documentation introduced a decision, a trap or a default as "the same
  as in such-and-such other port of ours" — which asked anyone who came here for this game to go
  and read about a different one first. Each of those comparisons carried a fact that reads better
  stated outright, so that is what is written now.

  What is still cited is everything that is **not** ours: the upstream project, the third-party
  forks the recipe is built on, and the files taken from them under their own license.

## [1.0.1] — 2026-11-02

**A gap in the recipe, found by following it on a game it was not written for.** Taking
`n64hub/rush-2049-recomp` to the same console with these tools, everything applied — the same four
conflicts, resolved by the same script — and then the appx refused to link:

```text
main.obj : error LNK2019: unresolved external symbol recompui_uwp_data_path
```

### Added

- **`tools/parche_data_path.py`.** It defines `recompui_uwp_data_path` in RecompFrontend and makes
  `get_app_folder_path` return it before looking at `portable.txt`. That change is **in none of
  worleydl's patches** — it is this recipe's own, and until now it had travelled by copying
  already-patched files rather than as a tool. Anyone starting from a clean checkout would have hit
  the same wall at the very last step.
- `tools/compilar.ps1` calls it at the end of the `parches` step, so the default path just works.

### Changed

- `docs/HOW-IT-WORKS.md` trap 9 and `docs/INSTALL.md`'s symptom table now name the error and the
  tool that fixes it, in both languages. `tools/README.md` lists four tools instead of three.

## [1.0.0] — 2026-11-02

First release. The recipe for taking **Mario Party: Recompiled** to an Xbox Series X in
Developer Mode, as it was actually done on 2026-10-31.

### Added

- `tools/compilar.ps1` — the whole recipe in six steps (`rom`, `parches`, `recompilar`, `pc`,
  `libs`, `appx`), each repeatable on its own, with the reason for each decision beside it.
- `tools/parche_uwp_build.py` — the three changes the game itself needs, by exact anchors,
  idempotent.
- `tools/resolver_conflictos.py` — the four conflicts worleydl's UWP patches hit on this tree,
  and why all four resolve by keeping both sides.
- `tools/sellar.cmake` — re-stamps `N64Recomp-browser`'s web patches before every configure.
- `docs/HOW-IT-WORKS.md` — the two builds, the library commits this family pins, and the ten
  traps, each with the error it actually produces.
- `docs/INSTALL.md` — requirements, the commands, getting it onto the console, and a symptom
  table.
- `NOTICE.md` — what is not distributed, and the 65 lines of other people's code this repository
  quotes, measured and attributed one by one.
- Spanish versions of the README, the notice and the docs.

### Measured on the console

Xbox Series X in Developer Mode, package 0.1.0.4, on 2026-10-31: boots, draws, takes controller
input, validates the ROM from `LocalState` on its own, and runs the intro complete at 1920×1080
and **60 FPS**. Not yet played through with a controller in hand.

### Known not to be covered

- The `uwp/` wrapper project is not here: it derives from worleydl's forks.
- worleydl's `.patch` files are not here either; the recipe applies them from his repositories.
- A Series S has never been tried.
