# Modul 13: Variabel Statis dan Variabel Instance

Folder ini berisi contoh dan latihan Python tentang **variabel statis (variabel kelas)** dan **variabel instance**. Program-programnya cocok untuk pemula yang sedang belajar pemrograman berorientasi objek (OOP).

## Isi folder

| File | Isi |
|---|---|
| `VariabelStatis.py` | Contoh variabel kelas yang dipakai bersama oleh beberapa objek. |
| `VariabelInstance.py` | Contoh data yang dimiliki masing-masing objek. |
| `AksesStaticVariable_InstanceVariable.py` | Contoh mengakses variabel kelas dan variabel instance pada kelas `Mahasiswa`. |
| `ImplementasiStaticVariabledanPenggunaannya.py` | Contoh nilai `pi` dan perhitungan luas serta keliling lingkaran. |
| `Latihan.py` | Program interaktif sederhana untuk menambahkan buku dan melihat statistik harga. |
| `StudiKasus.py` | Contoh data pegawai, jumlah pegawai, dan nama perusahaan. |
| `Tugas.py` | Program interaktif untuk mengelola karyawan dan informasi perusahaan. |

## Persiapan

1. Pasang Python 3 di komputer.
2. Buka Terminal, Command Prompt, atau PowerShell.
3. Masuk ke folder proyek ini.

Tidak ada pustaka tambahan yang perlu dipasang; contoh hanya menggunakan fitur bawaan Python.

## Menjalankan program

Jalankan salah satu file dari terminal menggunakan perintah berikut:

```bash
python VariabelStatis.py
```

Ganti `VariabelStatis.py` dengan nama file lain yang ingin dicoba. Pada beberapa komputer, perintah untuk menjalankan Python adalah `py`, misalnya:

```bash
py VariabelStatis.py
```

`Latihan.py` dan `Tugas.py` meminta masukan melalui terminal. Ikuti petunjuk menu yang tampil, lalu pilih opsi keluar untuk mengakhiri program.

## Konsep yang dipelajari

- **Variabel instance** menyimpan data khusus untuk satu objek, biasanya dibuat dengan `self`, misalnya `self.nama`.
- **Variabel statis/kelas** disimpan pada kelas dan dapat digunakan bersama oleh objek-objek dari kelas itu, misalnya `jumlah_pegawai`.
- Contoh-contoh menunjukkan bagaimana perubahan pada variabel kelas dan variabel instance dapat menghasilkan perilaku yang berbeda.

Silakan jalankan setiap file dan ubah nilainya untuk melihat bagaimana hasil program berubah.
