# JoiVis — Audio Visualizer Studio

Studio pembuatan video visualizer musik yang berjalan **penuh di browser** sebagai satu file `index.html` — tanpa backend, tanpa build step. Aplikasi dideploy sebagai **Cloudflare Workers static assets**.

Dibuat oleh Budijoi · 2026

## Fitur

- **Visualizer berlayer** — hingga beberapa layer sekaligus, 11 gaya (bars, round bars, LED, mirror, radial, radial spin, NCS pulse, DNA helix, wave, starburst, play bar), masing-masing dengan warna, posisi, skala, dan partikel sendiri (dust, sparkles, salju, neon confetti; jumlah, kecepatan, dan tombol acak per layer)
- **Layer teks** — maks. 3 layer, 10 font, efek (glow, neon, outline, shadow) dan animasi (pulse, float, shake, glitch). **Teks 1 terisi otomatis** dengan judul lagu (metadata ID3v2/ID3v1) atau nama file yang dibersihkan setiap audio dimuat
- **Lirik tersinkron** — editor LRC + modal sinkronisasi per baris (±0,5 dtk); mode karaoke normal, per kata, per huruf, dan scrolling; 6 efek font termasuk gradient animasi dan shadow 3D
- **Deteksi lirik AI** dengan dua jalur:
  - **Gemini** (API key sendiri, tersimpan hanya di browser)
  - **Ollama lokal** — deteksi otomatis model terinstall (`/api/tags`), pilih dari dropdown (model berkemampuan `audio` diprioritaskan dan diberi label), pilihan tersimpan
- **Background & overlay** — gambar latar dengan filter FX/dim/blur, serta overlay/logo dengan blending mode dan kontrol posisi/ukuran/opacity
- **Potong audio** — preset Full/10s/30s/60s/custom dengan fade-in & fade-out otomatis dan outro logo di 2 detik terakhir
- **Render video** — rekaman canvas + audio langsung via MediaRecorder (pilihan bitrate ekonomis–ultra), rasio 16:9 / 9:16 / 1:1, resolusi 720p/1080p
- **Konverter WebM → MP4** — FFmpeg.wasm (core single-thread) 100% lokal; output H.264/AAC CFR 30 fps yang kompatibel hampir semua pemutar dan platform sosial media, dengan 4 preset kualitas berpreset x264 cepat (`ultrafast`–`fast`) demi waktu encode yang jauh lebih singkat
- **SFX ambient** — 5 loop CC0 dari Freesound (hujan, angin, ombak, api, malam) dengan fallback sintetis bila CDN gagal, plus **upload SFX manual** (MP3/WAV/OGG/M4A, maks. 25 MB) yang ikut terekam saat render dan tersimpan persisten
- **Template project** — simpan seluruh susunan studio (layer, warna, teks, lirik, potongan, rasio, gambar BG/overlay, volume & SFX aktif) di IndexedDB dan terapkan lagi di project berikutnya
- **Demo lo-fi** bawaan untuk mencoba tanpa file

## Privasi & data

Semua pemrosesan berjalan di browser pengguna:

| Data | Disimpan di | Dikirim ke |
|---|---|---|
| Template & SFX unggahan | IndexedDB (`joivis_studio_v2`) | Tidak |
| API key Gemini, endpoint & model Ollama terpilih | localStorage | Tidak (selain pemakaian API itu sendiri) |
| File audio/video/gambar yang diedit | Memori sesi | Tidak — kecuali fitur deteksi Gemini (audio dikirim ke Google) atau Ollama (audio dikirim ke `localhost` milik user sendiri) |
| Konversi WebM → MP4 | Memori sesi (FFmpeg lokal) | Tidak |

Permintaan jaringan keluar hanya terjadi saat fitur terkait dipakai: font Google Fonts, ikon Font Awesome (cdnjs), audio Freesound (CDN), mesin FFmpeg.wasm (unpkg/jsDelivr, ±25 MB pada konversi pertama), dan API Gemini bila digunakan.

Kredit loop SFX bawaan CC0 dari Freesound — unfa, ERR0, kkenny101, NickTayloe, visionear.

## Menjalankan lokal

Tidak ada proses build. Cukup sajikan folder ini dengan server statis mana pun, misalnya:

```bash
# Python
python3 -m http.server 8000
# lalu buka http://localhost:8000

# atau lewat Wrangler (butuh Node >= 22)
npm install
npm run dev
```

Membuka `index.html` langsung dari file (`file://`) juga berfungsi, tetapi server lokal disarankan agar fetch ke Ollama/converter berperilaku konsisten.

### Deteksi lirik dengan Ollama lokal

1. Jalankan Ollama di mesin yang sama dengan browser: `ollama serve`
2. Agar browser boleh menghubungi `localhost:11434`, izinkan CORS bila perlu:
   ```bash
   OLLAMA_ORIGINS=* ollama serve
   ```
3. Di JoiVis tab **Lirik**, klik *Deteksi model terinstall*, lalu pilih model berkemampuan **audio** (label `AUDIO`, misalnya `gemma4`) → *Deteksi lirik dengan Ollama*.
4. Model teks murni (mis. `qwen2.5`, `llama3`) tidak bisa mendengar audio; UI memberi peringatan dan hanya model audio-capable yang direkomendasikan.

