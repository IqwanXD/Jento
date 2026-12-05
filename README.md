<p align="center">
  <img src="app/src/main/res/mipmap-xxxhdpi/ic_launcher.png" width="128" alt="Ikon Jento">
</p>

<h1 align="center">Jento (JetEditor)</h1>

<p align="center">
  <b>Editor kode dan mini IDE Android yang dibuat supaya mudah dipakai, langsung dari HP.</b>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-4CAF50" alt="License"></a>
  <img src="https://img.shields.io/badge/platform-Android-3DDC84" alt="Platform">
  <img src="https://img.shields.io/badge/minSdk-21-3DDC84" alt="Min SDK">
  <a href="https://github.com/IqwanXD/Jento/releases"><img src="https://img.shields.io/github/downloads/IqwanXD/Jento/total?color=dfb317" alt="Downloads"></a>
  <a href="https://github.com/IqwanXD/Jento/stargazers"><img src="https://img.shields.io/github/stars/IqwanXD/Jento?style=social" alt="Stars"></a>
</p>

---

## Tentang

Jento lahir dari satu tujuan sederhana: **membuat coding di Android terasa mudah**. Tidak perlu laptop, tidak perlu setup rumit. Buka aplikasi, buat proyek, tulis kode, lihat hasilnya, lalu bangun APK.

Seluruh kode dan arsitekturnya dibuat dari awal oleh [@IqwanXD](https://github.com/IqwanXD). Tampilan antarmukanya terinspirasi dari **Sketchware Nightly**, sebatas gaya visual dan tata letak. Tidak ada kode yang disalin dari proyek tersebut.

---

## Fitur

- **Editor kode ringan**: nomor baris, gutter, dan kursor yang nyaman untuk layar sentuh.
- **Syntax highlighting**: mendukung Java, Gradle, HTML, CSS, JavaScript, JSON, XML, dan lainnya.
- **Live preview**: pratinjau HTML, layout XML, dan Markdown yang berjalan offline.
- **Cetak biru**: lihat kotak dan ID setiap view di atas layout secara realtime.
- **Pohon file**: drawer di sisi kiri untuk membuat, mengganti nama, dan menghapus file atau folder.
- **JetAgent**: asisten AI di panel kanan. Mendukung Gemini, Anthropic, OpenAI, OpenRouter, dan provider custom. Kamu memasukkan API key sendiri di pengaturan.
- **Build APK**: kompilasi dengan ECJ, dexing D8/R8, dan notifikasi progres build.
- **Keystore dan signing**: buat keystore dan tanda tangani APK dari dalam aplikasi.
- **Dependensi Maven**: resolusi dependensi otomatis saat build.
- **Backup proyek**: simpan cadangan proyek dengan format yang bisa dipilih.
- **Tema Material 3**: mode gelap dan terang, dengan aksen yang bisa diatur.
- **Banyak bahasa**: Indonesia, English, 中文, Deutsch, Français, हिन्दी, 日本語, Português, Русский, Türkçe. Bahasa tambahan bisa dimuat dari file JSON.

---

## Tampilan

> Tambahkan screenshot ke folder `docs/` lalu ganti baris di bawah.

| Editor | Preview | JetAgent |
|:---:|:---:|:---:|
| `docs/editor.png` | `docs/preview.png` | `docs/jetagent.png` |

---

## Instalasi

1. Buka halaman [Releases](https://github.com/IqwanXD/Jento/releases) dan unduh APK terbaru.
2. Izinkan pemasangan dari sumber tidak dikenal di pengaturan Android.
3. Pasang APK, lalu buka Jento.

> Jento membutuhkan izin akses penyimpanan untuk membaca dan menyimpan proyek.

---

## Build dari Sumber

Kebutuhan: Android SDK dengan `compileSdk 33`, JDK yang sesuai dengan Android Gradle Plugin proyek, dan Git.

```bash
git clone https://github.com/IqwanXD/Jento.git
cd Jento
./gradlew assembleDebug      # APK debug
./gradlew assembleRelease    # APK release
```

Hasil APK ada di `app/build/outputs/apk/`. Di Windows, gunakan `gradlew.bat`.

---

## Struktur Singkat

```text
app/src/main/
├── java/ru/jet/editor/
│   ├── activity/    # ProjectActivity, SettingActivity, DownloaderActivity
│   ├── container/   # Bottom sheet: build, proyek, keystore, pengaturan preview
│   └── core/        # Editor, preview, compiler, tema, komponen UI
├── assets/          # Bahasa, aturan syntax, konfigurasi build, font
└── res/             # Layout, drawable, ikon, nilai
```

---

## Kontribusi

Ide, laporan bug, dan pull request sangat diterima.

1. Fork repositori ini.
2. Buat branch: `git checkout -b feature/nama-fitur`.
3. Commit: `git commit -m "Add: nama fitur"`.
4. Push dan buka Pull Request.

Laporkan bug atau usulan lewat [Issues](https://github.com/IqwanXD/Jento/issues).

---

## Lisensi

Dirilis di bawah [MIT License](LICENSE). Kalau kamu memakai atau mendistribusikan ulang Jento, mohon tetap mencantumkan hak cipta dan tautan ke repositori asli sebagai bentuk penghargaan kepada pembuatnya.

---

## Pembuat

**IqwanXD**: pembuat dan pengelola Jento.
[GitHub](https://github.com/IqwanXD)

---

<p align="center">
  Kalau Jento membantumu, beri bintang di GitHub. Itu sangat berarti. ⭐
</p>
