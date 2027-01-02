# Changelog

## Version 1.1.0 (2027-01-02)

### All three games
- Full literary and editorial revision across all three scripts (`201,776` text boxes across `3,467` scenes) using monotonic blind A/B spoken table-read judging (*do-no-harm*: lines only change when strictly winning blind table-read and source/Bible/glossary checks), `100%` recurring character voice profiles, and `100%` blind speaker-attribution accuracy (`30/30`).
- Upgraded variable-width font (VWF) line wrapping in all three games with syntactic pixel reflow (*Knuth-Plass-lite*), eliminating `~89%` of end-of-line orphan articles, prepositions, and conjunctions while leaving menus, choices, puzzles, memos, and deliberate comedic/dramatic line breaks untouched.
- Removed repetitive dialogue crutches (`"I see."`, `"Honestly,"`, `"That's right,"`) and modern phrasing clichés in favor of context-aware 1990s hard-boiled noir responses (`0` lint hard errors across all three games).

### The Unfinished Report (*Mikan no Rupo*)
- Elevated comedy beats, noir rhythm, and voice contrast across Somchai, Yono, Youko, and Jinguji (`76` upgraded boxes + `35` structural and formal contraction-free register fixes for the Village Mayor, Maeda, Kurata, and Itagaki).

### At Dream's End (*Yume no Owari ni*)
- Elevated comedic exchanges, office/phone dialogues, Miki's lively college-student cadence, and formal contraction-free register for Prof. Fujisawa and Associate Prof. Oomori, plus poised hostess phrasing for Kasumi (`366` upgraded boxes + `33` structural fixes, including `4` `"Organizer"` → `"Notebook"` continuity fixes).

### While the Light Still Burns (*Tomoshibi ga Kienu Ma ni*)
- Elevated humor, wordplay, Case 6 interrogations, and Shinjuku and Austria hubs, Masataka's energetic cadence, and formal keigo/stiff contraction-free register for Karasuhama and the Prince Hotel waiter (`999` upgraded boxes + `141` synced branch boxes + `91` structural fixes).

---

## Version 0.3 (2026-12-29)

### The Unfinished Report (*Mikan no Rupo*)
- Translated and inserted all 8 active 3D exploration scenes that were still in Japanese (`3DMODEL1`: `TABAN`, `SONCHOU`, `HOTEL`; `3DMODEL2`: `CHIKA`, `BAININ`; `3DMODEL3`: `COIN3`, `CARTE`, `CAR` — 372 text boxes / 706 lines, including the Chapter 3 airport coin-locker and hospital records searches).
- Verified the full disc: no active script scenes or spoken videos remain untranslated.

### While the Light Still Burns (*Tomoshibi ga Kienu Ma ni*)
- Fixed the literal honorific phrase `"Big Sister Kaede"` (`かえで姉さん`) in two scenes (`SC15_08` and `SC15_11`, lines `0049`–`0050`) to natural English (`"Kaede—everyone called her Sis."` / `"Kaede?"`).
- Verified the full disc: 0 lint hard errors and no untranslated script scenes or spoken videos remain.

### At Dream's End (*Yume no Owari ni*)
- No changes needed (verified full script and video coverage; remains at version **0.2**).

---

## Version 0.2 (2026-12-18)

### All three games
- The protagonist is now **Saburo Jinguji** instead of *Saburou Jinguuji* across dialogue, name plates, menus, title screens, opening video, subtitles, and credits. Other names retain spelled-out long vowels (*Youko*, *Yuusuke*, etc.).

### The Unfinished Report (*Mikan no Rupo*)
- Fixed 4+ option choice menus (e.g., leaving the village chief's house in Yono), where text was garbled and `"Cancel"` overlapped the adjacent option. Choices now render in two columns as in the original game, with proper cursor navigation across all entries.
- Shortened five location names in those multi-column menus only so they fit cleanly: *Yodobashi Police*, *Inside the Precinct*, *Outside the Precinct*, *Waterfront Area*, and *Investigations*.

### While the Light Still Burns (*Tomoshibi ga Kienu Ma ni*)
- Corrected Kobayashi's rank to **Assistant Inspector** (*Jinguji* calls him `"Kobayashi"`, *Shirahato* and the front desk call him `"Assistant Inspector Kobayashi"`, and at the front desk *Jinguji* says `"Detective Kobayashi"`).
- Changed `太田希沙江` romanization from *Ota* to **Kisae Oota**.

---

## Version 0.1 (2026-12-17)
- Initial English release for all three PlayStation games.
