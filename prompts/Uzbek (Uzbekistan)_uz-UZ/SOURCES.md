# Uzbek (Uzbekistan) prompts

| File | Lines | Source | Licence |
|---|---:|---|---|
| `uz_script.txt` | 2,319 | Selected from the Hugging Face dataset `IsmatillayevMuzaffar/uzbek-read-sentences` | CC0 1.0 or public domain, per line |
| `numbers.txt` | 61 | Written for this project, following `alt_prompts/numbers.txt` line for line | CC0 1.0 |
| `time.txt` | 11 | Written for this project, following `alt_prompts/time.txt` | CC0 1.0 |
| `short_phrases.txt` | 42 | Written for this project, following `alt_prompts/short_phrases.txt` | CC0 1.0 |

## `uz_script.txt`

About 3 hours of speech: 17,284 words at 1.6 words per second, the read rate of the ISSAI Uzbek Speech Corpus.

Only the dataset configs that its card labels CC0 or public domain were used:

| Config | Licence (from the card) | Lines |
|---|---|---:|
| `commands`: short voice-assistant commands and replies | CC0 1.0 | 169 |
| `everyday_templates`: sentences with numbers, addresses, prices, times and names | CC0 1.0 | 261 |
| `voa_uzbek`: Voice of America Uzbek news | public domain (US government work) | 1,779 |
| `lex_uz`: Uzbek legal and regulatory text | public domain (official documents) | 110 |

The `wikipedia` and `tatoeba` configs were skipped because the card labels them CC BY-SA, and `wikisource` because it is labelled "public domain or CC BY-SA".

- **Length:** 393 lines have 1–4 words; the median is 7 and the longest is 20. Short lines keep a voice from failing on short prompts.
- **Questions:** 240 lines (10 %).
- **Coverage:** every Uzbek letter and letter pair in the source text, including `oʻ gʻ sh ch ng ʼ`.
- **Filters:** Uzbek Latin letters only, no digits (numbers are spelled out), no acronyms, no English, no words seen fewer than 5 times in the source, and no violent or crime news.
- **Order:** the lines are shuffled, so any stretch mixes news, commands and templates.

## Before recording

- **Native review:** `numbers.txt`, `time.txt` and `short_phrases.txt` were written with Claude (an AI model) and have not yet been checked by a native speaker. Check them first, especially the colloquial short phrases and the decimal readings.
- **Lines to drop:** skim `uz_script.txt` and drop anything you would not want to say. The news lines name real politicians and countries, some templates pair a name with the wrong honorific, and some legal lines are headings rather than sentences.
- **Spelling:** the text uses the current Latin orthography, with `ʻ` (U+02BB) in `oʻ gʻ` and `ʼ` (U+02BC) for the tutuq belgisi.
- **Reading:** give questions a question intonation, and don't trim pauses inside sentences when exporting.
