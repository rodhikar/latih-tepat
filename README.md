# Latih Tepat

Aplikasi web untuk latihan gym mandiri dan untuk personal trainer: asesmen klien (A–H), program latihan otomatis, kardio, meal plan 7 hari berbasis AKG, dan catatan progres (grafik serta foto before/after). Tersedia dalam dua bahasa (Indonesia/English), mode terang/gelap, dan bisa dipasang di layar utama HP (PWA manifest).

---

## 1. Teknologi

| Bagian | Isi |
|---|---|
| Framework | **Tidak ada.** HTML, CSS, dan JavaScript murni (vanilla) dalam satu file `index.html` |
| Build tool | Tidak perlu. Tidak ada `package.json`, `npm install`, atau proses build |
| Dependensi pihak ketiga | Hanya font **Plus Jakarta Sans** dari Google Fonts (CDN) |
| Backend / API | Tidak ada |
| Database | `localStorage` di browser pengguna (lihat bagian 5) |
| Environment variables | Tidak ada yang dibutuhkan |
| Routing | Satu halaman (single-page). Perpindahan menu diatur oleh state JavaScript, bukan URL |

## 2. Struktur file

```
.
├── index.html            # seluruh aplikasi (HTML + CSS + JS + kamus terjemahan)
├── manifest.json         # PWA manifest (nama, warna, ikon)
├── icon-192.png          # ikon aplikasi
├── icon-512.png          # ikon aplikasi (maskable)
├── apple-touch-icon.png  # ikon untuk iPhone/iPad
├── img/                  # 138 foto gerakan (<id>-0.jpg = posisi awal, <id>-1.jpg = posisi akhir), ±4,3 MB
├── vercel.json           # konfigurasi Vercel (header keamanan & cache)
├── .gitignore
└── README.md
```

## 3. Menjalankan secara lokal

Aplikasi harus dibuka lewat server lokal, bukan dengan klik dua kali `index.html`. Alasannya: di `file://` browser membatasi beberapa fitur, misalnya manifest dan penyimpanan.

Pilih salah satu cara, jalankan dari folder project:

