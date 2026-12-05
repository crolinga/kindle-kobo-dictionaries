# Crolinga — Offline E-Reader Dictionaries (Kindle, Kobo & StarDict)

[![Website](https://img.shields.io/badge/Website-crolinga.com-F3AC10?style=flat-square)](https://crolinga.com)
[![Kindle](https://img.shields.io/badge/Kindle-.MOBI%20Lookup-0B1528?style=flat-square)](guides/kindle-usb-installation.md)
[![Kobo](https://img.shields.io/badge/Kobo-dicthtml-0B1528?style=flat-square)](guides/kobo-custom-dictionary.md)
[![StarDict](https://img.shields.io/badge/StarDict-KOReader%20%2F%20Boox-0B1528?style=flat-square)](guides/stardict-koreader-installation.md)

Documentation, installation guides, compatibility notes, and issue tracker for **[Crolinga Dictionary Company](https://crolinga.com)**—morphologically indexed offline tap-to-lookup dictionaries for European languages that Amazon and Kobo do not support natively.

> **Interactive Browser Preview:** Test tapping real inflected words across all 10 languages before installing anything at **[crolinga.com](https://crolinga.com)**.

---

## Why Morphological Indexing Matters on E-Readers

Most free community dictionaries are raw wordlists that return *"No definition found"* (or a dead-end *"inflection of X"* stub) whenever you tap a conjugated verb, plural noun, or case-inflected word.

Crolinga dictionaries combine open national and academic morphological lexicons with canonical dictionary headwords and redirect inflected forms directly to the base entry—complete with **IPA pronunciation**, **numbered senses**, and **example sentences**, 100% offline.

---

## Device Compatibility

| Platform | Format | Supported Devices | Installation Guide |
|---|---|---|---|
| **Amazon Kindle** | `.mobi` (`<idx:iform>`) | All physical Kindles (Paperwhite, Basic, Oasis, Scribe, Colorsoft, Voyage, 2024+ MTP models) | [Kindle USB & OpenMTP Guide](guides/kindle-usb-installation.md) |
| **Rakuten Kobo** | `dicthtml-*.zip` | All Kobo e-readers (Clara, Libra, Sage, Elipsa, Forma, Nia, Aura) | [Kobo Custom Dictionary Guide](guides/kobo-custom-dictionary.md) |
| **StarDict Apps** | `.ifo` / `.idx` / `.dict.dz` | KOReader, PocketBook, Onyx Boox, GoldenDict, Plato | [StarDict Installation Guide](guides/stardict-koreader-installation.md) |

> **Important Kindle Note:** Custom sideloaded `.mobi` dictionaries work on **physical Kindle e-readers via USB only**. They do not work on the Kindle iOS/Android mobile apps or via Amazon's Send-to-Kindle service ([here's why](guides/why-send-to-kindle-breaks-lookup.md)).

---

## Supported Languages (Bidirectional)

All 10 live language pairs are available in both directions (`<Language> → English` and `English → <Language>`):

| Language | Headwords (`Lang → EN`) | Recognized Inflected Forms | Example Auto-Lookup | Page |
|---|---:|---:|---|---|
| **Croatian** (*Hrvatski*) | 59,500+ *(2nd Ed: 78,200+)* | 420,000+ *(2nd Ed: 671,000+)* | `prijateljima` → **prijatelj** | [Croatian Dictionary](https://crolinga.com/dictionaries/croatian-kindle-dictionary) |
| **Czech** (*Čeština*) | 79,000+ | 442,000+ | `knihami` → **kniha** | [Czech Dictionary](https://crolinga.com/dictionaries/czech-kindle-dictionary) |
| **Danish** (*Dansk*) | 33,300+ | 113,000+ | `bøgerne` → **bog** | [Danish Dictionary](https://crolinga.com/dictionaries/danish-kindle-dictionary) |
| **Greek** (*Ελληνικά*) | 56,400+ | 237,000+ | `βιβλίων` → **βιβλίο** | [Greek Dictionary](https://crolinga.com/dictionaries/greek-kindle-dictionary) |
| **Hungarian** (*Magyar*) | 86,900+ | 2,007,000+ | `barátainkkal` → **barát** | [Hungarian Dictionary](https://crolinga.com/dictionaries/hungarian-kindle-dictionary) |
| **Norwegian** (*Norsk Bokmål*) | 32,200+ | 65,000+ | `bøkene` → **bok** | [Norwegian Dictionary](https://crolinga.com/dictionaries/norwegian-kindle-dictionary) |
| **Polish** (*Polski*) | 97,700+ | 1,233,000+ | `książkami` → **książka** | [Polish Dictionary](https://crolinga.com/dictionaries/polish-kindle-dictionary) |
| **Slovenian** (*Slovenščina*) | 55,400+ | 495,000+ | `knjigah` → **knjiga** | [Slovenian Dictionary](https://crolinga.com/dictionaries/slovenian-kindle-dictionary) |
| **Swedish** (*Svenska*) | 90,600+ | 298,000+ | `böckerna` → **bok** | [Swedish Dictionary](https://crolinga.com/dictionaries/swedish-kindle-dictionary) |
| **Turkish** (*Türkçe*) | 33,800+ | 1,992,000+ | `evlerimizde` → **ev** | [Turkish Dictionary](https://crolinga.com/dictionaries/turkish-kindle-dictionary) |

**In Development:** Bulgarian, Estonian, Finnish, Lithuanian, Romanian, and Slovak.  
Want another language pair? [Open a Language Request issue](../../issues/new?template=language-request.md).

---

## Guides & Troubleshooting

- [How to Install Custom Dictionaries on Kindle (Windows, macOS & 2024+ MTP)](guides/kindle-usb-installation.md)
- [How to Install Custom Dictionaries on Kobo (`dicthtml`)](guides/kobo-custom-dictionary.md)
- [How to Install StarDict Dictionaries on KOReader, Boox & PocketBook](guides/stardict-koreader-installation.md)
- [Why Send-to-Kindle Breaks Dictionary Lookup (and How to Fix It)](guides/why-send-to-kindle-breaks-lookup.md)

---

## Open Linguistic Data & Attribution

Crolinga dictionaries incorporate, normalize, and cross-index open-source and academic linguistic datasets alongside curated definitions and morphological pipelines:

- **Wiktionary / Kaikki.org** — [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **Tatoeba Parallel Corpus (via OPUS)** — [CC BY 2.0 FR](https://creativecommons.org/licenses/by/2.0/fr/)
- **UniMorph Morphological Paradigms** — [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/)
- **Sloleks 3.1** (Morphological Lexicon of Slovene, CLARIN.SI) — [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **Folkets Lexikon** (Swedish–English) — [CC BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/)
- **FreeDict** Bilingual TEI Lexicons — GPL / CC BY-SA

---

## Feedback & Missing Words

Spotted a missing word, an unlinked inflection, or a definition that could be clearer?  
[Open a Missing Word / Feedback issue](../../issues/new?template=missing-word.md)—all dictionary updates are included free for existing readers.
