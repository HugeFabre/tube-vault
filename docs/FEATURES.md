# TubeVault — feature backlog (steal list)

Prioritized features mined from high-star OSS (yt-dlp, FreeTube, Open Video Downloader, ytDownloader, LibreGet, cobalt, mpv/IINA, NewPipe). Mapped to our glossary.

## MVP (Balanced) — ship these

| # | Feature | Steal from | Domain |
|---|---------|------------|--------|
| 1 | Paste **Source URL** → resolve title, channel, duration, thumbnail | OVD, ytDownloader, LibreGet, cobalt | Source URL → Media Item |
| 2 | In-app **stream preview** before committing a download | FreeTube (watch), user brief | Media Item |
| 3 | **Format Choice**: resolution, container, video+audio / video-only / audio-only, size estimate | yt-dlp, OVD, NewPipe | Format Choice |
| 4 | Start **Download Job** with live progress, cancel, retry | OVD, ytDownloader | Download Job |
| 5 | **Queue**: FIFO, reorder, concurrency cap (1–3) | OVD, Hitomi-style queue discipline | Download Job |
| 6 | On success → **Library Entry** indexed in user-chosen folder | NewPipe downloads, IINA library habits | Library Entry |
| 7 | In-app player for preview + library; persist **Playback Position** on pause, quit, and navigate-away | IINA / mpv watch-later (fix “only on quit”) | Playback Position |
| 8 | Download available captions; synced **Transcript** panel + language picker | OVD, FreeTube, yt-dlp `--write-subs` | Transcript |
| 9 | Searchable local **History Record** (opened URLs + download outcomes) | FreeTube | History Record |
| 10 | Single local **Profile**: default quality, download folder, concurrency | FreeTube local data | Profile |
| 11 | Auto-update / bundle management for **yt-dlp** (+ ffmpeg) | OVD, LibreGet | engine |
| 12 | Output folder + filename templates | yt-dlp, OVD | Library Entry |
| 13 | Playlist → expand → multi-select → N **Download Job**s | OVD, ytDownloader, yt-dlp | Download Job |

## Post-MVP — worth stealing later

| Feature | Steal from | Notes |
|---------|------------|--------|
| Chapters UI + seek | FreeTube, yt-dlp metadata | |
| SponsorBlock skip (opt-in) | FreeTube, yt-dlp | Never default-on without consent |
| Partial download resume | yt-dlp, download managers | |
| Caption styling (size/position/color) + delay | FreeTube player | |
| Quality / folder **presets** inside Profile | OVD Smart Mode-ish | |
| Import / export Profile + history | FreeTube, NewPipe | |
| Audio-only “listen” mode | NewPipe | |
| Browser “Open in TubeVault” | FreeTube extensions | |
| Cookies / browser login for age-restricted | OVD, yt-dlp | Handle as credentials; optional |
| PiP / mini-player | FreeTube | |
| Speed limits / gentler concurrency | JDownloader patterns | Reduce block risk |
| Channel tracking / auto-check | MediaHuman | Explicitly after playlists |

## Explicit non-goals (do not steal)

- “1800 sites” as product identity in v1 (engine can support; UI stays YouTube-first)
- Theme marketplace / flaticon chrome farms
- Built-in video compressor as a flagship feature
- Manga / torrent / kitchen-sink downloader scope (Hitomi)
- Trending / social feed / DeArrow clone (FreeTube watch-first bloat for us)
- Tor/proxy control panel in MVP
- Third-party lyrics APIs
- Adware, fake online converters, forced accounts for public videos
- DRM bypass claims

## Reference repos

| Repo | ~Stars | Why it matters |
|------|--------|----------------|
| [yt-dlp/yt-dlp](https://github.com/yt-dlp/yt-dlp) | ~213k | Engine + format/sub/playlist truth |
| [FreeTubeApp/FreeTube](https://github.com/FreeTubeApp/FreeTube) | ~22.6k | Local history, player UX, captions |
| [aandrew-me/ytDownloader](https://github.com/aandrew-me/ytDownloader) | ~10.7k | Paste-first Electron GUI |
| [jely2002/youtube-dl-gui](https://github.com/jely2002/youtube-dl-gui) | ~9.8k | Tauri + web GUI closest to our stack |
| [OpenSelena/libreget](https://github.com/OpenSelena/libreget) | ~7.6k | Tauri + Svelte, self-updating engine |
| [imputnet/cobalt](https://github.com/imputnet/cobalt) | ~48k | Ruthless paste → get file simplicity |
| mpv / IINA / NewPipe | high | Resume, subs, audio\|video\|captions dialog |
