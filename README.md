# Kalkulator Enkripsi & Dekripsi

Web sederhana berbasis browser untuk mencoba berbagai algoritma enkripsi klasik dan dekripsinya secara langsung. Semua perhitungan dilakukan di sisi client (tanpa server), sehingga aman dan bisa digunakan offline.

## Fitur yang Didukung

- **Vigenère Cipher** (dengan kunci kata)
- **Affine Cipher** (kunci a,b — a harus koprima dengan 26)
- **Playfair Cipher** (matriks 5×5, J diganti I)
- **Hill Cipher**:
  - 2×2 (enkripsi & dekripsi lengkap)
  - 3×3, 4×4, 5×5 (enkripsi saja, dekripsi belum didukung)
- **Enigma** (versi sangat sederhana 3-rotor I-II-III, reflector B, tanpa plugboard & ring setting)

## Cara Penggunaan

1. Buka file `index.html` di browser (Chrome, Firefox, Edge, dll)
2. Pilih jenis cipher dari dropdown
3. Masukkan teks di kolom **Plaintext / Ciphertext**
4. Masukkan **key** sesuai format masing-masing cipher (lihat tutorial di tombol ?)
5. Klik **Encrypt** atau **Decrypt**
6. Hasil muncul di kotak bawah (hanya huruf besar A–Z)

### Format Key yang Benar

| Cipher          | Contoh Key                          | Keterangan                                      |
|-----------------|-------------------------------------|--------------------------------------------------|
| Vigenère        | `SEMARANG`                          | Huruf saja                                       |
| Affine          | `5,8`                               | a harus koprima dengan 26                        |
| Playfair        | `PLAYFAIR`                          | J otomatis jadi I                                |
| Hill 2×2        | `6,24,13,16`                        | 4 angka (determinan invertible mod 26)           |
| Hill 3×3        | `6,24,1,13,16,10,4,12,5`           | 9 angka                                          |
| Hill 4×4        | 16 angka dipisah koma               | Enkripsi saja                                    |
| Hill 5×5        | 25 angka dipisah koma               | Enkripsi saja                                    |
| Enigma          | `0,17,4` atau `5,12,22`             | 3 angka 0–25 (posisi awal rotor)                 |

> **Catatan penting**  
> Dekripsi Hill 3×3 / 4×4 / 5×5 belum diimplementasikan karena perhitungan inverse matriks mod 26 cukup kompleks di JavaScript murni tanpa library.

## Tampilan & Tema

- Tema gelap secara default
- Bisa ganti tema (terang/gelap) dengan tombol ☀️/🌙 di pojok kanan atas
- Desain responsif (mobile-friendly)

## Cara Menjalankan

Tidak perlu install apa pun. Cukup:

1. Download atau clone repository ini
2. Buka file `index.html` dengan browser
3. Selesai!

## Teknologi yang Digunakan

- HTML5
- CSS3 (dengan variabel CSS & animasi gradient)
- Vanilla JavaScript (tanpa framework)

## Batasan & Rencana Pengembangan

- Dekripsi Hill >2×2 belum ada (bisa ditambahkan dengan library seperti math.js)
- Enigma masih versi sangat sederhana (tanpa plugboard, rotor pilihan, ring setting)
- Tidak ada validasi ketat apakah matriks Hill invertible (user harus pastikan sendiri)

## Kontribusi

Pull request sangat diterima!  
Ide yang bagus:
- Tambah inverse matrix untuk Hill 3×3/4×4/5×5
- Tambah pilihan rotor & plugboard untuk Enigma
- Tambah mode auto-detect cipher (untuk cryptanalysis sederhana)

## Lisensi

MIT License — bebas digunakan, dimodifikasi, dan dibagikan.

---

Defdava Anandhia Haryadi
