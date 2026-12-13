# Layar

A Netflix-style web player for **your own videos**. It is one `index.html` with no build step,
served by nginx, which also lists your media folder so the page can build its rows. Nothing
is scraped or pulled from other streaming services.

- Rows from your folders: every top-level folder in the media folder becomes a row
  (`Movies/`, `Shows/My Show/Season 1/`, ...). Loose files go in **My Library**.
- Posters and subtitles: `poster.jpg` / `folder.jpg` in a folder, or `Movie Name.jpg` next to a
  video, becomes its picture. Otherwise Layar grabs a frame from the video.
  `Movie Name.en.vtt` next to a video is loaded as subtitles.
- Continue Watching and resume, My List, search, play-next in a row.
  Progress and My List are stored in each browser.
- **+ Files** plays videos from the device you're on, without uploading them.
- An **Open movies** row with Blender Foundation films (CC BY) streamed from Wikimedia Commons.
  Turn it off in Settings (⚙).

Keyboard: `Space`/`K` play-pause, `←`/`→` 10 s, `↑`/`↓` volume, `F` fullscreen, `M` mute,
`N` next, `Esc` back, `/` search.

## Run on charizard (Docker)

```bash
cd /mnt/storage/apps
git clone https://github.com/IT-Fadzly/streaming-app layar
cd layar
cp .env.example .env
nano .env            # MEDIA_DIR = the folder with your videos, LAYAR_PORT = 8106
docker compose up -d
```

Open **http://charizard:8106** at home, or from anywhere on your tailnet
(with MagicDNS on; otherwise use the server's `100.x` Tailscale IP).

The media folder is mounted read-only, so Layar can never change or delete your files.
Add videos to it and reload the page; no restart is needed.

Update after pushing changes:

```bash
cd /mnt/storage/apps/layar && git pull && docker compose up -d
```

Stop it: `docker compose down`.

### Which files play

Browsers play **MP4 (H.264 + AAC)** and **WebM** everywhere. MKV files play in Chrome and Edge
only when their codecs are browser-friendly. HEVC/x265, AC3 and DTS audio usually won't play.
Layar marks MKV files and tells you when a file can't be played. Convert those with:

```bash
ffmpeg -i "in.mkv" -c:v libx264 -crf 20 -preset medium -c:a aac -b:a 192k -movflags +faststart "out.mp4"
```

If you already run Jellyfin on the same folder, it can transcode those files on the fly.

### Optional: library.json

To add videos from other URLs on your network (or pick titles, rows and descriptions yourself),
list them in `library.json`:

```json
[
  { "title": "Holiday 2025", "row": "Family", "src": "media/Family/holiday.mp4",
    "poster": "media/Family/holiday.jpg", "description": "Langkawi trip",
    "subtitles": [{ "src": "media/Family/holiday.en.vtt", "lang": "en" }] }
]
```

The media folder and `library.json` can be used together.

## Run without Docker

From this folder, with your videos in `./media`:

```bash
python3 -m http.server 8106
```

Python's server has no folder listing in JSON, so in this mode Layar reads only `library.json`,
**+ Files**, and the Open movies row. Use Docker for automatic rows.

## Security

There is no login. Reach it only at home or over Tailscale, and don't port-forward it on
your router.
