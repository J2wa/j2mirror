# ACES Video Annotation Studio

[work.acesintelligence.xyz](https://work.acesintelligence.xyz) is a browser-based workspace for manually annotating video and audio. Open a local media file, pause or seek to a moment, enter a note, and add the annotation at the current playback time. Export `aces-annotations.json` to share the notes and timestamps.

Media plays from a local browser URL. Drafts are stored in the current browser and site for the selected file. Export a copy before clearing browser data or switching devices.

## Run locally

```sh
python3 -m http.server 8000
```

Open `http://localhost:8000/aces-video.html`. The studio itself requires only a modern browser.

## Vercel deployment

Use the existing `aces-video-studio` project in the `aces-intelligence` team, with the repository root as the project root and the **Other** framework preset. [vercel.json](vercel.json) publishes [aces-video.html](aces-video.html) as `dist/index.html`. The deployed studio uses no server, environment variables, or external API.

[index.html](index.html) and [aces_video.py](aces_video.py) are separate Beatpulse access tools. The Python launcher opens Beatpulse in a dedicated Edge or Chrome profile.
