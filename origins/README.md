# Polypass character origins ("Origin & breakdown")

Data behind the origin lines and panels in the Polypass app: for each word the parts and their meaning, and for each character
its parts (which gives the meaning, which the sound), reading, origin and a memory aid.

- `chars.json`: per character (1,757), shared by the three languages: kind, parts and their roles, traditional form, origin
  story, certainty, memory aid
- `zh.json`, `yue.json`, `ja.json`: Mandarin, Cantonese and Japanese, all levels (A1–C1): each character's reading and meaning in
  that language, and the word lines (Japanese katakana loanwords: the language and word they come from)
- `facts/`: the fact tables every line is checked against (`chars.json`, `zh.json`, `yue.json`, `ja.json`)

## Licence: CC BY-SA 4.0
This data is licensed under the Creative Commons Attribution-ShareAlike 4.0 International licence
(https://creativecommons.org/licenses/by-sa/4.0/). It is adapted from:

- **English Wiktionary**, by Wiktionary contributors, CC BY-SA 4.0 — https://en.wiktionary.org
- **The Unicode Unihan database** (Unicode 18.0), Copyright © 1991-2026 Unicode, Inc., under the Unicode License v3 —
  https://www.unicode.org/license.txt (the full notice: https://www.unicode.org/copyright.html)
- **KANJIDIC2** (Japanese readings and meanings), CC BY-SA 4.0 — https://www.edrdg.org/edrdg/licence.html. This publication has
  included material from the KANJIDIC2 dictionary file. This file is the property of the Electronic Dictionary Research and
  Development Group, and is used in conformance with the Group's licence.

Changes: facts were extracted, shortened and rewritten in plain English for language learners. **Memory aids ("aid") and
explanations the sources don't give (marked `ai` / `aiStory`) are generated (AI-written) and unverified.** Nothing here has been
checked by native speakers or scholars yet; where the sources call an explanation a folk etymology or uncertain, the data says so
(`certainty`).