**Node.js (disarankan, sama dengan Vercel):**
```bash
npx serve .
```
Buka alamat yang ditampilkan (biasanya http://localhost:3000).

**Vercel CLI (paling mirip production, ikut membaca `vercel.json`):**
```bash
npm i -g vercel
vercel dev
```

**Python:**
```bash
python -m http.server 5173
```
Buka http://localhost:5173.

Tidak ada langkah instalasi lain.

## 4. Konfigurasi

Tidak ada file `.env` dan tidak ada kunci API. Pengaturan yang bisa diubah langsung di kode:

| Yang diubah | Lokasi di `index.html` |
|---|---|
| Video YouTube per gerakan | konstanta `VID` (`id: ['ID_VIDEO', 'Nama kanal']`) |
| Daftar gerakan yang punya foto | konstanta `EXPH` (nama file di `img/`) |
| Daftar latihan, kardio, makanan | konstanta `LIB`, `CARD`, `FOODS` |
| Terjemahan English | blok `ENS` (format `Teks Indonesia⇒English`) dan `ENR` (aturan regex) di bagian akhir skrip |
| Nama, warna, ikon aplikasi | `manifest.json` dan tag `<meta name="theme-color">` |

## 5. Data & privasi

- Semua data pengguna (profil, asesmen, log latihan, foto progres, preferensi bahasa/tema) disimpan di **localStorage browser pengguna**:
  - `racik.v1`: profil dan log
  - `racik.photos`: foto progres yang sudah dikecilkan
  - `racik.sess`: sesi latihan yang sedang berjalan
  - `lt.lang`, `lt.theme`: preferensi tampilan
- Data **tidak dikirim ke server mana pun**, sehingga:
  - Data tidak pindah antar-perangkat atau antar-browser.
  - Data hilang bila pengguna menghapus data situs atau memakai mode incognito.
  - Kapasitas localStorage sekitar 5 MB per situs. Foto sudah dikompres (±60 KB), tapi penggunaan bertahun-tahun bisa penuh.
- Kode sinkronisasi akun (`window.claude.use('db')`) hanya aktif saat aplikasi berjalan sebagai artifact di claude.ai. Di Vercel bagian ini otomatis dilewati dan aplikasi memakai localStorage saja, tanpa error.

## 6. Deploy ke Vercel

Project ini adalah situs statis: tidak perlu build command dan tidak perlu environment variable.

### Opsi A: lewat GitHub (disarankan)
1. Buat repository baru di GitHub, lalu upload semua file di atas, termasuk folder `img/`.
2. Di https://vercel.com, pilih **Add New… → Project → Import** repository tersebut.
3. Pengaturan:
   - **Framework Preset:** `Other`
   - **Build Command:** kosongkan
   - **Output Directory:** kosongkan (root, `.`)
   - **Install Command:** kosongkan
   - **Environment Variables:** tidak ada
4. Klik **Deploy**. Setiap push ke branch utama otomatis membuat deploy baru.

### Opsi B: lewat Vercel CLI
```bash
npm i -g vercel
vercel           # deploy preview
vercel --prod    # deploy production
```

### Domain sendiri
Vercel → Project → **Settings → Domains** → tambahkan domain, lalu ikuti instruksi DNS. HTTPS otomatis.

### Yang diatur oleh `vercel.json`
- Header keamanan:
  - `Content-Security-Policy`: hanya mengizinkan file sendiri dan Google Fonts.
  - `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`, `Strict-Transport-Security`.
  - `frame-ancestors 'none'`: situs tidak bisa disematkan di situs lain.
- Cache:
  - Foto di `img/` disimpan 1 tahun. Jika mengganti foto, **ganti juga nama filenya**.
  - `index.html` dan `manifest.json` selalu dicek ulang, jadi update langsung terlihat.

Jika nanti menambah layanan luar (misalnya analytics atau backend), tambahkan domainnya ke `Content-Security-Policy` di `vercel.json`. Kalau tidak, permintaannya akan diblokir browser.

## 7. Checklist sebelum go-live

- [ ] Buka situs production di HP (Android & iPhone) dan desktop. Coba "Lihat contoh", semua tab, ganti bahasa, dan ganti tema.
- [ ] Coba "Add to Home Screen" di HP.
- [ ] Cek header di https://securityheaders.com.
- [ ] Siapkan halaman **Kebijakan Privasi** dan **Syarat Penggunaan**. Aplikasi menyimpan data kesehatan, walau hanya di perangkat pengguna.
- [ ] Minta ahli gizi/dokter meninjau isi menu dan rekomendasi kesehatan sebelum dijual.

## 8. Batasan yang diketahui

| Hal | Dampak | Solusi (perlu persetujuan, mengubah fitur) |
|---|---|---|
| Tidak ada akun & database server | Data tidak sinkron antar-perangkat; PT tidak bisa melihat data klien dari perangkat klien | Tambah backend + login (mis. Supabase/Firebase) |
| Tidak ada routing URL | Tombol Back browser/HP keluar dari aplikasi; menu tidak bisa dibagikan sebagai link | Tambah hash routing (`#/program`, `#/gizi`, …) |
| Tidak ada service worker | Tidak bisa dibuka saat offline | Tambah service worker untuk cache |
| Google Fonts dari CDN | Ada request ke Google saat halaman dibuka | Simpan file font di project (self-host) |
| Video di YouTube | Video dibuka di YouTube, bukan di dalam aplikasi | Embed YouTube (perlu ubah CSP & desain) |
| Pembayaran / langganan | Belum ada | Integrasi payment gateway (mis. Midtrans/Xendit/Stripe) + backend |

## 9. Kredit

- Foto gerakan: [free-exercise-db](https://github.com/yuhonas/free-exercise-db), domain publik (Unlicense).
- Video tutorial: YouTube, hak cipta milik masing-masing kanal (NASM, Squat University, E3 Rehab, Renaissance Periodization, Jeff Nippard, Jeremy Ethier, Alan Thrall, Mind Pump TV). Aplikasi hanya menautkan, tidak menyalin video.
- Font: Plus Jakarta Sans (SIL Open Font License).
- Acuan gizi: AKG 2019 (Permenkes RI No. 28/2019), Isi Piringku, batas gula-garam-lemak Permenkes No. 30/2013.
