# One desktop app with Downloader and Library/Player modules

We need both archive (download/queue/history) and offline playback (resume, transcripts). Shipping two products would split UX and double packaging; a maximal “YouTube client” would drown the MVP. Decision: one Tauri app with two modules sharing local Profile/Library, hand-off via Library Entry — not two repos and not a FreeTube-scale browser.
