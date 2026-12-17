**English** · [العربية](README.ar.md)

# Hirz (حِرز)

A private, encrypted vault for photos, videos, audio and files on Android. For personal use; it is not on Google Play.

> **Status: under development.** The design is written in [`PLAN.md`](PLAN.md) and the progress is tracked in [`PROGRESS.md`](PROGRESS.md). The list below describes what the app is designed to do, not everything that is finished today.

## What it is

You add files to Hirz and they stay **only inside the app, encrypted**. They do not appear in the phone's gallery or in other apps. Photos and videos have the highest priority, then audio, then general files.

## Designed features

- **Lock:** PIN and fingerprint, with a recovery key shown once at setup.
- **Tabs:** Photos, Videos, Audio, Files. Search by name or tag, sort, multi-select.
- **Organising:** albums, favorites, tags, and a 30-day trash.
- **Photo viewer:** zoom, swipe, slideshow (view only).
- **Video player:** plays straight from the encrypted file with instant seeking, speed 0.5x to 2x, a forward-skip button (85 s by default), double-tap ±10 s, remembered position, and SRT / VTT / ASS subtitles.
- **Audio player:** stops when the app goes to the background or the screen turns off.
- **Files tab:** built-in PDF reader; other file types can be exported.
- **Backup** to a folder you choose, with a recovery key.
- **No `INTERNET` permission**, no analytics, no ads.
- **Arabic and English** interface.

## Security design

- Files are encrypted with AES-256-GCM (Tink streaming AEAD), one random key per file.
- Keys are protected by the Android Keystore; the PIN key is derived with Argon2id.
- The details and the full security rules are in [`PLAN.md`](PLAN.md).

## Requirements

- Android 11 (API 30) or newer.
- Two build flavors: `prod` (`hirz.codx.app`) and `dev` (`hirz.codx.app.dev`).

## Build

```bash
./gradlew assembleProdDebug    # or assembleDevDebug
```

The `build.yml` workflow in `.github/workflows/` builds both APKs on GitHub Actions.

## License

MIT. See [LICENSE](LICENSE).
