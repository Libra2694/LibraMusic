# Libra Music — Ad-Free Music Streaming & Synced Lyrics

> **Pemutar & streaming musik bebas iklan dengan lirik real-time, background playback, dan tampilan gelap Deep Obsidian.**
>
> *Developed by Libra Tech Team*

---

## Ringkasan Proyek (Bahasa Indonesia)

**Libra Music** adalah aplikasi streaming dan pemutar musik yang dibuat untuk pengalaman dengar yang nyaman, jernih, dan bebas dari gangguan iklan. Dibangun menggunakan **Flutter (Dart 3)** dengan dukungan **Android Background Audio Service**, kamu bisa memutar jutaan lagu lengkap dengan lirik karaoke yang berjalan otomatis, bahkan saat layar HP terkunci.

### Fitur Utama
1. **100% Bebas Iklan:** Putar musik sepuasnya tanpa jeda iklan audio atau banner pop-up yang mengganggu.
2. **Background Playback & Kontrol Layar Kunci:** Musik tetap jalan mulus saat kamu buka aplikasi lain atau matikan layar, lengkap dengan kontrol media di notifikasi Android.
3. **Lirik Real-Time Sinkron:** Lirik otomatis bergulir mengikuti detik lagu dengan penyorotan baris yang sedang dinyanyikan.
4. **Tema Deep Obsidian:** Tampilan gelap yang nyaman di mata dan lebih hemat baterai untuk layar AMOLED.
5. **Simpan Lokal & Cache Pintar:** Lagu favorit dan riwayat putar langsung tersimpan di perangkat tanpa perlu daftar atau login akun.
6. **Lapor Masalah Langsung dari Aplikasi:** Kirim laporan bug, kendala lagu, atau saran fitur langsung ke email developer lewat form di menu Pengaturan.
7. **Dukung Pengembang:** Dukungan sukarela tersedia lewat Saweria (QRIS / E-Wallet).

---

## Project Overview (English)

**Libra Music** is a clean, ad-free music streaming and playback app built for uninterrupted listening. Powered by **Flutter (Dart 3)** and an **Android Background Audio Service**, it lets you stream millions of tracks with real-time synchronized lyrics, even while multitasking or with your screen locked.

### Core Features
1. **100% Ad-Free:** No audio ads, pop-up banners, or commercial trackers.
2. **Background Playback & Media Controls:** Smooth playback with native Android notification and lock screen controls.
3. **Real-Time Synced Lyrics:** Karaoke-style lyrics that auto-scroll in sync with the track.
4. **Deep Obsidian Dark UI:** Comfortable dark theme designed for readability and AMOLED battery efficiency.
5. **Local-First Storage:** Favorites, playback history, and cache stay on your device—no account sign-up required.
6. **In-App Bug Reporting:** Send feedback or issue reports directly to the developer from the Settings menu.
7. **Community Support:** Optional developer support via Saweria (QRIS / E-Wallets).

---

## Screenshots

| Splash Screen | Beranda | Eksplor Genre | Player & Lirik |
| :---: | :---: | :---: | :---: |
| ![Splash](screenshots/splash.jpg) | ![Beranda](screenshots/home.jpg) | ![Eksplor](screenshots/explore.jpg) | ![Player](screenshots/player.png) |

| Koleksi Favorit | Pengaturan | Lapor Kendala | Tentang & Support |
| :---: | :---: | :---: | :---: |
| ![Koleksi](screenshots/collection.jpg) | ![Settings](screenshots/settings.jpg) | ![Report Bug](screenshots/report_bug.png) | ![About](screenshots/about.jpg) |

---

## Teknologi & Arsitektur

```mermaid
graph TD
    A[Flutter UI Layer - Deep Obsidian] --> B[State & Service Controllers]
    B --> C[Background Audio Service]
    B --> D[Cloud Audio Streaming Engine]
    B --> E[Synced Lyrics Engine]
    B --> F[Local Persistent Storage]
    B --> G[Direct Feedback Service]
    C --> H[Android Native Notification & MediaSession]
    
    style A fill:#00E676,stroke:#111,stroke-width:2px,color:#000
    style C fill:#4785FF,stroke:#333,stroke-width:2px,color:#fff
    style H fill:#E64A19,stroke:#333,stroke-width:2px,color:#fff
    style F fill:#9C27B0,stroke:#333,stroke-width:2px,color:#fff
```

* **UI Framework:** [Flutter](https://flutter.dev) (Dart 3)
* **Audio Engine:** Native Android Background Audio Service & MediaSession
* **Stream & Search Engine:** Cloud Audio Streaming & Search API
* **Lyrics Provider:** Real-Time Synchronized Lyrics Engine
* **Local Storage:** On-device Persistent Storage (Favorites, History, & Preferences)
* **Networking & Feedback:** Secure HTTPS REST API & Direct Feedback Service
* **Image Caching:** Smart Local Artwork Cache

---

## Download & Instalasi

Pilih salah satu link berikut untuk download APK siap pakai:
* **Web Portal Resmi (Rekomendasi):** [https://libra-portalweb.netlify.app/aplikasi/libra-music/](https://libra-portalweb.netlify.app/aplikasi/libra-music/)
* **GitHub Releases (Mirror & Changelog):** [https://github.com/Libra2694/LibraMusic/releases](https://github.com/Libra2694/LibraMusic/releases)

**Cara Pasang:**
1. Download file **`LibraMusic-v1.16.9.apk`** dari Web Portal atau GitHub Releases.
2. Buka file APK di HP Android, lalu izinkan instalasi dari sumber tidak dikenal (*Install from Unknown Sources*) jika diminta.
3. Selesai—aplikasi langsung bisa dipakai tanpa login.

### Spesifikasi
* **Platform:** Android (ARM64 / ARMv7 / x86_64)
* **Ukuran File:** ~51.5 MB
* **Versi Saat Ini:** `v1.16.9` (Release Build, Obfuscated)
* **Koneksi:** Perlu internet untuk streaming dan memuat lirik (daftar favorit & riwayat tersimpan lokal).

---

## Privasi & Keamanan

* **Tanpa Akun:** Tidak perlu daftar, login, nomor HP, atau akun Google.
* **Bebas Pelacak:** Tidak ada SDK iklan atau analitik pihak ketiga di dalam aplikasi.
* **Kebijakan Lengkap:** Baca di [PRIVACY_POLICY.md](PRIVACY_POLICY.md).

---

## Lisensi & Pengembang

* **Developer:** Libra Tech Team
* **Web Portal:** [https://libra-portalweb.netlify.app/aplikasi/libra-music/](https://libra-portalweb.netlify.app/aplikasi/libra-music/)
* **Repository:** [https://github.com/Libra2694/LibraMusic](https://github.com/Libra2694/LibraMusic)
* **Traktir Kopi / Support:** [https://saweria.co/libra2694](https://saweria.co/libra2694)
* **License:** [MIT License](LICENSE)
