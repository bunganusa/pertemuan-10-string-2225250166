**Nama:** Bunga Nusa Pertiwi  
**NIM:** 2225250166  
**Kelas:** 3F  

## Tujuan

Mengolah dan menormalisasi data teks dengan string Python. Program pada `tugas/normalisasi_data_mahasiswa.py` membersihkan data nama mahasiswa dan kode kelas yang formatnya tidak konsisten (spasi berlebih, huruf besar/kecil tercampur), lalu menghasilkan informasi bermakna berupa nama bersih, kode kelas yang seragam, jumlah karakter, jumlah kata pada nama, serta inisial mahasiswa.

## Struktur Folder

```text
pertemuan-10-string-2225250166/
|-- README.md
|-- .gitignore
|-- latihan/
|   |-- 01_dasar_string.py
|   |-- 02_indeks_slicing.py
|   |-- 03_method_string.py
|   |-- 04_bersihkan_teks.py
|   |-- 05_split_join.py
|   `-- 06_pencarian_kata.py
`-- tugas/
    `-- normalisasi_data_mahasiswa.py
```

## Operasi dan Method String yang Digunakan

Program menggunakan lebih dari tiga operasi/method string bawaan Python:

1. **`strip()`**: Menghapus karakter spasi berlebih di awal dan akhir teks masukan.
2. **`split()`**: Memecah string menjadi list kata sekaligus menghilangkan spasi ganda di tengah teks.
3. **`join()`**: Menggabungkan kembali list kata dengan pemisah spasi (`" "`) untuk nama dan tanda hubung (`"-"`) untuk kode kelas.
4. **`title()` & `upper()`**: Mengubah kapitalisasi nama menjadi huruf besar di setiap awal kata (`title()`) dan menyeragamkan kode kelas menjadi huruf kapital semua (`upper()`).
5. **`len()` & Slicing/Indexing (`k[0]`)**: Menghitung jumlah kata serta panjang karakter nama bersih, dan mengambil huruf pertama setiap kata untuk membentuk inisial.

## Cara Menjalankan

```bash
python3 tugas/normalisasi_data_mahasiswa.py
```

*(Pada Windows, gunakan `python` sebagai ganti `python3`)*

### Contoh Masukan dan Keluaran

**Masukan:**

```text
Nama:  aan   hendrayana
Kode kelas:  pmat a 2026
```

**Keluaran:**

```text
Nama bersih     : Aan Hendrayana
Kode kelas      : PMAT-A-2026
Jumlah kata     : 2
Jumlah karakter : 14
Inisial         : AH
```

## Algoritma

1. Baca input `nama` dan `kode_kelas` sebagai string dari pengguna menggunakan `input()`.
2. Normalisasi nama melalui fungsi `normalisasi_nama()`: gunakan `split()` untuk memecah kata dan menghapus spasi berlebih di awal, akhir, maupun tengah, lalu gabungkan dengan `" ".join(...)` dan ubah kapitalisasinya memakai `.title()`.
3. Hitung informasi teks: pecah nama bersih dengan `split()` lalu hitung panjang list menggunakan `len()` untuk memperoleh jumlah kata, serta gunakan `len(nama_bersih)` untuk panjang karakter.
4. Bangun inisial melalui fungsi `buat_inisial()`: ambil karakter pertama (`k[0]`) dari setiap kata dengan indexing string, lalu gabungkan menggunakan `"".join(...)`.
5. Normalisasi kode kelas melalui fungsi `normalisasi_kode()`: terapkan `.strip()` untuk menghapus spasi tepi, `.upper()` untuk kapitalisasi seragam, `.split()` untuk memisahkan segmen kode, dan `"-".join(...)` untuk menyambungnya dengan tanda hubung.
6. Tampilkan seluruh hasil informasi teks yang telah diolah menggunakan `f-string`.

## Test Case

| No | Input Nama | Input Kode | Hasil yang Diharapkan | Hasil Aktual | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | ` aan hendrayana` | `pmat a 2026` | `Aan Hendrayana`, `PMAT-A-2026`, `2 kata`, `AH` | `Aan Hendrayana`, `PMAT-A-2026`, `2 kata`, `AH` | Berhasil |
| 2 | `fATHIYYAH mUTHMAINNAH` | `kelas b` | `Fathiyyah Muthmainnah`, `KELAS-B`, `2 kata`, `FM` | `Fathiyyah Muthmainnah`, `KELAS-B`, `2 kata`, `FM` | Berhasil |
| 3 | `BUDI` | `pmtk 01` | `Budi`, `PMTK-01`, `1 kata`, `B` | `Budi`, `PMTK-01`, `1 kata`, `B` | Berhasil |
| 4 | ` siti nur aisyah` | `kelas c` | `Siti Nur Aisyah`, `KELAS-C`, `3 kata`, `SNA` | `Siti Nur Aisyah`, `KELAS-C`, `3 kata`, `SNA` | Berhasil |
| 5 | `Bunga Nusa Pertiwi` | `PMAT F 2025` | `Bunga Nusa Pertiwi`, `PMAT-F-2025`, `3 kata`, `BNP` | `Bunga Nusa Pertiwi`, `PMAT-F-2025`, `3 kata`, `BNP` | Berhasil |

*Catatan:* Test case nomor 5 adalah tambahan dengan data nama saya sendiri. Seluruh test case (4 wajib dan 1 tambahan) menghasilkan output yang sesuai, tanpa `SyntaxError` maupun `IndexError`.

## Refleksi

Masalah teks yang saya temukan adalah data nama yang formatnya tidak seragam: ada spasi berlebih di awal, huruf besar semua (`BUDI`), dan huruf campur (`fATHIYYAH mUTHMAINNAH`). Jika dibandingkan langsung, data seperti ini dianggap berbeda walaupun maknanya sama. Saya memperbaikinya dengan menormalisasi terlebih dahulu memakai `strip()`, `split()`, `join()`, dan `title()`/`upper()`. Saya juga belajar bahwa `strip()` hanya menghapus spasi di pinggir, sedangkan spasi berlebih di tengah dirapikan dengan kombinasi `split()` dan `join()`. Konsep ini sangat membantu Pertemuan 11, karena teks yang sudah bersih dan dipecah menjadi kata dapat dihitung frekuensinya memakai dictionary.

## Sumber dan Bantuan

- Bahan Ajar Pertemuan 10 (Algoritma dan Pemrograman, Untirta, 2026/2027 Ganjil).
- Python 3 Documentation: Text Sequence Type (`str`).
- Bantuan AI digunakan untuk membantu menyusun README dan memeriksa hasil test case. Kode dan alasan pemilihan operasi string dapat saya jelaskan.