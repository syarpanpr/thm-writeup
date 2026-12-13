- **Platform:** TryHackMe (Pre Security Path)
* **Tingkat Kesulitan:** Easy (Beginner / Intro)
* **Sistem Operasi:** Linux (Simulator Web / Terminal)
* **Tanggal Pengerjaan:** 2026-12-11
* **Fokus Teknik:** Web Directory Enumeration, Unauthorized Access
#### 1. Ringkasan Eksekutif (Executive Summary)

Pada lab simulasi perbankan (**FakeBank**), ditemukan celah kontrol akses yang lemah (*Broken Access Control* / *Security through Obscurity*). Halaman panel admin (`/bank-transfer`) dapat diakses secara langsung tanpa proses autentikasi atau otorisasi setelah berhasil ditemukan menggunakan teknik *directory brute-forcing* dengan tool `gobuster`.
#### 2. Reconnaissance & Enumeration (Pengumpulan Informasi)
###### Analisis Target Awal
* Membuka aplikasi web target **FakeBank** melalui simulator browser.
* Situs menampilkan halaman portal perbankan standar untuk nasabah tanpa adanya tautan langsung menuju halaman administrator.
###### Web Directory Enumeration (Dirb)
Untuk mencari direktori atau halaman tersembunyi pada aplikasi web target, dijalankan perintah `dirb` menggunakan *wordlist* bawaan:

``` dirb http://fakebank.thm```

**Hasil Pemindaian:**

``---- Scanning URL: http://fakebank.thm/ ----
+ http://fakebank.thm/bank-transfer (CODE:200|SIZE:4663)
+ http://fakebank.thm/images (CODE:301|SIZE:179)
END_TIME: Fri, Dec 11, 2026, 19:54:19
DOWNLOADED: 4610 - FOUND: 2
#### 3. Exploitation / Foothold (Mendapatkan Akses & Bukti Dampak)

1. **Analisis Celah:** Direktori `/bank-transfer` mengembalikan kode status `200 OK`, yang menandakan halaman tersebut aktif dan dapat diakses oleh siapa saja tanpa memerlukan login admin.
2. **Langkah Eksploitasi:**
   * Membuka URL `http://fakebank.thm` langsung di bilah alamat (*address bar*) browser simulator.
   * Halaman panel transfer admin terbuka sepenuhnya.
   * Melakukan simulasi transfer dana sebesar **$2000** dari rekening bank (`2276`) ke rekening pribadi (`8881`).
3. **Hasil:** Transaksi berhasil diproses dan saldo pada akun nasabah bertambah sesuai jumlah transfer, memunculkan pesan konfirmasi beserta flag penyelesaian lab (`BANK-HACKED`).
#### 4. Lessons Learned & Mitigasi (Pelajaran & Cara Perbaikan)

* **Hal baru yang dipelajari:**
  * Cara kerja dasar *directory brute-forcing* menggunakan `dirb` untuk menemukan halaman yang tidak ditautkan di menu utama.
  * Konsep *Offensive Security*: memikirkan cara penyerang mengeksplorasi celah untuk membantu organisasi memperbaiki sistemnya sebelum dieksploitasi pihak jahat.
* **Rekomendasi Perbaikan (Mitigasi):**
  * **Terapkan Autentikasi & Otorisasi Ketat:** Pastikan seluruh halaman sensitif seperti `/bank-transfer` hanya dapat diakses oleh pengguna yang sudah login dan memiliki hak akses (*role*) administrator yang valid di sisi *server*.
  * **Jangan Mengandalkan *Security by Obscurity*:** Menyembunyikan tautan halaman tanpa mengunci aksesnya tidak aman karena URL tetap bisa ditebak menggunakan *automated scanner*.
