# Muse for Quest

**The first Meta Quest client for the Muse AI assistant — built because no official VR client exists.**

Muse ships for iOS, Android, web, and Mac. There is no Muse app for VR. So we built one.

Muse for Quest is a sideloadable Android app (package `com.fordproductions.musequest`) that puts Muse inside the headset as a floating panel — voice and text chat while you play — paired with a **wireless live-view bridge** so the agent can watch your gameplay in near-real time and help debug VR mods live, while the player stays **untethered**.

Built November 27, 2026 by **Ford Productions** (Jean Rodriguez Morales, [@1915rising](https://github.com/1915rising)).

## Why

The point was never just "chat in a headset." The point is a live test loop:

1. The player tests a VR mod in-headset.
2. The Muse agent sees what the player sees, live, over Wi-Fi.
3. They talk about it in real time — what broke, what changed, what to fix next.

No cable. The player plays standing, full-force, in a small room. A link cable is a hazard, not a workflow.

## What it is

- **The app** — an Android WebView wrapper (Muse / Stream / Reload / Back toolbar, WebRTC mic/camera permissions for voice, HTML5 fullscreen video, file-upload chooser) with a keep-alive foreground service so the panel survives alongside immersive games.
- **The bridge** — laptop-side scripts: a Wi-Fi frame loop (one-eye crop, ~1 s pulls over a persistent SSH tunnel), status checks, and the v1.3 live-video stream pipeline (adb screenrecord → ffmpeg decode).
- **The design** — Meta's native casting could not be used (it requires signing into the headset's Meta account on a new surface); the account-independent adb bridge is the route that works.

**This repo is the public record of the project. The source code is not published here — it stays with Ford Productions.**

## Status

- **v1.0** — WebView wrapper built, signature-verified, sideloaded via adb. Working in-headset.
- **v1.1** — Keep-alive foreground service; the Muse process stays alive while immersive games run, voice chat concurrent with gameplay.
- **v1.2** — Wireless proven: adb over Wi-Fi, frame loop on the Wi-Fi connection, cable physically unplugged mid-session and the live view kept flowing. Pull latency cut from ~3 s to ~1 s.
- **v1.3 (in progress)** — True continuous video: H.264 screenrecord stream decoded on the laptop, replacing snapshot pulls with a near-live feed.

## Honest limitations

- The live view is a bridge, not magic: the agent's view runs about 1–3 seconds behind the player on v1.2. v1.3 exists to close that gap.
- Wi-Fi adb resets when the headset fully reboots; it needs the cable once, for about ten seconds, to re-enable.
- This is an unofficial project. It is not affiliated with or endorsed by Meta or the Muse team. It wraps the public muse.ai web app.

## Rights

Copyright © 2026 Jean Rodriguez Morales / Ford Productions. **All rights reserved.**

Muse for Quest was designed and built by Ford Productions, first working version November 27, 2026. This repository and its commit history are the public timestamp of that work. The source code is proprietary and is not licensed for use, copying, or distribution.
