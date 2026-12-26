# Rencana Tekstur

Disepakati 26 Desember 2026. Istilah mengikuti [GLOSSARY.md](../GLOSSARY.md); alasan keputusan besar ada di [adr](adr/).

## Janji

Coba shade di foto wajah sendiri sebelum membeli, supaya tidak salah beli. Warnanya cukup dekat untuk memilih, bukan dijamin sama persis.

- **Pengguna awal:** perempuan Indonesia 18–27, pemakai iPhone, pembeli makeup lokal online.
- **Pembeda:** perbandingan lintas merek yang netral. Merek tidak bisa membeli urutan.

## Isi v1

1. Ambil Selfie Dasar: bibir polos dan cahaya cukup. Foto yang terlalu gelap, terlalu kuning, atau memakai filter ditolak, dengan panduan mengulang. Bibir polos cukup lewat instruksi dan konfirmasi pengguna.
2. Geser tumpukan kartu shade lipstik. Wajah tampil besar dengan latar netral dan getaran halus; tahan layar untuk membandingkan dua shade. Pola tumpukan kartu terinspirasi Worthful, bukan salinan tampilannya.
3. Lihat Shade Mirip dari merek lain, diurutkan murni dari kedekatan warna, beserta kisaran harga dan tanggal pengecekannya.
4. Simpan ke Favorit atau buka link toko.

Katalog awal sekitar 30 shade dari 3–4 merek lokal, dibeli dan diukur sendiri dari swatch. Foto wajah diproses dan disimpan hanya di iPhone, tanpa akun dan tanpa upload.

**Tidak masuk v1:** AR live, AI generatif, foundation, blush, alis, deteksi warna kulit, monetisasi, dan Android.

## Urutan kerja

| Tahap | Isi | Lanjut kalau |
|---|---|---|
| 1. Uji Warna | 5 lipstik matte, 5 orang, skrip sederhana di laptop | Minimal 18 dari 25 tebakan benar |
| 2. Aplikasi iOS | Swift lewat xtool di WSL, dipasang ke iPhone | Alur v1 lancar di iPhone asli |
| 3. TestFlight | 30 penguji, target sekitar akhir Maret 2027 | Minimal 10 orang membeli shade pilihannya, dan minimal 8 dari 10 pembeli bilang warnanya sesuai |
| 4. Setelah terbukti | Android (Kotlin), blush, alis, foundation, komisi afiliasi | |

### Uji Warna

- 5 lipstik matte dari minimal 2 merek, termasuk dua pasang yang warnanya mirip.
- 5 orang dengan warna kulit dan bibir beragam, difoto sebelum dan sesudah memakai lipstik.
- Tiap orang melihat foto dirinya memakai lipstik asli, lalu menebak shade-nya dari 5 simulasi. Tebakan acak hanya benar sekitar 5 dari 25.
- Kalau gagal, perbaiki maksimal dua putaran. Kalau tetap gagal, konsep dipikir ulang sebelum aplikasi dibuat.
- Pakai aplikator sekali pakai.

## Risiko dan biaya

- **xtool belum dicoba**, dan lisensi Xcode perlu dibaca karena xtool memakai SDK dari Xcode. Cadangannya Mac bekas atau Mac di cloud.
- **Hasil Uji Warna hanya berlaku untuk matte.** Satin dan glossy perlu diuji lagi sebelum masuk Katalog.
- **Foto peserta adalah data pribadi.** Minta izin dulu, dan jangan simpan fotonya di repo git.
- **Biaya:** lipstik untuk uji dan Katalog, serta akun Apple Developer $99/tahun sebelum TestFlight.
