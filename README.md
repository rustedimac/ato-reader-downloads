# Ato Reader downloads

Public files the Ato Reader app (iPhone, iPad, Apple TV) fetches at run time.
The app's source lives in `rustedimac/appletvmangareader`; this repo only
hosts what the app downloads, so the app repo's visibility never breaks it.

| What | Where the app reads it | Source of truth |
|---|---|---|
| Tracker sign-in page (AniList, MyAnimeList) | https://rustedimac.github.io/ato-reader-downloads/oauth/ (GitHub Pages, `web/oauth/`) | app repo `web/oauth/` |
| Look Up dictionary (Japanese) and meaning packs | Releases: `learner-dict-latest` (fixed) and dated `learner-dict-YYYYMMDD` | built monthly here by `learner-dict.yml` with the app repo's `tools/learner-dict/` |
| Index of every Look Up pack (name, languages, size, licence, credit) | `learner-index.json` in `learner-dict-latest` | written by `learner-dict.yml` with the app repo's `tools/learner-dict/index.py` |
| Free Library catalogue | `free-library/catalog.json` (raw) | app repo `Packages/MangaCore/Sources/MangaCore/FreeLibrary/catalog.json` |
| Look Up "How it is built" | `docs/LOOKUP.md` | app repo `docs/LOOKUP.md` |

`sync.yml` copies the app-repo files here every hour (and on demand), so
edit them in the app repo, not here.

The dictionary is CC BY-SA 4.0: JMdict and KANJIDIC2 © Electronic Dictionary
Research and Development Group, Kanjium pitch accents, unofficial JLPT
levels. `NOTICE.md` ships with every release. The Korean meanings file
(`learner-gloss-kor`) keeps its source's licence, CC BY-SA 2.0 KR:
한국어기초사전 (Basic Korean Dictionary) © National Institute of Korean
Language, downloaded from https://krdict.korean.go.kr each build.
