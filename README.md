[English](README.md) · [Русский](README.ru.md) · [Українська](README.uk.md)

🌐 All our programs: https://drugoj00.github.io/

# Papyrus: languages

Extra languages for the [Papyrus keyboard](https://github.com/drugoj00/papirus). Each language is a separate small APK with a layout, dictionaries and a translation of the settings. It contains no code: Papyrus only reads its files.

## Download

[Latest release](https://github.com/drugoj00/papirus-languages/releases/latest) (Assets)

| Language | Version | File |
|---|---|---|
| Albanian · Shqip | 1.0 | `Papirus-lang-sq-1.0.apk` |
| Arabic · العربية | 1.0 | `Papirus-lang-ar-1.0.apk` |
| Basque · Euskara | 1.0 | `Papirus-lang-eu-1.0.apk` |
| Belarusian · Беларуская | 1.1 | `Papirus-lang-be-1.1.apk` |
| Bosnian · Bosanski | 1.0 | `Papirus-lang-bs-1.0.apk` |
| Bulgarian · Български | 1.0 | `Papirus-lang-bg-1.0.apk` |
| Catalan · Català | 1.0 | `Papirus-lang-ca-1.0.apk` |
| Croatian · Hrvatski | 1.0 | `Papirus-lang-hr-1.0.apk` |
| Czech · Čeština | 1.0 | `Papirus-lang-cs-1.0.apk` |
| Danish · Dansk | 1.0 | `Papirus-lang-da-1.0.apk` |
| Dutch · Nederlands | 1.0 | `Papirus-lang-nl-1.0.apk` |
| Estonian · Eesti | 1.0 | `Papirus-lang-et-1.0.apk` |
| French · Français | 1.0 | `Papirus-lang-fr-1.0.apk` |
| Galician · Galego | 1.0 | `Papirus-lang-gl-1.0.apk` |
| German · Deutsch | 1.1 | `Papirus-lang-de-1.1.apk` |
| Greek · Ελληνικά | 1.0 | `Papirus-lang-el-1.0.apk` |
| Hebrew · עברית | 1.0 | `Papirus-lang-he-1.0.apk` |
| Hungarian · Magyar | 1.0 | `Papirus-lang-hu-1.0.apk` |
| Icelandic · Íslenska | 1.0 | `Papirus-lang-is-1.0.apk` |
| Indonesian · Bahasa Indonesia | 1.0 | `Papirus-lang-id-1.0.apk` |
| Italian · Italiano | 1.0 | `Papirus-lang-it-1.0.apk` |
| Latvian · Latviešu | 1.0 | `Papirus-lang-lv-1.0.apk` |
| Lithuanian · Lietuvių | 1.0 | `Papirus-lang-lt-1.0.apk` |
| Macedonian · Македонски | 1.0 | `Papirus-lang-mk-1.0.apk` |
| Norwegian · Norsk | 1.0 | `Papirus-lang-no-1.0.apk` |
| Polish · Polski | 1.0 | `Papirus-lang-pl-1.0.apk` |
| Portuguese (Brazil) · Português | 1.0 | `Papirus-lang-pt-1.0.apk` |
| Romanian · Română | 1.0 | `Papirus-lang-ro-1.0.apk` |
| Serbian (Latin) · Srpski | 1.0 | `Papirus-lang-sr-1.0.apk` |
| Slovak · Slovenčina | 1.0 | `Papirus-lang-sk-1.0.apk` |
| Slovenian · Slovenščina | 1.0 | `Papirus-lang-sl-1.0.apk` |
| Spanish · Español | 1.0 | `Papirus-lang-es-1.0.apk` |
| Swedish · Svenska | 1.0 | `Papirus-lang-sv-1.0.apk` |
| Turkish · Türkçe | 1.0 | `Papirus-lang-tr-1.0.apk` |

New languages will be added to this release.

SHA-256 of every file is listed in `languages.json` in the same release.

## Requirements

Papyrus 5.0 or newer. Turkish needs Papyrus 6.0 or newer.

## Install

From Papyrus 6.0 a language is downloaded right from the program: Layout → Languages and letter order → Download languages. By hand:

1. Install the APK of your language. It has no icon in the app list.
2. The language appears among the input languages of Papyrus by itself.
3. To switch the settings to this language: Layout → Languages and letter order → Interface language.

To remove a language, uninstall it in the Android app settings (Papyrus: followed by the name of the language).

## Updates

Papyrus updates installed languages itself: press "Check for language updates". If "Check once a day automatically" is on, the languages are checked together with the program. Android asks you to confirm the install.

Papyrus accepts only language files signed with the same key as the program.

## Dictionaries and licences

The word lists were filtered, merged and trimmed for the keyboard.

**Deutsch**

- [Leipzig Corpora Collection](https://wortschatz.uni-leipzig.de), German news 2020, 2022 and 2024, CC BY
- [FrequencyWords](https://github.com/hermitdave/FrequencyWords) (Hermit Dave, OpenSubtitles 2018), CC BY-SA 4.0

**Беларуская**

- be_BY dictionary from LibreOffice (A. Bułojčyk, U. Koščanka, bnkorpus.info), CC BY-SA 4.0 / LGPLv3
- Belarusian Wikipedia, CC BY-SA 4.0
- [Leipzig Corpora Collection](https://wortschatz.uni-leipzig.de) (bel-by_web_2015, bel_newscrawl_2017, bel_news_2020), word frequencies, CC BY

**All other languages**

- Word frequencies: [FrequencyWords](https://github.com/hermitdave/FrequencyWords) (Hermit Dave, OpenSubtitles 2018), CC BY-SA 4.0
- Spelling is checked with the hunspell dictionary of the language from [LibreOffice](https://github.com/LibreOffice/dictionaries); Basque and Macedonian from [wooorm/dictionaries](https://github.com/wooorm/dictionaries)
- The authors and the licence text of every dictionary are inside its APK: `assets/papirus/LICENSES.txt`
- Where word stems of the spelling dictionary itself were added to the spelling check (languages with few subtitles), the licence of that dictionary applies to them

The resulting German and Belarusian dictionary files are distributed under CC BY-SA 4.0.

The translations have not been reviewed by native speakers. Mistakes and wishes for new languages: write in Issues.
