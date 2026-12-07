# TubeVault

Desktop app for fetching YouTube media into a local library and playing it offline with resume and captions.

## Language

**Source URL**:
A YouTube link (video, playlist, or channel page) the user pastes to start discovery.
_Avoid_: Link, query (a query is free-text search; out of MVP)

**Media Item**:
Metadata for one YouTube video resolved from a **Source URL** (title, channel, duration, thumbnail, available formats) before or after download.
_Avoid_: Video, content, entry

**Format Choice**:
The user's selection of container, video quality, audio quality, and mode (video+audio, video-only, or audio-only) for a **Download Job**.
_Avoid_: Quality, preset (a preset is a saved **Format Choice**)

**Download Job**:
One unit of work that fetches a **Media Item** with a **Format Choice** into a file on disk and records outcome in history.
_Avoid_: Task, download, transfer

**Library Entry**:
A successfully downloaded file tracked by the app (path, media metadata, transcripts if any) available for local playback.
_Avoid_: Asset, recording, saved video

**Playback Position**:
The last watched offset (and related state) for a **Library Entry**, persisted so playback can resume after restart.
_Avoid_: Progress, bookmark, cursor

**Transcript**:
Timed text associated with a **Media Item** or **Library Entry** (captions/subtitles), optionally shown synced during playback.
_Avoid_: Lyrics (lyrics are music-specific and may be unavailable; treat as a future specialization of **Transcript**), captions, subtitles (implementation detail)

**History Record**:
An immutable log line of a past search (**Source URL** resolved) or **Download Job** outcome for the local **Profile**.
_Avoid_: Log, activity, event

**Profile**:
Local-only preferences and state on this device: defaults, **History Record**s, and **Playback Position**s. No cloud account.
_Avoid_: Account, user, identity
