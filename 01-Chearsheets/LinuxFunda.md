Linux Fundamentals Part 1 - Cheatsheet

- **Platform:** TryHackMe (Pre Security Path)
- **Kategori:** Fundamental Sistem Operasi & Terminal
- **Tanggal Pengerjaan:** 2026-12-12
- **Fokus Teknik:** Navigasi Direktori, Pencarian File/Teks, dan Operator Shell

---

1. Perintah Dasar & Navigasi Sistem

|Perintah|Fungsi Utama|Contoh Penggunaan|
|---|---|---|
|**`whoami`**|Menampilkan username pengguna yang sedang aktif saat ini (krusial untuk mengecek hak akses setelah masuk ke sistem target).|`whoami`|
|**`echo`**|Menampilkan teks atau nilai variabel tertentu ke layar terminal.|`echo "Hello TryHackMe"`|
|**`ls`**|Menampilkan daftar file dan folder di direktori saat ini (_list_).|`ls`|
|**`cd`**|Berpindah dari satu direktori ke direktori lain (_change directory_).|`cd folder1`|
|**`cat`**|Menampilkan seluruh isi dari sebuah file teks langsung ke terminal (_concatenate_).|`cat passwords.txt`|
|**`pwd`**|Menampilkan jalur lengkap direktori tempat kita berada saat ini (_print working directory_).|`pwd`|

Contoh Alur Navigasi Dasar (Praktik Lab)

bash

```
# Mengecek isi folder saat ini
ls
# Output: access.log  folder1  folder2  folder3  folder4

# Masuk ke dalam folder1
cd folder1

# Membaca isi file passwords.txt
cat passwords.txt
# Output: password123
```

Gunakan kode dengan hati-hati.

---

2. Pencarian File & Filter Teks (Enumeration Dasar)

Mencari File Berdasarkan Nama (`find`)

Sangat berguna saat melakukan enumerasi lokal untuk mencari file konfigurasi, _backup_, atau kredensial yang tersembunyi.

bash

```
find -name passwords.txt
```

Gunakan kode dengan hati-hati.

- `-name`: Menentukan nama file spesifik yang dicari di dalam direktori saat ini dan sub-direktorinya.

Mencari Teks Spesifik di Dalam File (`grep`)

Digunakan untuk menyaring baris teks tertentu dari file log berukuran besar atau daftar kredensial.

bash

```
grep "password123" passwords.txt
```

Gunakan kode dengan hati-hati.

---

3. Operator Kontrol & Redirection Shell

|Operator|Nama / Jenis|Fungsi & Perilaku Eksekusi|Contoh Penggunaan|
|---|---|---|---|
|**`&`**|_Background Operator_|Menjalankan perintah di latar belakang (_background_) tanpa menunggu prosesnya selesai, sehingga terminal bisa langsung dipakai untuk perintah lain.|`nmap -p- 10.10.10.5 &`|
|**`&&`**|_Logical AND Operator_|Menjalankan dua perintah secara berurutan; perintah kedua **hanya akan berjalan jika perintah pertama berhasil** selesai tanpa error.|`cd folder1 && cat passwords.txt`|
|**`>`**|_Output Redirection (Overwrite)_|Mengalihkan output perintah ke dalam sebuah file. **Menimpa (_overwrite_)** seluruh isi file lama jika file sudah ada.|`echo "admin" > user.txt`|
|**`>>`**|_Output Redirection (Append)_|Mengalihkan output perintah ke dalam sebuah file dengan **menambahkannya di baris paling bawah** tanpa menghapus isi sebelumnya.|`echo "guest" >> user.txt`|

---

4. Catatan Penting untuk Red Team

- **Konteks Hak Akses (`whoami`):** Saat berhasil mendapatkan akses awal (_foothold_) ke mesin target, perintah pertama yang wajib dijalankan adalah `whoami` dan `pwd` untuk mengetahui apakah kita masuk sebagai user biasa (misal: `www-data`) atau sudah menjadi `root`.
- **Kombinasi `grep`:** Di skenario nyata, `grep` sering dikombinasikan dengan tanda pipa (`|`) untuk menyaring output perintah lain, misalnya `cat access.log | grep "admin"`.