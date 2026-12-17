# Diesel Common Rail Simulator

Simulator 3D interaktif sistem **common rail** pada mesin diesel 6 silinder segaris, dibangun dengan [Three.js](https://threejs.org/). Ikuti aliran bahan bakar dari tangki, melewati filter dan pemisah air, pompa tekanan tinggi, rail bersama, sampai enam injektor solenoid yang menyemprot bergantian mengikuti urutan 1-5-3-6-2-4.

![Screenshot simulator](assets/screenshot.png)

## Fitur

- **Model 3D orisinal** mesin diesel 6 silinder segaris: penutup katup perak memanjang, pipa intake hitam besar melengkung, pulley poros engkol yang berputar, rumah flywheel, turbocharger, filter oli, dan filter bahan bakar.
- **Blok semi transparan** sehingga piston, stang piston, dan poros engkol terlihat bergerak.
- **Animasi aliran bahan bakar** berupa partikel: tangki → filter/pemisah air → pompa tekanan tinggi → rail bersama → injektor, lengkap dengan jalur balik ke tangki.
- **Semprotan injektor** bergantian mengikuti urutan 1-5-3-6-2-4, dengan indikator silinder S1–S6.
- **Tur 8 langkah berbahasa Indonesia** yang memindahkan kamera dan menyorot komponen yang sedang dibahas.
- **Narasi opsional** memakai Web Speech API (`id-ID`) dari perangkat pengguna — tanpa file audio.
- **Slider putaran mesin** (600–2.400 rpm) dan **gauge tekanan rail** ilustrasi sampai kisaran 1.600 bar.
- **Label komponen** yang bisa dinyalakan/dimatikan, kamera orbit (seret, roda tetikus, cubit), dan mode putar otomatis.
- Responsif untuk desktop dan ponsel.

## Menjalankan secara lokal

Simulator ini satu file HTML mandiri. Three.js dimuat dari CDN, jadi butuh koneksi internet saat pertama dibuka.

Cara paling sederhana: buka `index.html` langsung di browser.

Atau jalankan server lokal:

```bash
# Python 3
python3 -m http.server 8000
# lalu buka http://localhost:8000
```

```bash
# Node.js
npx serve .
```

## Publikasi dengan GitHub Pages

1. Buat repositori baru di GitHub, misalnya `diesel-common-rail-simulator`.
2. Unggah isi folder ini ke branch `main`.
3. Buka **Settings → Pages**, pilih **Deploy from a branch**, branch `main`, folder `/ (root)`, lalu simpan.
4. Simulator akan tersedia di `https://<username>.github.io/diesel-common-rail-simulator/`.

## Catatan edukasi

Proyek ini adalah **ilustrasi edukasi**. Model 3D-nya orisinal, dibangun dari pengamatan bentuk umum mesin diesel truk, tanpa logo dan tanpa nama merek. Bentuk komponen, posisi rail dan injektor, serta angka tekanan disederhanakan agar mudah dipahami — bukan gambar teknik dan bukan spesifikasi resmi pabrikan mana pun. Jangan gunakan sebagai acuan perbaikan mesin sungguhan; selalu ikuti manual servis resmi untuk pekerjaan bengkel.

## Struktur proyek

```
diesel-common-rail-simulator/
├── index.html          # simulator lengkap (HTML + CSS + JavaScript)
├── assets/
│   └── screenshot.png  # tangkapan layar untuk README
├── README.md
├── LICENSE
└── .gitignore
```

## Project kecil lainnya

Aku lagi rutin bikin project kecil dan share di sini, kalau mau follow
sangat dipersilakan: [@augustcious](https://www.threads.com/@augustcious)

## Lisensi

MIT — lihat [LICENSE](LICENSE).
