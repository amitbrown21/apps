# Lyrics Downloader

[Lyrics Downloader](https://github.com/amitbrown21/lyrics-downloader) scans a music library and saves synced .lrc lyrics next to every track that is missing them, on a schedule. The engine is the headless core of [synced-lyrics-downloader](https://github.com/amitbrown21/synced-lyrics-downloader).

The first scan starts at install time, then repeats every **Scan Interval** hours. Tracks that already have a .lrc file are skipped. Lyrics come from Lrclib, Musixmatch, Megalobiz and NetEase and are written as Track Name.lrc beside the .mp3 or .flac file. The web console shows the last scan result, each track's state, the log and has fetch buttons for single tracks, albums, artists, or all missing tracks.

Set **Music Storage** to your music library (choose Host Path and select the existing dataset) and set **User ID** and **Group ID** to the owner of that dataset, so the written files get the right owner. **Parallel Lookups** is how many tracks are checked at once; 4 is the default and 1 checks them one at a time. **Web UI Token** adds a password to the console, leave it empty only on a trusted LAN.
