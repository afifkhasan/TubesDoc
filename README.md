# TubesDoc — Pengelolaan Data Dokumen (Multi-Linked List Model 2)

Program CLI berbasis C++ untuk mengelola data **Dokumen** dan **Kategori** menggunakan struktur data **Multi-Linked List (MLL) Model 2** (relasi *many-to-many* antara Parent dan Child melalui list relasi pada setiap node Parent).

## Struktur Data

- **Parent (`ListParent` / `Dokumen`)**: Doubly Linked List yang menyimpan `idDokumen`, `judul`, `tahun`, serta pointer ke list `relasi`.
- **Child (`ListChild` / `Kategori`)**: Singly Linked List yang menyimpan `idKategori` dan `namaKategori`.
- **Relasi (`Relasi`)**: Singly Linked List pada masing-masing `Dokumen` yang merujuk ke `Kategori` (`toChild`), tersimpan terurut berdasarkan ID kategori dan menolak relasi ganda.

## Fitur Menu

1. Tambah dokumen
2. Tambah kategori
3. Hubungkan dokumen - kategori
4. Hapus dokumen (beserta relasinya)
5. Hapus kategori (beserta seluruh relasinya)
6. Tampilkan semua dokumen beserta kategorinya
7. Tampilkan dokumen dari kategori tertentu
8. Tampilkan kategori dari dokumen tertentu
9. Dokumen dengan kategori terbanyak & tersedikit
10. Hapus relasi dokumen - kategori
11. Tampilkan daftar dokumen / kategori
12. Muat data contoh (`D1`–`D6`, `K1`–`K5`)

## Struktur Proyek

```text
TubesDoc/
├── main.cpp       # Antarmuka menu CLI dan alur program utama
├── mll.h          # Deklarasi struct dan fungsi Multi-Linked List
├── mll.cpp        # Implementasi operasi Parent, Child, Relasi, dan kasus
├── TubesDoc.cbp   # Konfigurasi proyek Code::Blocks
└── .gitignore     # Mengabaikan folder build (bin/, obj/) dan file lokal IDE
```

## Cara Menjalankan

### Menggunakan Code::Blocks
1. Buka file `TubesDoc.cbp` di **Code::Blocks**.
2. Pilih **Build and Run** (`F9`).

### Menggunakan Terminal (`g++`)
```bash
g++ -Wall -fexceptions main.cpp mll.cpp -o TubesDoc
./TubesDoc
```
