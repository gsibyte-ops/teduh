# Kebijakan Keamanan & Privasi — Teduh

Teduh dirancang dengan prinsip **offline-first** dan **zero telemetry**:

## Privasi Data
- **Tidak ada pelacakan, iklan, atau analitik.**
- Pengaturan, catatan ibadah, riwayat minum air, dan bookmark Al-Qur'an disimpan **100% lokal di perangkat Anda** (tidak dikirim ke server mana pun).
- Koneksi internet (HTTPS strict) hanya digunakan saat Anda memilih:
  1. Mendeteksi lokasi otomatis (GPS / reverse-geocode OpenStreetMap Nominatim / IP lookup fallback).
  2. Mengunduh teks surah tambahan (`api.quran.com` / `equran.id`) atau Voice Pack murottal (`mirrors.quranicaudio.com` / `everyayah.com` / `audio.qurancdn.com`).

## Pengamanan Aplikasi
- **Windows Desktop (Electron)**:
  - `contextIsolation: true`, `nodeIntegration: false`, `sandbox: true`, `webSecurity: true`, `webviewTag: false` di seluruh jendela.
  - Content Security Policy (CSP) ketat (`default-src 'self'; script-src 'self'; connect-src 'none'; object-src 'none'; base-uri 'none'`).
  - Verifikasi pengirim IPC per-halaman, sanitasi skema pengaturan penuh, streaming byte-cap + allowlist host HTTPS, dan pemanggilan binary sistem via path absolut `System32`.
  - Installer & Uninstaller dilengkapi proteksi Zip-Slip, pemblokiran root/folder sistem Windows, dan penghapusan selektif file aplikasi tanpa penghapusan rekursif buta.
- **Android (Flutter + Kotlin)**:
  - APK rilis ditandatangani dengan sertifikat rilis **RSA 4096-bit** (APK Signature Scheme v2).
  - R8 code shrinking & resource shrinking aktif.
  - `allowBackup="false"`, `usesCleartextTraffic="false"`, `network_security_config.xml` memblokir seluruh lalu lintas HTTP tak terenkripsi.
  - Seluruh komponen internal (`TeduhLockService`, `LockAlarmReceiver`, `LockOverlayActivity`) berstatus `android:exported="false"` (anti intent-spoofing), seluruh `PendingIntent` memakai `FLAG_IMMUTABLE`.
  - Akses pemutar audio murottal dibatasi ketat hanya ke direktori `filesDir/quran_audio/` berekstensi `.mp3`.

## Sidik Jari Sertifikat Rilis Android (`CN=Teduh`)
```text
SHA-256: 33:31:BB:D8:6C:05:5D:EB:F2:9A:33:80:1E:05:C4:E2:A2:13:72:EB:75:B5:EE:D4:35:BD:43:D8:BD:45:32:B3
```
