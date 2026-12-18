# Teduh — Adzan Lock, Anti-Begadang & Al-Qur'an Tajwid

Aplikasi pendamping ibadah, kesehatan, dan disiplin harian lintas platform (**Windows Desktop** & **Android**) yang ringan, **100% offline-ready**, dan bertema **Optical Liquid Glass**.

## Unduh Rilis Resmi (`v1.0.0`)

Buka halaman **[Releases](https://github.com/gsibyte-ops/teduh/releases/latest)** untuk mengunduh:

| Platform | File | Ukuran | Catatan |
| --- | --- | --- | --- |
| **Windows 10/11 (64-bit)** | `Teduh-Setup-1.0.0-Windows-x64.exe` | ~138.6 MB | Installer GUI native (default `D:\Teduh`, System Tray auto-start, uninstaller aman) |
| **Android 8.0+ (ARM 32/64-bit)** | `Teduh-1.0.0-Android.apk` | ~40.7 MB | Ditandatangani dengan sertifikat rilis RSA 4096-bit, Mode Ringan 60fps bawaan (ramah RAM 4 GB) |
| **Verifikasi Integritas** | `SHA256SUMS.txt` | — | Checksum SHA-256 resmi kedua berkas |

## Fitur Utama
- **Adzan Lock & Suara Adzan 100% Offline**: Jadwal sholat akurat standar **Kemenag RI** (Subuh 20°, Isya 18°, Ashar Syafi'i, Ihtiyat +2 menit, Imsak −10 menit). Suara Adzan Subuh khusus (*Mishary Rashid Al-Afasy* dengan *"Ash-shalatu khairum minan naum"*) & Adzan Reguler (*Makkah*). Tetap bersuara walau lock dimatikan atau dibuka darurat.
- **Anti-Begadang Berbasis Subuh**: Hitung jam tidur ideal/minimum berdasarkan waktu Subuh besok di lokasi Anda.
- **Al-Qur'an Utsmani Tajwid Warna + Voice Pack Offline**: 114 surah (6.236 ayat), Tajwid warna Mushaf Madinah, terjemahan Kemenag RI, terjemahan per kata, dan unduh murottal per surah (3 Qari) untuk diputar offline.
- **Doa & Dzikir Sahih**: Doa setelah adzan, doa sebelum tidur, dzikir pagi/petang, dan doa harian lengkap dengan rujukan hadits.
- **Pengingat Kesehatan & Sunnah**: Minum air (termasuk pola 2-4-2 saat Mode Puasa), jadwal makan/sahur/berbuka, istirahat mata 20-20-20 (6 meter), berdiri/peregangan, serta pengingat Dhuha, Al-Kahfi Jumat, dan Ayyamul Bidh.
- **Rutinitas Pagi & Malam (Opsional)**: Bawaan nonaktif saat instalasi baru; dapat diaktifkan dan diatur bebas per hari (Senin–Minggu).

## Verifikasi Integritas File (SHA-256)
Setelah mengunduh, cocokkan hash berkas dengan `SHA256SUMS.txt`:

```powershell
# Windows (PowerShell)
Get-FileHash .\Teduh-Setup-1.0.0-Windows-x64.exe -Algorithm SHA256
Get-FileHash .\Teduh-1.0.0-Android.apk -Algorithm SHA256
```

## Catatan Pemasangan
- **Windows**: Karena installer belum memakai sertifikat Code Signing berbayar (EV), Windows SmartScreen mungkin menampilkan peringatan *"Windows protected your PC"*. Verifikasi hash SHA-256 terlebih dahulu, lalu klik **More info → Run anyway**.
- **Android**: Aktifkan izin pemasangan dari sumber tidak dikenal, lalu setelah terpasang buka tab **Atur** untuk mengaktifkan izin *Tampil di atas aplikasi lain*, *Alarm tepat waktu*, *Notifikasi*, dan *Tanpa pembatasan baterai*.
