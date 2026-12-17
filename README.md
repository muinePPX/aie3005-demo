# L1 · L2 · L3 demos

Static page for the poster QR code. It is a media-only page:

- **L1** — L1 comparison example (mix, target, Wiener, IBM, IRM)
- **L2** — L2 V2 Complex separation example (mix, speaker 1, speaker 2)
- **L3 · Self-recorded demo 1** — team video + input mix, left speaker, right speaker
- **L3 · Self-recorded demo 2** — team video + input mix, left speaker, right speaker

Each section has a demo video and the individual WAV recordings.

## Files

- `index.html` — the page.
- `assets/video/` — demo MP4s and poster frames. `l3-self-*.mp4` are the team's self-recorded videos.
- `assets/audio/` — mono 16 kHz, 16-bit PCM WAV.
- `assets/img/cuhk-shenzhen-logo.png` — header logo.
- `qr.html` — QR generator helper. It is not linked from `index.html`.
- `assets/js/qrcode.js` — vendored `qrcode-generator` (MIT, Kazuhiko Arase), used only by `qr.html`.

## Preview

From the repository root:

```bash
python -m http.server 8000 --directory listen
```

Open `http://localhost:8000/`.

## Deploy

Upload the contents of this folder (or the whole folder) to any public static host. The page must be reachable without a login. The QR should encode the public URL of the folder containing `index.html`, not `qr.html`.

## Make the poster QR

1. Deploy the page.
2. Open `https://your-host/.../qr.html` (the URL field is prefilled with the current folder URL).
3. Press **Generate QR** and download PNG or SVG.
4. Put the QR in the poster's **SCAN TO LISTEN** slot; keep a white quiet zone and test it on a phone before printing.

## Media notes

- L2 uses the 2-second LRS3 mixture.
- L1 uses the existing `outputs/l1_eval_cloud` example (`test-000000`).
- L3 uses the team's two self-recorded dual-speaker videos (`self_recorded_demo_1.mp4`, `self_recorded_demo_2.mp4`), processed end-to-end through the L3 P1-Warm model. The video audio is the normalized input mix; Left speaker and Right speaker are the separated outputs. The original files are in `展览演示视频/`.
- L1 and L2 demo videos are generated from the saved figures and corresponding WAVs. The L3 videos are the self-recorded clips.
- Audio is mono 16 kHz, 16-bit PCM, peak-normalized for playback.
