## 🏔️

## ⏳

## 📆

## 🔵
- 🩹 **todo board v2** (kb #141 @1117 · kb arch D-017 · SSOT `pr/kb/bin/tags.py` § todo board) — `## ‼️` gone ➡ `‼️` = modifier on 🔵 lines (top o 🔵) · `## 🏔️` milestones alw 1st · `## ▶ NEXT` gone · quick-add `A` asks ⏳/‼️/📆/🔵 ➡ ⏳/📆/🔵 (+ `‼️` = 🔵 + modifier at top) · `!`/`2` section key ➡ filter on th ‼️ modifier (alr: `2` = ‼️🔥) · help line `‼️ =!/2` · new modifiers 👀 🧠 🏠 (filter keys?) · po moji ➡ ✊ (tags.py, derives)
- 🟢 opened md: Ctrl/Alt+↑/↓ = jump 2 prev/nxt section (owner @1108)
- xpand 2 no-txt-files (pdfs, excel). how? 🛑
	- 🔍filenames o 🔍 inside pdf w 🔧 + 🔍 inside excel / other filetypes?
	- non-txt files: mk list + menu; select+enter ➡ open w `o()`; multi-select (1/all/some) ➡ open md w subl
- U/I annotations — urg 1-5, imp 1-5, ti est
- auto-backlinks — on a file, list evy go/ file th links TO it (reverse o its 🔗s) · 🦠 @1117 "whats this?" ➡ A i [🔗 kb answers](../kb/bl_triage_1117_answers.md) · ⬄ mksite / kbrag (alr parse all links)
- 🤖 🧪 tmux key tst file 4 `p`(h · q · esc) · `.` · `,` · `<` (cancel path) — @1105 only driven by hand i tmux, no regression tst (🔗 mem ref_tmux_tui_test)
- 🤖🩹 `test_nav.py` red: `pr_rust ➡ code rust` (rust archived @1116, browse.conf section left) · run `PYTHONPATH=bin python3 test_nav.py`

## ✔️
- @1117 OSC 11 watch closed (🦠: no freeze / menu-close seen since @1103) · now tstd (`test_term.py`) + muxterm skips th query
- @1117 (M8 C6): `BF_THEME` override + muxterm ➡ no OSC query (night) · `test_term.py` 15 (pty `_osc_query` split/none/late · getkey late-reply swallow) · `make_book_template` ➡ `cd reading/ereader` (config-repo 1fe0b56)
- top symb bar should be narrower so theres no line break. or best just fill hspace dynamically.
- when click symb top bar, should show todo_XY first.
- the theme (n/d) isnt set correctly. on diff symb-bar click it toggles sometimes sometimes not. not kept when nav around...
