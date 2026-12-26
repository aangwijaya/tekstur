# Tekstur

Aplikasi untuk mencoba makeup di foto wajah sendiri sebelum membeli, supaya pengguna tidak salah memilih shade. Membandingkan produk lintas merek secara netral.

## Language

### Katalog

**Merek**:
Nama dagang yang menaungi **Produk**, misalnya Wardah atau Emina.
_Avoid_: Brand, vendor

**Produk**:
Satu barang makeup dari sebuah **Merek**, dijual dalam satu atau lebih **Shade**.
_Avoid_: Tipe, item

**Shade**:
Satu pilihan warna dari sebuah **Produk**, dijelaskan oleh warna, **Finish**, dan **Opasitas**. Inilah yang dipilih dan dibeli pengguna.
_Avoid_: Warna, hex, varian

**Finish**:
Cara permukaan makeup memantulkan cahaya setelah dipakai: matte, satin, atau glossy.
_Avoid_: Tekstur, efek

**Opasitas**:
Seberapa kuat sebuah **Shade** menutupi warna asli di bawahnya.
_Avoid_: Ketebalan, transparansi

**Swatch**:
Olesan nyata sebuah **Shade** yang diukur untuk mendapatkan data warnanya.
_Avoid_: Sampel, foto produk

**Katalog**:
Kumpulan **Shade** yang datanya sudah diukur dari **Swatch** dan siap dicoba.
_Avoid_: Database, daftar produk

### Mencoba

**Selfie Dasar**:
Foto wajah asli pengguna, tanpa makeup bibir dan lolos syarat pencahayaan, yang dipakai ulang untuk mencoba semua **Shade**.
_Avoid_: Foto profil, avatar, kamera live

**Simulasi**:
Tampilan sebuah **Shade** pada **Selfie Dasar**, cukup dekat dengan aslinya untuk memilih antar-**Shade**, bukan jaminan warna yang sama persis.
_Avoid_: AR, filter, try-on

**Favorit**:
**Shade** yang disimpan pengguna karena cocok setelah melihat **Simulasi**-nya.
_Avoid_: Wishlist, keranjang

**Shade Mirip**:
**Shade** dari **Merek** lain yang warnanya paling dekat dengan **Shade** yang sedang dilihat, diurutkan hanya dari kedekatan warna.
_Avoid_: Dupe, rekomendasi, alternatif

### Pembuktian

**Uji Warna**:
Percobaan apakah **Penebak** bisa mencocokkan foto **Model** memakai lipstik asli dengan **Simulasi** dari **Shade** yang sama.
_Avoid_: Tes akurasi, QA

**Model**:
Orang yang memakai lipstik asli dan difoto untuk **Uji Warna**.
_Avoid_: Peserta, tester

**Penebak**:
Orang yang mencocokkan foto **Model** dengan **Simulasi** tanpa tahu jawabannya.
_Avoid_: Peserta, tester, juri
