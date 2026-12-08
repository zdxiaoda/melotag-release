# Microsoft Store Listing: English (en-US)

> Field headings are for editing and submission reference only. Copy only the body text into Partner Center.

## Product name

Melotag

## Short title

Melotag

## Short description (270 characters max)

Free, open source local music tag editor. Edit tags, cover art, lyrics, and filenames, with batch editing, tag health checks, multi-source matching, and History restore. Tags are edited locally; no audio is uploaded. AcoustID sends only fingerprints and duration.

## Description

Melotag is a local music tag editor for Windows, Linux, and Android. Use it to tidy downloaded tracks, fill in album details, and keep cover art and lyrics consistent across a library. Drag in files or folders, then edit title, artist, album, album artist, year, track, disc, genre, comment, composer, lyrics, and cover art one track at a time. The editor also shows format, duration, bitrate, sample rate, channels, and file size. When saving, you can choose ID3v2.3 or 2.4 for MP3, preserve the original file timestamp, write lyrics into the tag, and replace or clear embedded artwork.

Melotag is built with .NET 10, C#, and Avalonia 12. The Windows, Linux, and Android builds share one tag-processing core and one UI codebase, so the file list, editing flow, and settings stay consistent across platforms. The app does not use an Electron or Chromium shell: Avalonia draws the interface, and the logic runs in the same .NET process. Tags are read and written locally through TagLib#, and batch matching, renaming, and saving do not upload audio files. The Microsoft Store package includes the Windows x64 and arm64 builds; Linux and Android builds are available from the project's Releases page.

Online matching can query several music databases at once and present candidate tags, cover art, and lyrics in one place, with a source filter for the results. Apply a result to a single track, or use batch auto-match to choose the fields to import, the sources to use, and the overwrite behavior; batch matching processes only the selected rows. Results depend on the availability and responses of the third-party services you select and may be incomplete or temporarily unavailable. AcoustID audio fingerprinting identifies files with missing tags or scrambled filenames from the sound itself: the fingerprint is computed locally, and only the fingerprint and duration are sent to AcoustID, not the audio. Covers for matches come from Cover Art Archive. The lyrics panel searches for lyrics and can reflow multiple timestamps, remove time tags, delete blank lines and header tags, apply an offset, and import or export with UTF-8, UTF-16, GB18030, Big5, and other encodings. Cover tools can search online or use a local image, then resize automatically to fit size, width, height, and format limits.

Renaming supports @0–@8 field templates, the default Artist - Title pattern, and regular-expression capture groups, with a live preview and automatic numbering for duplicate names. Matching .lrc and cover files can be renamed alongside the audio file, and reverse mode writes filename information back into tags. Keep backups of original files before batch changes. Simplified/Traditional Chinese conversion covers both tags and filenames, including matching .lrc and cover files, and is also available from the Tools menu. The file list has a right-click menu for batch save, online match, rename, clear tags, or remove from list on the selected rows; columns can be shown, reordered, and sorted by any field, and the layout is remembered. On Android, multi-select mode can batch-save, auto-match, batch-edit, health-check, and remove the selected songs. Before each save or rename, a snapshot of the previous tags is stored in a local history database, which you can review, restore, or clear from the History panel.

A few local tools round out library cleanup. Batch edit applies a fixed value, a prefix or suffix, or a field-level find-and-replace to the selected or all files, with a live preview of which files will change. The tag health check groups missing fields, low-resolution covers, track-number gaps, filename/tag mismatches, and likely duplicates by issue and offers one-click fixes: fetch covers or lyrics online, renumber tracks, remove duplicates, or jump to online match. Mojibake repair rereads a field in several encodings and lists every result for you to choose; nothing changes by default. Selected tracks can also open in your system's default player for a quick preview.

The interface is available in English, Simplified Chinese, Traditional Chinese, and Japanese, follows the system language on first launch, and switches immediately from Settings. Traditional Chinese is converted from the Simplified resources at runtime. You can also let the theme follow the system between dark and light or set it explicitly, use compact rows, reorder online sources, and set the search region; Settings also includes a tag-source guide explaining what each source offers, which credentials it needs, and its limits. A silent update check runs at startup by default and shows the current version's changelog when you are already up to date; it can be turned off in Settings or run manually from the Help menu. If there are unsaved changes when you exit, Melotag asks whether to save and exit, exit without saving, or cancel.

## Product features (10 items)

