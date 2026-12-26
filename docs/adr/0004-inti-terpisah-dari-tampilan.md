# Inti terpisah dari tampilan

Kode `tekstur-ios` dibagi dua. **Inti** (rumus warna, Shade Mirip, Katalog) hanya memakai Swift dan Foundation, sehingga bisa diuji di Linux dan di dalam sandbox. **Tampilan** (SwiftUI, kamera, deteksi bibir dengan Vision) hanya bisa di-build dengan SDK Apple, jadi dibuktikan lewat macOS CI dan percobaan di iPhone. Pengembangan dilakukan tanpa Mac, sehingga semakin banyak perilaku di inti, semakin banyak yang bisa dibuktikan otomatis.

## Considered Options

- **Satu target aplikasi biasa**: lebih sederhana di awal, tetapi tidak satu pun kodenya bisa diuji di laptop ini.
