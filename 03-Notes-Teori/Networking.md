Notes: What is Networking?

- **Platform:** TryHackMe (Pre Security Path)
- **Kategori:** Teori Fundamental & Praktik Dasar Jaringan
- **Tanggal:** 2026-12-13

---

1. Apa Itu Jaringan & Internet?

- **Network (Jaringan):** Minimal 2 perangkat (laptop, HP, CCTV, server) yang saling terhubung buat tukar data.
- **Internet:** Kumpulan raksasa dari jutaan jaringan kecil (_Private Network_) yang digabungkan jadi satu jaringan global (_Public Network_).
    - _Sejarah Singkat:_ Dimulai dari proyek militer AS **ARPANET** (akhir 1960-an), lalu meledak dipakai publik sejak **Tim Berners-Lee** menciptakan **World Wide Web (WWW)** tahun 1989.

---

2. Dua Identitas Utama Perangkat di Jaringan

Ibarat manusia punya **Nama** (bisa diganti) dan **Sidik Jari** (permanen), perangkat di jaringan juga punya dua tanda pengenal:

|Identitas|Analogi|Sifat & Penjelasan|Contoh dari Lab|
|---|---|---|---|
|****IP Address** (_Internet Protocol_)**|**Nama / Alamat Rumah**|Alamat logis sementara (4 blok angka / _octet_). Bisa berubah kalau pindah Wi-Fi, tapi **nggak boleh kembar** di satu jaringan yang sama.|`192.168.1.77`|
|****MAC Address** (_Media Access Control_)**|**Sidik Jari / Nomor Seri**|Alamat fisik permanen yang ditanam pabrik di kartu jaringan (_NIC_). Terdiri dari **12 digit heksadesimal** (6 digit awal = kode pabrik, 6 digit akhir = nomor unik perangkat).|`EC:5C:68:C3:7E:51`|

---

3. Private IP vs. Public IP

- **Private IP:** Dipakai buat komunikasi sesama perangkat di dalam satu jaringan lokal (misal: antar-laptop di Wi-Fi rumah yang sama).
- **Public IP:** Dipakai buat identitas keluar ke internet luas. Dikasih oleh penyedia layanan internet (**ISP**).

**Contoh Kasus di Lab:**

- Laptop `DESKTOP-KJE57FD` (`192.168.1.77`) dan `CMNatic-PC` (`192.168.1.74`) ngobrol di jaringan lokal pakai Private IP masing-masing.
- Begitu buka internet, keduanya keluar lewat router yang sama sehingga terdeteksi memakai **Public IP yang sama**: `86.157.52.21`.

---

4. IPv4 vs. IPv6

- **IPv4:** Format lama 32-bit (`2^32` = sekitar 4,29 miliar alamat). Sekarang udah kehabisan stok karena miliaran perangkat terhubung ke internet.
- **IPv6:** Format baru 128-bit (`2^128` = 340 triliun lebih alamat) yang jauh lebih efisien dan dibuat buat mengatasi krisis alamat IPv4.

---

5. MAC Spoofing (Teknik Bypass ala Red Team)

Meskipun MAC Address tertanam dari pabrik, nilainya **bisa dipalsukan (_spoofed_)** lewat sistem operasi sehingga perangkat kita menyamar sebagai perangkat lain.

- **Celah Keamanan:** Banyak jaringan publik (Wi-Fi hotel/kafe) atau _firewall_ yang hanya memfilter akses berdasarkan daftar MAC Address yang diizinkan (_MAC Filtering_).
- **Praktik di Lab:** Paket data **Bob** dibuang oleh router Wi-Fi hotel karena belum bayar, sedangkan paket **Alice** lolos. Begitu MAC Address Bob diganti menyamai MAC Address milik Alice, router tertipu dan meloloskan koneksi Bob ke internet.

---

6. Perintah `ping` & Protokol ICMP

**`ping`** adalah alat jaringan paling dasar (tersedia di Linux maupun Windows) untuk mengecek apakah perangkat tujuan aktif dan seberapa cepat respons koneksinya (_latency_ dalam milidetik/`ms`).

- **Cara Kerja:** Mengirimkan paket **ICMP Echo Request** ke target, lalu menunggu balasan berupa **ICMP Echo Reply**.
- **Sintaks Dasar:**
    
    bash
    
    ```
    ping <IP_TARGET_ATAU_DOMAIN>
    ```
    
    Gunakan kode dengan hati-hati.
    
- **Praktik di Lab:** Menjalankan `ping 8.8.8.8` (server DNS publik Google) di simulator untuk memverifikasi konektivitas dan mendapatkan flag penyelesaian lab.
- **Catatan Red Team:** Saat _reconnaissance_ awal, `ping` dipakai buat cek apakah host target hidup (_alive_). Namun, banyak _firewall_ modern memblokir paket ICMP sehingga target terlihat mati padahal sebenarnya aktif (di Nmap nantinya bisa diakali pakai _flag_ `-Pn`).