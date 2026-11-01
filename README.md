# islamic_data

Static content bundle for the **LifeOS** app (Deen module). Plain JSON files, served over
GitHub raw / jsDelivr, downloaded and cached on device.

## Structure

```
manifest.json          # index of every content file + version + count
quran/
  surahs_index.json    # 114 surah metadata (number, name, ayah count, ...)
  001.json ... 114.json# full Arabic + Bengali + transliteration per ayah
  fatiha_words.json    # word-by-word breakdown (Al-Fatiha only)
dua.json               # duas
hadith.json            # hadith
adhkar.json            # daily adhkar
post_prayer.json       # post-salah adhkar
arabic/                # supporting Arabic learning data
```

## Consumption

The app reads `manifest.json` first, then fetches each file listed in `manifest.files`
and stores it in a local Hive box keyed by `path`, with `version` in `content_meta`.

```
https://raw.githubusercontent.com/mdtouajhasanshounto/islamic_data/main/manifest.json
```

## Editing rules

1. Change a file, then **bump its `version`** in `manifest.json`.
2. Keep `count` / `ayahCount` in sync with the file contents.
3. Validate before pushing:
   - manifest lists every content file, and every listed file exists
   - every ayah has non-empty `ar`, `bn`, `tl`
   - total ayahs = 6236
   - valid JSON, UTF-8, no BOM

## Status

- 114 / 114 surahs with full text
- 6,236 ayahs
- 127 content files
- `bundleVersion: 2`

## Sources

See `source` in each `manifest.json` entry. Religious accuracy requires scholarly review;
this repository is a data layer, not a fatwa source.
