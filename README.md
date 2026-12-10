# Simple Tetris CLI

Aplikasi Tetris sederhana berbasis **C++** yang berjalan melalui Command Line Interface (CLI). Proyek ini dibuat sebagai Tugas Besar mata kuliah **Struktur Data** untuk menerapkan Array 2D, Queue, dan Stack dalam mekanik permainan.

Repository: [sulthandafa2345/Simple_Tetris](https://github.com/sulthandafa2345/Simple_Tetris)

## Tentang Proyek

Simple Tetris CLI mereplikasi mekanik dasar Tetris dalam bentuk permainan berbasis teks. Pemain mengendalikan balok Tetromino yang muncul dari bagian atas arena, mengatur posisinya, lalu menjatuhkannya untuk membentuk baris penuh.

Berbeda dari Tetris yang berjalan secara real-time, versi ini menggunakan sistem **turn-based**. Balok turun satu baris setiap kali pemain melakukan aksi yang valid. Program tidak menggunakan game engine, animasi, maupun container STL untuk struktur data utamanya.

## Fitur

- Arena permainan berukuran **12 × 8**.
- Lima jenis balok Tetromino: **I, O, T, L, dan Z**.
- Antrean lima balok berikutnya yang diperbarui secara otomatis.
- Gerakan ke kiri dan kanan serta rotasi balok 90° searah jarum jam.
- Gravitasi satu baris setiap aksi valid.
- **Hard Drop** untuk menjatuhkan balok langsung ke posisi terendah yang tersedia.
- Penghapusan baris penuh dan penggeseran baris di atasnya ke bawah.
- Fitur **Undo** untuk membatalkan maksimal empat aksi terakhir pada balok yang masih aktif.
- Perhitungan skor serta kondisi menang dan kalah.

## Struktur Data yang Digunakan

| Struktur Data | Implementasi | Penggunaan |
|---|---|---|
| Array 2D | `int arena[12][8]` dan matriks balok `4 × 4` | Menyimpan arena dan bentuk Tetromino, memeriksa tabrakan, serta menghapus baris penuh. |
| Queue | Singly Linked List dengan `head` dan `tail` | Mengelola urutan balok berikutnya menggunakan prinsip FIFO (*First In, First Out*). |
| Stack | Singly Linked List dengan `top` | Menyimpan riwayat aksi balok aktif untuk fitur Undo menggunakan prinsip LIFO (*Last In, First Out*). |

Struktur data dibuat secara mandiri menggunakan pointer dan node. Proyek ini tidak menggunakan container STL seperti `vector`, `queue`, `stack`, atau `list`.

## Struktur File

```text
Simple_Tetris/
├── main.cpp             # Menu CLI dan alur utama permainan
├── board.h              # Deklarasi state arena dan fungsi mekanik papan
├── board.cpp            # Implementasi arena, Tetromino, collision, dan line clear
├── queue_balok.h        # Deklarasi ADT Queue balok
├── queue_balok.cpp      # Implementasi antrean balok (FIFO)
├── stack_aksi.h         # Deklarasi ADT Stack riwayat aksi
├── stack_aksi.cpp       # Implementasi riwayat aksi dan Undo (LIFO)
└── tetris tubes.cbp     # File proyek Code::Blocks
```

## Cara Menjalankan

### Persyaratan

- Compiler C++ yang mendukung standar C++ yang digunakan source code, misalnya **GCC/G++**.
- Terminal atau Command Prompt, atau IDE seperti **Code::Blocks**.

### 1. Clone repository

```bash
git clone https://github.com/sulthandafa2345/Simple_Tetris.git
cd Simple_Tetris
```

### 2. Kompilasi dengan G++

Jalankan perintah berikut dari direktori proyek:

```bash
g++ -Wall -Wextra main.cpp board.cpp queue_balok.cpp stack_aksi.cpp -o tetris
```

### 3. Jalankan program

Pada Windows:

```bash
tetris.exe
```

Pada Linux atau macOS:

```bash
./tetris
```

### Alternatif: Code::Blocks

Buka file `tetris tubes.cbp` menggunakan Code::Blocks, kemudian lakukan **Build and Run**.

## Kontrol Permainan

| Input | Aksi |
|---|---|
| `1` | Geser balok ke kiri |
| `2` | Geser balok ke kanan |
| `3` | Putar balok 90° searah jarum jam |
| `4` | Turunkan balok satu baris |
| `5` | Hard Drop — jatuhkan balok langsung |
| `6` | Undo — batalkan aksi terakhir |
| `0` | Keluar dari permainan |

Undo hanya berlaku selama balok masih aktif dan belum terkunci ke arena. Maksimal empat aksi terakhir disimpan dalam Stack. Ketika balok baru muncul, riwayat Undo dikosongkan.

## Aturan Permainan

- Setiap sel arena bernilai `0` jika kosong dan `1` jika terisi.
- Balok akan terkunci ketika tidak dapat turun lagi karena mencapai dasar arena atau bertabrakan dengan tumpukan.
- Baris yang seluruh delapan kolomnya terisi akan dihapus.
- Setelah baris dihapus, baris-baris di atasnya bergeser turun satu tingkat.
- Setiap balok yang terkunci memberikan poin dasar sesuai jenisnya.
- Setiap baris penuh yang dihapus memberikan **100 poin**.

### Nilai Poin Dasar Tetromino

| Jenis Balok | Poin |
|---|---:|
| I | 50 |
| O | 30 |
| T | 40 |
| L | 40 |
| Z | 40 |

### Kondisi Akhir

**Menang (Stage Clear)** apabila skor mencapai minimal **500 poin** atau total baris yang dihapus mencapai **5 baris**.

**Kalah (Game Over)** apabila terdapat petak balok terkunci pada baris paling atas arena atau balok baru tidak dapat ditempatkan pada posisi awalnya.

## Pengujian

Berdasarkan laporan proyek, pengujian fungsional dilakukan dengan metode *black-box testing*. Skenario yang diuji mencakup:

- Urutan pengambilan balok pada Queue (FIFO).
- Penghapusan baris penuh dan penambahan skor.
- Penolakan gerakan yang terhalang dinding.
- Batas maksimal empat riwayat aksi pada Stack.
- Pengosongan Stack setelah balok terkunci.
- Kondisi menang dan Game Over.
- Mekanisme Hard Drop dan penambahan poin dasar.
- Kompilasi seluruh modul secara terpisah.

## Batasan dan Pengembangan

Versi saat ini berfokus pada mekanik dasar Tetris berbasis CLI dan sistem permainan per giliran. Penghapusan baris masih menggunakan mekanisme standar, yaitu menggeser baris di atas baris yang dihapus ke bawah.

Pengembangan lanjutan yang direncanakan meliputi teknik pembersihan baris tingkat lanjut yang dapat dimodelkan menggunakan struktur Tree, validasi input menu, dan penyempurnaan tampilan antrean balok.

> **Catatan:** Struktur Tree merupakan rencana pengembangan dalam laporan, bukan bagian dari daftar source file pada repository saat ini.

## Tim Pengembang

Proyek ini disusun oleh kelompok untuk memenuhi Tugas Besar mata kuliah Struktur Data.

- **Sulthan Dafa Arrahman**
- **Faiqa Sari Irfaningtyas**
- **Artanti Ayu Estiningtyas**

Program Studi S1 Sains Data  
Fakultas Informatika — Telkom University  
Semester Ganjil 2026/2027
