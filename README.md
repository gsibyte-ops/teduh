# Teduh — Adzan Lock, Anti-Begadang & Al-Qur'an Tajwid

Aplikasi pendamping ibadah, kesehatan, dan disiplin harian lintas platform (**Windows Desktop** & **Android**) yang ringan, **100% offline-ready**, dan bertema **Optical Liquid Glass**.

## Unduh Rilis Resmi (`v1.0.2`)

Buka halaman **[Releases](https://github.com/gsibyte-ops/teduh/releases/latest)** untuk mengunduh:

| Platform | File | Ukuran | Catatan |
| --- | --- | --- | --- |
| **Windows 10/11 (64-bit)** | `Teduh-Setup-1.0.2-Windows-x64.exe` | 138.6 MB | Installer GUI native (default `D:\Teduh`, System Tray auto-start, uninstaller aman) |
| **Android 8.0+ (ARM 32/64-bit)** | `Teduh-1.0.2-Android.apk` | 40.9 MB | Ditandatangani dengan sertifikat rilis RSA 4096-bit, Mode Ringan 60fps bawaan (ramah RAM 4 GB) |
| **Verifikasi Integritas** | `SHA256SUMS.txt` | — | Checksum SHA-256 resmi kedua berkas |
| **Panduan & Lisensi** | `PANDUAN-INSTALASI-TEDUH.txt`, `LICENSE.txt` | — | Langkah instalasi lengkap & ketentuan penggunaan |

**Mirror Alternatif (Google Drive):** [Unduh Teduh v1.0.2 via Google Drive](https://drive.google.com/drive/folders/1eMFb6fI-rK6kKp6TObYXq2uPbW1Gsh5m?usp=sharing) — berkas identik; cocokkan SHA-256 di bawah.

## What's New in v1.0.2
Berdasarkan masukan penonton (`odyaditya45`) yang tinggal di zona WITA:
- **Deteksi lokasi otomatis via GPS** (Windows & Android), kota terdekat dicari offline (Haversine), tanpa mengirim koordinat ke server.
- **WIB / WITA / WIT akurat mengikuti koordinat**, bukan jam perangkat, termasuk batas rawan seperti Banyuwangi (WIB) vs Gilimanuk (WITA).
- **Dropdown kota tersinkron** dengan hasil GPS.
- **Anti adzan ganda**: jadwal sholat memakai satu sumber kebenaran sehingga adzan & Adzan Lock tidak terpicu dua kali.
- Kota baru: Palangka Raya, Palu, Kendari, Ternate, Sorong.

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
Get-FileHash .\Teduh-Setup-1.0.2-Windows-x64.exe -Algorithm SHA256
Get-FileHash .\Teduh-1.0.2-Android.apk -Algorithm SHA256
```

```text
6f6a53de93aef4ba557d921f97ed5cda7d87cb2f8bdf32e70cf7e2643d17f8e7  Teduh-Setup-1.0.2-Windows-x64.exe
7428322b3e8465e07458c032eb12e4cbf460d2a258315c9b8d844e1de57ff072  Teduh-1.0.2-Android.apk
```

Sidik jari sertifikat APK Android (`CN=Teduh`, RSA 4096-bit, SHA-256):
`33:31:BB:D8:6C:05:5D:EB:F2:9A:33:80:1E:05:C4:E2:A2:13:72:EB:75:B5:EE:D4:35:BD:43:D8:BD:45:32:B3`

## Catatan Pemasangan
- **Windows**: Karena installer belum memakai sertifikat Code Signing berbayar (EV), Windows SmartScreen mungkin menampilkan peringatan *"Windows protected your PC"*. Verifikasi hash SHA-256 terlebih dahulu, lalu klik **More info → Run anyway**.
- **Android**: Aktifkan izin pemasangan dari sumber tidak dikenal, lalu setelah terpasang buka tab **Atur** untuk mengaktifkan izin *Tampil di atas aplikasi lain*, *Alarm tepat waktu*, *Notifikasi*, dan *Tanpa pembatasan baterai*.

## Hak Cipta & Lisensi
**© 2026 @jbr.iel - Teduh. All Rights Reserved.**

Teduh adalah perangkat lunak berpemilik (*proprietary*). **Gratis untuk penggunaan pribadi & non-komersial.** Tanpa izin tertulis dari @jbr.iel, dilarang mengunggah ulang/menyebarkan ulang berkas, memodifikasi, melakukan rekayasa balik/dekompilasi, mengaku sebagai pemilik, atau menjual ulang Teduh. Silakan bagikan **tautan** resmi repo ini, bukan berkasnya.

Ketentuan lengkap (Indonesia & English): [LICENSE](LICENSE). Kerangka kerja & runtime sumber terbuka di dalamnya (Electron/Chromium, Flutter, dan paket pihak ketiga) tetap tunduk pada lisensinya masing-masing.
