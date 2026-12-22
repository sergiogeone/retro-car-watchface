# Retro Car — Wear OS watch face

![Retro Car watch face on a OnePlus Watch 3](docs/portfolio.png)

A fan-made Wear OS watch face that brings the Street Fighter II bonus-stage
car to your wrist: pixel-art background, chunky arcade digits for the time,
and a small date line underneath.

Built with the declarative **Watch Face Format (v1)** — no code, just XML
and images — and tested on a **OnePlus Watch 3** (Wear OS 5).

## Install

1. Download `retro-car-watchface.apk` from this repository (or from Releases).
2. Sideload it to your watch, e.g. with [Wear Installer 2](https://play.google.com/store/apps/details?id=org.freepoc.wearinstaller2)
   over Wi-Fi, or with `adb install retro-car-watchface.apk`.
3. On the watch, long-press the current face and pick **Retro Car**.

Note: on OnePlus watches, third-party faces only run in Smart mode and can
reduce battery life by a day or two, more with always-on display enabled.

## What's inside

- `res/raw/watchface.xml` — the Watch Face Format definition (scene, digits, date).
- `res/drawable-nodpi/` — background, pixel digits `0–9`, colon and preview.
- `res/font/press_start_2p.ttf` — [Press Start 2P](https://fonts.google.com/specimen/Press+Start+2P) for the date.
- `AndroidManifest.xml` — watch-face package declaration (`dev.geone.retrocar.watchface`).

## Build it yourself

The APK is a plain resource package; no Gradle needed:

```sh
aapt2 compile --dir res -o build/res.zip
aapt2 link -o build/unsigned.apk -I $ANDROID_HOME/platforms/android-34/android.jar \
  --manifest AndroidManifest.xml build/res.zip
zipalign -f 4 build/unsigned.apk build/aligned.apk
apksigner sign --ks your.keystore --out retro-car-watchface.apk build/aligned.apk
```

## Disclaimer

Unofficial fan project, made for personal use and shared for portfolio
purposes. Street Fighter and the bonus-stage artwork belong to Capcom;
this project is not affiliated with or endorsed by Capcom or OnePlus.
