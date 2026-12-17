# Audio packs for Polypass

Speech for Polypass, a free language-learning app that works offline. The app downloads one file per language from the
[`audio` release](../../releases/tag/audio) when a learner asks for it.

## Notice: synthetic voices, not for reuse or training

- **The speech in pack version 2 and later, and in every pack of the languages added in December 2026, is synthetic**: generated with **Microsoft Azure AI Speech** and **Google Cloud Text-to-Speech**
  (neural voices), and for some lines with [Piper](https://github.com/OHF-Voice/piper1-gpl). No person recorded these texts.
- The Azure and Google audio is published here **only so the Polypass app can download it**. It is used under Microsoft's and Google's
  terms for their text-to-speech services. **Do not reuse, redistribute or republish it, and do not use it to train, fine-tune or evaluate
  speech or other AI models**, or to build a similar or competing service.
- Piper lines (Dutch, the Mandarin character guide, and the second speaker in some role-plays) and the version 1 packs of the first 22 languages (all Piper) keep the
  licence of their Piper voice, listed below.
- The texts have not been checked by native speakers yet.
- File format: `PPK1`, the length of the index (uint32, big-endian), the index as JSON (`files`: id → start and length, counted from the end of the
  index), then the mp3 files one after the other.

## Voices from version 2 (December 2026)

- **nb**: Pernille (Azure); talesyntese (Piper) for the other person in role-plays
- **zh**: Yunxi (Azure); Xiaoxiao (Azure) for the other person in role-plays; chaowen (Piper) for the character guide
- **es**: Elvira (Azure)
- **it**: Elsa (Azure); paola (Piper) for the other person in role-plays
- **ru**: Dmitry (Azure); Svetlana (Azure) for the other person in role-plays
- **de**: Charon (Google, Chirp 3 HD); thorsten (Piper) for the other person in role-plays
- **fr**: Henri (Azure); Denise (Azure) for the other person in role-plays
- **pt**: Duarte (Azure)
- **nl**: alex (Piper); the Dutch pack stays at version 1
- **sv**: Sofie (Azure); Mattias (Azure) for the other person in role-plays
- **fi**: Harri (Azure); Selma (Azure) for the other person in role-plays
- **is**: Gunnar (Azure)
- **pl**: Marek (Azure); Agnieszka (Azure) for the other person in role-plays
- **cs**: Antonin (Azure)
- **uk**: Polina (Azure); Ostap (Azure) for the other person in role-plays
- **ro**: Emil (Azure); Alina (Azure) for the other person in role-plays
- **hu**: Noemi (Azure)
- **el**: Athina (Azure)
- **vi**: NamMinh (Azure); HoaiMy (Azure) for the other person in role-plays
- **ar**: Hamed (Azure); Zariyah (Azure) for the other person in role-plays
- **en**: Charon (Google, Chirp 3 HD); cori (Piper) for the other person in role-plays
- **fa**: Farid (Azure); Dilara (Azure) for the other person in role-plays


## Languages added in December 2026 (every version of their packs)

- **da**: Jeppe (Azure)
- **ga**: Orla (Azure)
- **cy**: Nia (Azure)
- **hr**: Srecko (Azure)
- **tr**: Emel (Azure)
- **ja**: Nanami (Azure); Keita (Azure) for the other person in role-plays
- **ko**: InJoon (Azure); SunHi (Azure) for the other person in role-plays
- **hi**: Swara (Azure)
- **th**: Premwadee (Azure)
- **id**: Gadis (Azure)
- **he**: Hila (Azure); Avri (Azure) for the other person in role-plays
- **sw**: Zuri (Azure, Kenya); Rafiki (Azure) for the other person in role-plays
- **zu**: Thando (Azure)
- **ta**: Kore (Google, Chirp 3 HD); Pallavi (Azure) for the other person in role-plays
- **yue**: HiuMaan (Azure); WanLung (Azure) for the other person in role-plays
- **pa**: Vaani (Azure)
- **fil**: Blessica (Azure); Neural2-A (Google) for the other person in role-plays
- **ms**: Yasmin (Azure)
- **af**: Willem (Azure)
- **ca**: Standard-B (Google); Joana (Azure) for the other person in role-plays
- Punjabi audio is Gurmukhi only (Punjab, India); the app keeps Punjabi silent on a Pakistan passport

## Piper voices (version 1 packs, and the Piper lines above)

From https://huggingface.co/rhasspy/piper-voices. These recordings may be used under the licence of the voice they were made with, with the
attribution it asks for: [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/), [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/),
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The people in the training data did not record these texts and do not endorse them.

- **nb**: `no_NO-talesyntese-medium`: CC0 (Språkbanken/NB); base rdh: CC0
- **zh**: `zh_CN-chaowen-medium`: CC0; base hifi_tts_92: CC BY 4.0. Attribution: Hi-Fi TTS dataset (NVIDIA), CC BY 4.0
- **es**: `es_ES-sharvard-medium`, speaker 1: CC BY 3.0 (Sharvard corpus); base hifi_tts_92: CC BY 4.0; 2 speakers (0=M, 1=F). Attribution: Sharvard corpus (Aubanel et al.), CC BY 3.0; Hi-Fi TTS dataset (NVIDIA), CC BY 4.0
- **it**: `it_IT-paola-medium`: CC0; base hifi_tts_92: CC BY 4.0. Attribution: Hi-Fi TTS dataset (NVIDIA), CC BY 4.0
- **ru**: `ru_RU-denis-medium`: CC0 (OHF voice-datasets); base rdh: CC0
- **de**: `de_DE-thorsten-medium`: CC0 (Thorsten-Voice); base rdh: CC0
- **fr**: `fr_FR-siwis-medium`: SIWIS: CC BY 4.0; base hifi_tts_92: CC BY 4.0. Attribution: SIWIS French Speech Synthesis Database (Univ. of Edinburgh et al.), CC BY 4.0; Hi-Fi TTS dataset (NVIDIA), CC BY 4.0
- **pt**: `pt_PT-tugão-medium`: CC0 (OHF voice-datasets); base hifi_tts_92: CC BY 4.0. Attribution: Hi-Fi TTS dataset (NVIDIA), CC BY 4.0
- **nl**: `nl_NL-alex-medium`: CC0 (OHF voice-datasets); base rdh: CC0
- **sv**: `sv_SE-nst-medium`: CC0 (NST Swedish, Språkbanken); trained from scratch
- **fi**: `fi_FI-harri-medium`: CC0 (CSS10 Finnish, LibriVox public domain); base rdh: CC0
- **is**: `is_IS-steinn-medium`: CC BY 4.0 (Talrómur); trained from scratch. Attribution: Talrómur corpus (Reykjavik University / Almannarómur, CLARIN-IS), CC BY 4.0
- **pl**: `pl_PL-gosia-medium`: CC0 (OHF voice-datasets); base hifi_tts_92: CC BY 4.0. Attribution: Hi-Fi TTS dataset (NVIDIA), CC BY 4.0
- **cs**: `cs_CZ-jirka-medium`: CC0 (OHF voice-datasets); base hifi_tts_92: CC BY 4.0. Attribution: Hi-Fi TTS dataset (NVIDIA), CC BY 4.0
- **uk**: `uk_UA-ukrainian_tts-medium`, speaker 1: CC0 (OHF voice-datasets); trained from scratch; 3 speakers; reads text without espeak stress handling
- **ro**: `ro_RO-mihai-medium`: CC0 (OHF voice-datasets); base rdh: CC0
- **hu**: `hu_HU-anna-medium`: CC0 (OHF voice-datasets); base hifi_tts_92: CC BY 4.0. Attribution: Hi-Fi TTS dataset (NVIDIA), CC BY 4.0
- **el**: `el_GR-rapunzelina-medium`: CC0 (CSS10 Greek, LibriVox public domain); trained from scratch
- **vi**: `vi_VN-vais1000-medium`: CC BY 4.0 (VAIS-1000); base hifi_tts_92: CC BY 4.0. Attribution: VAIS-1000 dataset (IEEE DataPort), CC BY 4.0; Hi-Fi TTS dataset (NVIDIA), CC BY 4.0
- **ar**: `ar_JO-clartts-medium`: CC BY 4.0 (ClArTTS, MBZUAI; Classical Arabic, LibriVox PD audio); base rdh: CC0. Attribution: ClArTTS corpus (MBZUAI), CC BY 4.0
- **en**: `en_GB-cori-medium`: CC BY 4.0 (Hi-Fi TTS reader 92, Cori Samuel; LibriVox public domain audio). Attribution: Hi-Fi TTS dataset (NVIDIA), CC BY 4.0
- **fa**: `fa_IR-amir-medium`: CC0 (datacula.com); base rdh: CC0

## Character origins (`origins/`)
The data behind Polypass's "Origin & breakdown" lines (Chinese A1 so far) is in [`origins/`](origins/), licensed **CC BY-SA 4.0**,
adapted from English Wiktionary (Wiktionary contributors, CC BY-SA 4.0) and the Unicode Unihan database (Unicode License v3).
Memory aids are AI-written and unverified. See [`origins/README.md`](origins/README.md).
