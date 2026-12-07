# yt-dlp + ffmpeg as the media engine

YouTube extractors break often; reinventing them is a maintenance trap. Nearly every serious downloader wraps yt-dlp (or kin) and uses ffmpeg to mux/convert DASH streams. Decision: ship yt-dlp as a managed sidecar with auto-update, and ffmpeg for post-process — UI never scrapes YouTube HTML itself.
