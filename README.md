# Pulso Wave (Pilot Alpha)

**Offline Android music player & pocket DSP audio studio.**  
Built for listeners who keep local music libraries and want studio-grade speed/pitch shifting, BPM-aware *Slowed + Reverb*, and audio tools — with **zero ads, zero trackers, and zero network permissions**.

> **Languages supported:** English · Español · Português (BR) — switchable anytime inside **Settings → Appearance → Language**.

---

## Highlights
## Screenshots

* **Dual Time-Stretch & Pitch Engine:** Real-time independent speed and pitch control powered by **Sonic** and **Signalsmith** (with formant preservation).
* **Adaptive Slowed + Reverb:** Analyzes track BPM to suggest musical slowdowns paired with **Plate / FDN reverb** (`RT60`, predelay, mix).
* **Full Audio Lab:** 9-band equalizer, limiter, Audio Rack, A–B loops, markers, audio reverse, and procedural ambiences.
* **Offline Audio Export:** Render processed tracks to **WAV, AAC, or FLAC** via Android's Storage Access Framework (SAF).
* **Library & Utility Tools:** Compact customizable library, queue management, local tag/metadata editor (*Pulso Metadata*), smart cleanup, artwork tools, and WAV recorder.
* **Portable Local Backups:** Export and restore playlists, favorites, and settings in a single `.pulsowave` file you fully control.
* **Privacy by Design:** **0 network permissions** (no `INTERNET`, no `ACCESS_NETWORK_STATE`). Everything runs 100% on-device.
* 
## Screenshots

<p align="center">
  <img src="./screenshots/player.jpeg" width="220" alt="Player" />
  <img src="./screenshots/presets.jpeg" width="220" alt="Presets and DSP" />
  <img src="./screenshots/ambience.jpeg" width="220" alt="Procedural Ambiences" />
  <img src="./screenshots/library.jpeg" width="220" alt="Compact Library" />
</p>

---

## Download (Pilot Alpha)

Download the latest signed APK from the **[Releases](https://github.com/pierocovarrubias/pulso-wave-releases/releases)** page.

* **Requirements:** Android 11+ (API 30+), `arm64-v8a` or `armeabi-v7a`
* **Package ID (Pilot):** `dev.pulsolocal.android.pilot`
* **Size:** ~17 MB

### Verify APK Integrity (Optional)

Every release includes a `SHA256SUMS.txt` file. The official **Pulso Wave Pilot** signing certificate SHA-256 fingerprint is:

```text
4315369f0f0f64af131bf063195f35cfd49cea07df52c041d3b20d50f665eeaa
```

*(Because this is an independent alpha build distributed outside Google Play, Android / Play Protect may show an "Unknown app" prompt on first install. You can inspect permissions before installing: Pulso Wave Pilot requests zero internet access.)*

---

## Looking for Testers / Feedback

We are actively testing **Pulso Wave Pilot** across different Android devices and versions (Android 11–15) before moving to Google Play. Feedback is especially welcome on:

* Bluetooth headphones / car audio controls & audio focus behavior
* Lock screen media controls (light and dark themes)
* Signalsmith / Adaptive Slowed + Reverb audio quality on your tracks
* UI layout or translation tweaks in English, Spanish, or Portuguese

Found a bug or have a suggestion? **[Open an Issue](https://github.com/pierocovarrubias/pulso-wave-releases/issues/new?template=bug_report.md)** with your phone model and Android version.

---

## Privacy & License

* **Privacy Policy:** Read [PRIVACY.md](./PRIVACY.md)
* **License:** Proprietary freeware (*All Rights Reserved*). This repository distributes compiled release binaries and documentation only; source code is not public. Third-party open-source licenses are bundled inside the APK (`assets/licenses/`).

---

*Español: Reproductor de música offline y estudio DSP para Android (Slowed + Reverb, Nightcore, Signalsmith/Sonic, exportación WAV/AAC/FLAC y respaldos `.pulsowave`) con 0 permisos de red. Descarga el APK en [Releases](https://github.com/pierocovarrubias/pulso-wave-releases/releases).*  
*Português: Reprodutor de música offline e estúdio DSP para Android (Slowed + Reverb, Nightcore, Signalsmith/Sonic, exportação WAV/AAC/FLAC e backups `.pulsowave`) com 0 permissões de rede. Baixe o APK em [Releases](https://github.com/pierocovarrubias/pulso-wave-releases/releases).*
