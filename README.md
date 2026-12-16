# L1 · L2 · L3 demos

Static page for the poster QR code. It is a media-only page:

- **L1** — L1 comparison example (mix, target, Wiener, IBM, IRM)
- **L2** — L2 V2 Complex separation example (mix, speaker 1, speaker 2)
- **L3** — L3 LRS3 query-switch example (mix, query A, query B)
- **L3 real room** — REAL-2MIX example 003965 (mix, query 1, query 2)

Each section has a demo video (figure + audio sequence) and the individual WAV recordings.

## Files

- `index.html` — the page.
- `assets/video/` — demo MP4s and poster frames.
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

- L2 and L3 use the same 2-second LRS3 mixture.
- L1 uses the existing `outputs/l1_eval_cloud` example (`test-000000`).
- The L3 real-room clip is REAL-2MIX example 003965.
- The demo videos are generated from the saved figures and the corresponding WAVs. The L3 demo video is a query-switch visualization; if a self-recorded L3 lip/duo video is available, replace `assets/video/l3-demo.mp4` (and its poster frame) with it.
- Audio is mono 16 kHz, 16-bit PCM, peak-normalized for playback.
