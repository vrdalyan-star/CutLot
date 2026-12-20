<p align="left"><img src="docs/logo.svg" alt="CutLot" height="48"></p>

# CutLot

**Crop banyak foto sekaligus, langsung di browser.**

[Coba langsung](https://vrdalyan-star.github.io/CutLot/) · [Lihat kode](index.html)

<!-- Taruh screenshot atau GIF demo di bawah ini, lalu hapus tanda comment pada baris berikutnya -->
<!-- ![Demo CutLot](demo.gif) -->

## Kenapa saya membuat ini

Ide CutLot datang dari masalah saya sendiri. Saya perlu meng-crop banyak foto ke rasio 1:1, dan hampir semua tool crop meminta saya membuka foto satu per satu, mengatur bingkai, menyimpan, lalu mengulanginya untuk foto berikutnya. Untuk 20 foto, itu membosankan dan makan waktu.

Padahal sebagian besar foto cukup di-crop di tengah, dan hanya beberapa yang perlu dikoreksi. Jadi alurnya saya balik: **semua foto di-crop otomatis lebih dulu, lalu saya hanya memperbaiki yang perlu.** Pilih foto sekali, pilih rasio, koreksi seperlunya, unduh semuanya dalam satu ZIP.

Nama "CutLot" punya dua arti: *cut a lot* (memotong banyak) dan *lot* sebagai satu kumpulan atau batch.

> Foto **tidak pernah di-upload ke server**. Seluruh proses berjalan di browser kamu.

## Cara pakai

1. Buka halaman CutLot, lalu klik **Pilih Foto** (atau seret foto ke area drop) dan pilih banyak foto sekaligus.
2. Semua foto langsung masuk ke editor dan ter-crop di tengah dengan rasio 1:1.
3. Ganti rasio kalau perlu. Pilihan rasio berlaku untuk semua foto.
4. Ketuk satu foto di grid bawah untuk mengoreksinya: geser, zoom, putar, atau mirror.
5. Klik **Simpan** untuk mengunduh hasilnya.

## Fitur

**Alur**
- Pilih banyak foto dalam satu klik, atau drag and drop
- Tambah foto lagi kapan saja lewat tile **+ Tambah foto**, atau hapus foto lewat tombol ×
- **Mode Pilih** untuk hapus banyak foto sekaligus: ketuk foto yang mau dibuang (atau **Semua**), lalu **Hapus**
- Foto yang sama tidak akan masuk dua kali (dicek dari nama, ukuran, dan tanggal ubah file)
- Rasio: 1:1, 16:9, 9:16, 4:3, 3:4
- **Custom**: tarik sudut atau sisi bingkai untuk membentuk crop sesukamu, atau ketik lebar × tinggi dalam piksel (misalnya 1200 × 1500). Angkanya saling terhubung, dan bentuk bingkai berlaku ke semua foto

**Koreksi per foto**
- **Geser** dengan drag (satu jari atau mouse)
- **Zoom** dengan cubit (HP), scroll atau cubit trackpad (desktop), atau slider (100% sampai 500%). Zoom berpusat di titik yang kamu cubit atau arahkan kursor
- **Putar** 90°
- **Mirror** (balik horizontal)
- **Reset** untuk mengembalikan satu foto ke kondisi awal
- Garis bantu rule of thirds dan tanda crop (crop marks) di pratinjau

**Hasil**
- ZIP berisi JPEG kualitas 92%, sisi terpendek 1080 px
- Foto dipotong (bukan ditarik), jadi tidak ada yang melar atau gepeng
- Orientasi foto dari HP otomatis benar, dan file hasil tidak membawa data rotasi (EXIF)
- Nama file berurutan sesuai nomor di thumbnail, misalnya `01-liburan-1x1.jpg`
- Jika hanya ada satu foto, hasilnya langsung diunduh sebagai JPG

| Rasio | Ukuran hasil |
|-------|--------------|
| 1:1   | 1080 × 1080 |
| 16:9  | 1920 × 1080 |
| 9:16  | 1080 × 1920 |
| 4:3   | 1440 × 1080 |
| 3:4   | 1080 × 1440 |
| Custom | Persis seperti yang kamu ketik, misalnya `1200x1500` |

Batas ukuran custom: 100 sampai 4000 px per sisi, maksimal 16 juta piksel, dan perbandingan sisi maksimal 10:1. Jika input tidak valid, muncul pesan dan tombol Simpan menolak sampai diperbaiki. Dengan custom, nama file dan ZIP memakai ukuran piksel, misalnya `01-liburan-1200x1500.jpg` dan `cutlot-1200x1500.zip`.

## Desain

Saya mulai dari wireframe sebelum menulis kode. Tampilan akhirnya sedikit berbeda dari wireframe awal karena ada tambahan kontrol (zoom, putar, mirror, reset) dan rasio awal 1:1.

**Wireframe layar editor** (pratinjau di atas, pilihan rasio, lalu grid foto)

<img src="docs/wireframe-editor.png" alt="Wireframe layar editor CutLot" width="300">

### Keputusan desain

- **Auto crop dulu, koreksi belakangan.** Ini inti produknya. Editor per foto hanya pelengkap untuk yang perlu diperbaiki.
- **Satu rasio untuk semua foto.** Kebutuhan umumnya adalah hasil yang seragam (grid Instagram, katalog produk), jadi rasio tidak diatur per foto.
- **Mobile-first.** Layout mengikuti wireframe HP: editor di atas, grid foto di bawah. Di layar lebar, editor dan grid dibagi dua kolom.
- **Satu tombol untuk mulai.** Dari halaman awal, satu klik membuka pilihan foto dan langsung masuk ke editor.
- **Tanpa library dan tanpa build step.** Seluruh aplikasi adalah satu file `index.html`, termasuk pembuat ZIP-nya.
- **Privasi.** Tidak ada server dan tidak ada upload. Foto hanya ada di memori browser selama sesi berjalan.

## Cara kerjanya

- Posisi dan zoom tiap foto disimpan **relatif terhadap bingkai crop**. Pratinjau, thumbnail, dan hasil akhir memakai fungsi gambar yang sama, jadi hasilnya identik di resolusi berapa pun.
- Foto di-scale dengan faktor yang sama di lebar dan tinggi sampai menutupi bingkai, lalu bagian yang berlebih dipotong. Itu sebabnya tidak ada distorsi.
- Di editor, foto dipakai dalam versi pratinjau (maksimal 1600 px) agar hemat memori. Saat menyimpan, setiap foto di-decode ulang dari file aslinya satu per satu, sehingga kualitas hasil tetap penuh. Kalau HP kehabisan memori dan foto asli gagal dibaca, foto itu tetap disimpan dari versi pratinjau, dan pesan error aslinya ditampilkan kalau ada yang gagal total.
- Orientasi EXIF dibaca otomatis lewat `createImageBitmap`.
- Geser dan cubit memakai Pointer Events. Gerakan dua jari dihitung sekali per frame agar zoom tidak melompat.
- ZIP dibuat langsung di browser dengan metode *store* (tanpa kompresi, karena JPEG sudah terkompresi), lengkap dengan CRC32.

## Batasan

- Maksimal 100 foto per sesi.
- Format yang bisa dibaca bergantung pada browser. JPG, PNG, dan WebP umumnya aman, sedangkan HEIC hanya terbaca di Safari.
- Hasil selalu berupa JPEG.
- Dibuat untuk browser modern. Sudah diuji dari awal sampai ekspor ZIP di **Chrome Android** dan Chromium desktop. Safari (iPhone) dan Firefox belum diuji menyeluruh.
- Font dimuat dari Google Fonts. Tanpa internet, tampilan memakai font cadangan sistem.

## Teknologi

HTML, CSS, dan JavaScript murni. Canvas API, `createImageBitmap`, dan Pointer Events.

## Jalankan sendiri

Tidak perlu instalasi. Buka `index.html` di browser, atau jalankan server lokal sederhana:

```bash
npx serve .
```

## Author

Dibuat oleh **[vrdalyan-star](https://github.com/vrdalyan-star)**

## Lisensi

MIT