1. Tag editing and batch actions: edit tags, cover art, lyrics, and filenames; choose ID3v2.3/2.4 for MP3 and keep timestamps; batch edit sets a fixed value, adds prefixes/suffixes, or runs a find-and-replace across selected or all files with a live preview; right-click selected rows to save, match, rename, clear, or remove from list.
2. AcoustID audio fingerprinting: identify untagged or badly named files by sound; fingerprints are computed locally and only fingerprint plus duration are sent; cover art comes from Cover Art Archive.
3. Multi-source online matching: NetEase, QQ Music, Kugou, Kuwo, MusicBrainz, AcoustID, Cover Art Archive, iTunes, Last.fm, and LRCLIB; filter by source and batch-match selected rows.
4. Audio details and formats: recognizes MP3, FLAC, APE, WavPack, TTA, MPC, OGG, Opus, M4A, MP4, WAV, AIFF, WMA, DSF, and DFF; shows duration, bitrate, sample rate, channels, and file size. DSF/DFF writing is not yet validated with real DSD samples; multi-track files are skipped.
5. LRC lyric tools: search lyrics, reflow multiple timestamps, remove time tags, blank lines, and header tags, apply an offset, and import or export with UTF-8, UTF-16, GB18030, Big5, and more.
6. Cover art management: search online, choose a local image, export, remove, or extract cover art in bulk; keep the original or resize to fit size, width, height, and format limits.
7. Template and regex renaming: use @0–@8 fields, Artist - Title default, or regex groups, with live preview and duplicate numbering; matching .lrc and cover files rename too; reverse mode writes filename data back into tags.
8. Tag health check and mojibake repair: group missing fields, low-resolution covers, track-number gaps, filename mismatches, and likely duplicates, with one-click fixes; reread garbled fields in several encodings and pick the result (nothing changes by default).
9. Simplified/Traditional conversion and Traditional UI: convert tags and filenames either way, including .lrc/cover art; switch between Simplified Chinese, Traditional Chinese, Japanese, and English.
10. Custom columns and history: show and sort by any column, and open selected files in your default player to preview; save a tag snapshot before each save or rename and restore it from History; Windows, Linux, and Android share one core.

## Search keywords (7 items, 40 characters max each)

1. music tag editor
2. MP3 metadata
3. batch tag matching
4. lyrics editor
5. album art
6. audio file renamer
7. tag health check

## Copyright

Copyright (c) 2026 zdxiaoda. Licensed under the MIT License.

## Developed by

zdxiaoda

## Screenshot captions

- 01-main: Main window: file list and tag editor side by side. Drag in files or folders, then check status, format, and audio details.
- 02-lyrics: Lyrics panel: search LRC, clean up time tags, and preview the result; import or export lyric files.
- 03-rename: Rename: build new filenames with templates or regular expressions, preview duplicate handling, and optionally rename lyrics and cover art too.
- 04-settings: Settings: organized into Search, Sources, Lyrics, Covers, Writing, and Interface; switch language and theme, or disable the startup update check.

## What's new

First submission: this field can be left blank.

Update text (1.8.2): Batch edit sets a fixed value, adds prefixes or suffixes, or runs a field-level find-and-replace on the selected or all files, with a live preview of which files will change. The tag health check groups missing fields, low-resolution covers, track-number gaps, filename/tag mismatches, and likely duplicates by issue and offers one-click fixes such as fetching covers or lyrics online, renumbering tracks, removing duplicates, or jumping to online match. Mojibake repair rereads fields in several encodings and lists every result for you to pick; nothing changes by default. Selected tracks can open in your default player for a preview. Checking for updates now shows the current changelog when you are already up to date, and the theme can follow the system between dark and light. Android gains multi-select for batch save, auto-match, batch edit, health check, and remove. Narrow-screen fixes cover mobile multi-select, the health dialog, and detail-page actions, and the UI now picks the system fonts shipped with each platform and language.

Historical update text (1.7.0): This release adds row context menus and batch auto-match for selected rows, a redesigned online-match page with per-source filtering and AcoustID cover art, AcoustID audio fingerprinting, a Chinese conversion submenu, a tag-source guide, and a Traditional Chinese interface. Unsaved changes are now protected on exit. It also fixes flattened multi-value tags, lyric encoding and multiple timestamps, rename edge cases, settings migration, and Android file access, and improves narrow-screen layout.

## Additional system requirements

1. Windows 10 version 2004 (build 19041) or later; x64 or arm64 processor.
2. The Microsoft Store package includes the components needed to run, so no separate .NET runtime installation is required.
3. An internet connection is needed for online tag, cover, lyric, and fingerprint lookups; local editing and saving work offline.
4. AcoustID fingerprinting uses the system decoder: Media Foundation on Windows (Windows N editions need the Media Feature Pack); GStreamer with libav plugins on Linux.

## Support URL

https://github.com/zdxiaoda/Melotag/issues

## Website

https://github.com/zdxiaoda/Melotag