## Deploy ke Cloudflare Workers

Aplikasi adalah **static assets Workers** (`wrangler.toml` menunjuk direktori `.` sebagai assets, tanpa Worker script). File non-aplikasi dikecualikan lewat `.assetsignore`, sehingga yang terdeploy ke edge praktis hanya `index.html`.

### Lewat CLI

Butuh akun Cloudflare dan Node.js >= 22:

```bash
npm install
npx wrangler login
npm run check      # validasi sintaks & konsistensi HTML
npm run deploy     # wrangler deploy -> dapat URL *.workers.dev
```

### Otomatis dari GitHub (Workers Builds)

1. Push repo ini ke GitHub (lihat bagian berikutnya).
2. Di dashboard Cloudflare: **Workers & Pages → Create → Workers**, lalu hubungkan repo GitHub.
3. Atur build & deploy:
   - Build command: kosongkan (tidak ada build — atau isi `npm run check` bila ingin validasi sebelum deploy)
   - Deploy command: `npx wrangler deploy`
4. Setiap push ke `main` akan terdeploy otomatis. URL default berbentuk `https://joivis-studio.<akun>.workers.dev`.

Domain kustom (opsional): tambahkan domain pada Worker tersebut lewat menu **Settings → Domains & Routes** di dashboard Cloudflare.

> Nama Worker (`joivis-studio` di `wrangler.toml`) harus unik dalam satu akun. Ganti bila sudah dipakai nama lain. Repo menyertakan `.nvmrc` (Node 22) yang dipakai Wrangler versi terkunci — bila build environment Cloudflare memakai Node lebih lama, sesuaikan versi Node di pengaturan build atau naikkan di `.nvmrc`.

## Push ke GitHub

Folder ini belum berupa git repository. Untuk memulai:

```bash
git init -b main
git add .
git commit -m "JoiVis: audio visualizer studio (single-file, Cloudflare Workers ready)"
git remote add origin https://github.com/<username>/<repo>.git
git push -u origin main
```

Catatan: `Backup_*.tar.gz` dan artefak uji sudah dikecualikan oleh `.gitignore` — file backup lokal tidak akan ter-commit.

Workflow CI (`.github/workflows/ci.yml`) menjalankan `npm run check` pada setiap push/pull request: memvalidasi sintaks seluruh JavaScript inline, memastikan tidak ada `id` duplikat, dan mengecek semua referensi `getElementById` memiliki elemen pasangannya.

## Struktur repo

```
.
├── index.html            # Aplikasi lengkap (UI + seluruh logika, satu file)
├── wrangler.toml         # Konfigurasi Cloudflare Workers static assets
├── .assetsignore         # File yang tidak diunggah ke Cloudflare
├── package.json          # Script npm: dev / deploy / check (+ wrangler devDependency)
├── scripts/check.mjs     # Pemeriksaan sintaks & konsistensi (dipakai CI)
├── .github/workflows/ci.yml
├── LICENSE               # MIT
└── README.md
```

## Perintah yang tersedia

| Perintah | Fungsi |
|---|---|
| `npm run dev` | Jalankan Wrangler dev server lokal |
| `npm run deploy` | Deploy ke Cloudflare Workers |
| `npm run check` | Validasi `index.html` (sintaks JS, ID unik, referensi elemen) |

## Troubleshooting

- **Ollama tidak terhubung** — pastikan `ollama serve` berjalan, endpoint benar (`http://localhost:11434`), dan CORS diizinkan (`OLLAMA_ORIGINS=*` lalu restart Ollama).
- **Deteksi Ollama lama/tidak selesai** — gunakan model berkemampuan audio, file tidak terlalu panjang/besar (UI memberi peringatan di atas 25 MB), dan ingat model lokal memang bisa memakan waktu menit.
- **Render kosong/senyap di browser tertentu** — gunakan Chrome/Edge terkini; recording memakai `canvas.captureStream` + Web Audio yang tidak tersedia sama lengkapnya di semua browser.
- **Konverter gagal di perangkat lama** — FFmpeg.wasm butuh memori cukup; file sumber sangat besar (>300 MB) dapat ditolak/diingatkan oleh UI.
- **Encode terasa lambat** — core multi-thread FFmpeg.wasm dicoba (CDN maupun self-host, dengan/tanpa `-threads`, header COOP/COEP) tetapi encode-nya deadlock/hang di pengujian Chromium, sehingga sengaja tidak digunakan. Kecepatan diperoleh dari preset x264 yang lebih cepat; file panjang tetap butuh waktu menit di browser.
- **Halaman dari `file://`** — beberapa fetch (Ollama, CDN) lebih konsisten dari origin `http(s)://`; gunakan server lokal atau deploy Workers.

## Lisensi

MIT — lihat [LICENSE](LICENSE). Bebas dipakai, dimodifikasi, dan disebarluaskan; kredit kepada Budijoi dihargai.
