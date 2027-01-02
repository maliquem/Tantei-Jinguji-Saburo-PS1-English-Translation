# Tantei Jinguji Saburo (PS1) — English Translation

English fan-translation scripts and **`.xdelta` patches** (distributed via [Releases](../../releases)) for the three original PlayStation entries in the *Tantei Jinguji Saburo* (*Jake Hunter*) noir detective series, built and managed with **[GameTrans](https://github.com/maliquem/gametrans)**.

> **AI Translation Notice:** These translations were produced with AI under human creative direction (style rules, character voices, locked glossary, and review passes), without a line-by-line human translator check against the original Japanese. Bug reports, screenshots, and phrasing suggestions are welcome via Issues.

> **Copyright Notice:** This repository contains **translation text files and patch metadata only**. No copyrighted ROMs, ISOs, game assets, audio, video, or extracted scripts are included. You must supply your own legally dumped Japanese PlayStation discs.

---

## Games Covered

| # | English Title | Japanese Title | Serial | Release | Patch Version |
| :-: | :--- | :--- | :--- | :-: | :-: |
| 1 | **The Unfinished Report** | 探偵 神宮寺三郎 未完のルポ (*Mikan no Rupo*) | `SLPS-00544` | 1996 | **1.1.0** |
| 2 | **At Dream's End** | 探偵 神宮寺三郎 夢の終わりに (*Yume no Owari ni*) | `SLPS-01356` | 1998 | **1.1.0** |
| 3 | **While the Light Still Burns** | 探偵 神宮寺三郎 灯火が消えぬ間に (*Tomoshibi ga Kienu Ma ni*) | `SLPS-02427` | 1999 | **1.1.0** |

Download the `.xdelta` patches from the **[Releases](../../releases)** page.

---

## What Is Translated

- **Dialogue & narration**, menus, buttons, name plates, save/settings screens, memos, minigames, puzzles, and credits
- **Essential in-game graphics** (title screens, maps, notices, drawings, clues, etc.)
- **FMV videos**: English subtitles on the 9 spoken Japanese videos in *The Unfinished Report* and the 21 spoken videos in *At Dream's End*, plus English captions/TV news in *While the Light Still Burns*
- **Custom variable-width font (VWF)** routines patched into all three PS1 executables so English text renders proportionally and wraps cleanly inside the original boxes

Original Japanese voice acting is preserved. Background street signs, shop fronts, and decorative posters remain in Japanese.

---

## Built with GameTrans

This project was orchestrated, tracked, and linted with **[GameTrans](https://github.com/maliquem/gametrans)** — a local translation toolkit that handles series Bibles, locked glossaries, per-scene multi-pass workflows, and automated quality checks:

1. **Decoding custom glyph tables** — None of the three PS1 games stores dialogue as Shift-JIS; each line is a list of indices into per-scene bitmap font tiles. All fonts were mapped back to readable Japanese before translation began.
2. **Series Bible & Glossary** — Plot summaries, timelines, character voices, modes of address, and locked terminology (kept consistent across all three games).
3. **Three-pass scene translation** (per scene, never isolated lines):
   - **Pass 1 (`passo1`) — Analysis:** speakers, implied context, subtext, and tone
   - **Pass 2 (`passo2`) — Translation:** natural English adhering to the Bible, glossary, and pixel/line limits
   - **Pass 3 (`passo3`) — Audit:** independent verification against the Japanese source
4. **Global consistency & lint** — Cross-scene review for leftover Japanese, voice drift, repeated lines, and honorific calques via GameTrans automated checks.

---

## Repository Contents

Only translation data and series documentation are stored in Git:

```text
_series/
  biblia_serie.md         # Series-level style & continuity guide
  glossario_serie.md      # Shared series glossary
comum/
  REVISAO_VOZES.md        # Voice consistency review notes
mikan/traducao/           # The Unfinished Report (SLPS-00544) — scene passes, videos, voice fixes
yume/traducao/            # At Dream's End (SLPS-01356) — scene passes, videos, voice fixes
tomoshibi/traducao/       # While the Light Still Burns (SLPS-02427) — scene passes, videos, voice fixes
CHANGELOG.md              # Version history (0.1 → 1.1.0)
```

Binary `.xdelta` patches are attached exclusively to **[Releases](../../releases)**.

---

## How to Apply the Patches

1. Dump your Japanese PS1 disc as **BIN/CUE**.
   - If your backup is a `.chd`, convert it first with `chdman` (from MAME):
     ```bash
     chdman extractcd -i "game.chd" -o "game.cue" --splitbin
     ```
2. Verify the **SHA-1** of your source `.bin` matches the table below.
3. Apply the `.xdelta` file using **Delta Patcher** or **`xdelta3`**:
   ```bash
   xdelta3 -d -B 268435456 -s "original.bin" "patch.xdelta" "patched.bin"
   ```
   - For **The Unfinished Report** (`SLPS-00544`), patch **Track 1 only** and leave Track 2 untouched.
4. Make sure the `.cue` points to the patched `.bin` filename (either rename the patched file to match the original or edit the `.cue` in a text editor).
5. *(Optional)* Repack to `.chd`:
   ```bash
   chdman createcd -i "game.cue" -o "game (English).chd"
   ```

### SHA-1 Checksums (Original → Patched)

| Game | Original `.bin` SHA-1 | Patched `.bin` SHA-1 | Patch File |
| :--- | :--- | :--- | :--- |
| **The Unfinished Report** (`SLPS-00544`, Track 1) | `3ed1551dda17bf14f56c6ce23a3b69a7ef0bb70a` | `a9752e8b717607d3ba51d03403fc020095e65a0f` | `The.Unfinished.Report.1.1.0.EN.xdelta` |
| **At Dream's End** (`SLPS-01356`) | `e8348002518ff036aae503b15453f311f7a8908f` | `de7faa83f8a36c20f8bc77cb6a4bb35f205dfbc5` | `At.Dream.s.End.1.1.0.EN.xdelta` |
| **While the Light Still Burns** (`SLPS-02427`) | `86e7e106f338a0907ab7434f7c2776424036bc57` | `6cc16114f5635111f5660a00ad5a1a46071b06ad` | `While.the.Light.Still.Burns.1.1.0.EN.xdelta` |

---

## Known Limitations

- None of the three games has been played from start to finish in English yet.
- Not yet tested on real PlayStation hardware (verified in DuckStation).
- A few staff names in the end credits are best guesses due to ambiguous kanji readings.
- Because the translation is AI-assisted, occasional phrasing quirks or nuance slips may still exist.

See [CHANGELOG.md](CHANGELOG.md) for version history.
