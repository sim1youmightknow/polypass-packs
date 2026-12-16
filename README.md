# Audio packs for Polypass

Speech recordings for Polypass, a free language-learning app that works offline. The app downloads one file per language from the
[`audio` release](../../releases/tag/audio) when a learner asks for it.

- The speech is synthetic: made with [Piper](https://github.com/OHF-Voice/piper1-gpl) from short texts (words, sentences, phrases), not recorded
  by the people named below, and they do not endorse it
- The recordings may be used under the licence of the voice they were made with (list below), with the attribution it asks for:
  [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/), [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/),
  [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- The texts have not been checked by native speakers yet
- File format: `PPK1`, the length of the index (uint32, big-endian), the index as JSON (`files`: id → start and length, counted from the end of the
  index), then the mp3 files one after the other

## Voices

From https://huggingface.co/rhasspy/piper-voices:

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
