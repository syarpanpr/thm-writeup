Notes: Operating Systems Introduction

- **Platform:** TryHackMe (Pre Security Path)
- **Kategori:** Teori Fundamental & Pengenalan Sistem Operasi
- **Tanggal Pengerjaan:** 2026-12-13

---

1. Apa Itu Operating System (OS)?

**Operating System (OS)** adalah perangkat lunak inti yang mengoordinasikan seluruh aktivitas di dalam komputer. OS berada di tengah antara **pengguna (_user_)**, **aplikasi**, dan **perangkat keras fisik (_hardware_)**.

- **Analogi Bandara:**
    - **Hardware (CPU, RAM, Storage):** Landasan pacu, pesawat, radar, dan infrastruktur fisik.
    - **Aplikasi (Browser, Game):** Maskapai penerbangan dan penumpang yang ingin lepas landas/mendarat.
    - **Operating System (Windows, Linux, macOS):** Sistem _Air Traffic Control_ (ATC) yang mengatur jadwal, mengelola lalu lintas, mencegah tabrakan, dan memastikan keamanan.

---

2. Lapisan Hak Akses Sistem (System Privilege Layers)

Untuk mencegah konflik dan menjaga keamanan sistem, OS membagi ruang kerja menjadi dua tingkat hak akses:

|Lapisan|Penjelasan & Hak Akses|Analogi Bandara|
|---|---|---|
|****Kernel Space****|Inti OS yang paling terlindungi (_privileged_). Memiliki akses penuh dan langsung ke CPU, RAM, penyimpanan, dan seluruh _hardware_.|Menara kontrol (ATC) yang terkunci ketat; hanya petugas berwenang yang boleh mengendalikan radar & landasan.|
|****User Space****|Ruang tempat aplikasi standar berjalan. Dilarang menyentuh _hardware_ secara langsung. Jika butuh akses (misal: simpan file atau koneksi Wi-Fi), aplikasi harus mengirim permintaan lewat **System Call** ke Kernel.|Maskapai & penumpang di darat; tidak boleh masuk menara kontrol dan harus meminta izin lewat radio (_system call_).|

---

3. Tugas Utama Operating System (Core Duties)

|Tanggung Jawab|Fungsi Utama|Contoh Praktis|
|---|---|---|
|****Process Management****|Membuat, menjadwalkan, memprioritaskan, dan menghentikan program yang berjalan dengan membagi waktu CPU (_multitasking_).|Membuka browser, pemutar musik, dan media sosial bersamaan tanpa komputer macet.|
|****Memory Management****|Mengalokasikan RAM untuk tiap proses, mengisolasi memori antar-aplikasi agar tidak saling menabrak, dan menggunakan _virtual memory_ saat RAM menipis.|Menjalankan banyak aplikasi sekaligus dan mengembalikan kapasitas RAM saat aplikasi ditutup.|
|****File System Management****|Mengatur struktur folder, penamaan, jalur (_path_), izin akses (_permissions_), serta _metadata_ (ukuran, tipe, waktu pembuatan).|Membuat folder baru, menyimpan foto, atau mengubah izin file menjadi _read-only_.|
|****User Management****|Mengelola banyak akun pengguna, autentikasi, dan pembatasan hak akses antar-akun.|Login menggunakan kata sandi sehingga file pribadimu tidak bisa dibuka akun pengguna lain.|
|****Device Management****|Memuat _driver_ dan menyediakan _Hardware Abstraction Layer_ (HAL) agar aplikasi bisa berkomunikasi dengan perangkat tambahan.|Mencolokkan mouse, printer, atau hard disk eksternal dan langsung bisa digunakan.|

---

4. Fondasi Keamanan OS (OS Security)

Sebelum antivirus atau _firewall_ pihak ketiga dipasang, OS sudah menerapkan empat perlindungan dasar:

1. **Authentication:** Memverifikasi identitas pengguna (kata sandi login, biometrik).
2. **Permissions:** Mengatur apa saja yang boleh dibaca (_read_), ditulis (_write_), atau dijalankan (_execute_) oleh tiap user dan aplikasi.
3. **Isolation:** Mengurung setiap proses dalam ruang terisolasi (pemisahan _Kernel/User space_).
4. **System Protection:** Melindungi file dan pengaturan inti sistem dari perubahan tanpa izin.

---

5. Cara Berinteraksi dengan OS (GUI vs. CLI)

|Metode Interaksi|Cara Kerja & Analogi|Kelebihan & Kekurangan|
|---|---|---|
|****Graphical User Interface (GUI)****|Berinteraksi lewat tampilan visual (ikon, jendela, menu) dengan klik mouse. _Analogi: mengetuk ikon tujuan di aplikasi peta._|Ramah pemula dan visual, namun lebih lambat untuk tugas berulang serta memakan banyak RAM/CPU.|
|****Command-Line Interface (CLI)****|Berinteraksi dengan mengetikkan perintah teks dan sintaks spesifik. _Analogi: memasukkan koordinat GPS secara langsung._|Sangat cepat, presisi, efisien sumber daya, dan wajib dikuasai untuk otomasi maupun _penetration testing_.|

---

6. Lanskap & Kategori Sistem Operasi di Dunia Nyata

| Kategori OS             | Kegunaan Utama                                                      | Karakteristik Kunci                                                                            | Contoh Keluarga & Versi                                                                                                                        |
| ----------------------- | ------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| ****Desktop****         | Komputer pribadi, kerja harian, gaming, pembuatan konten.           | Tampilan grafis kaya, _multitasking_ aplikasi pengguna.                                        | • **Windows:** Windows 10, Windows 11  <br>• **macOS:** Sonoma (14), Sequoia (15), Tahoe (26)  <br>• **Linux:** Ubuntu, Debian, Fedora         |
| ****Server****          | _Web hosting_, database, layanan cloud, infrastruktur _back-end_.   | _Headless_ (tanpa GUI), stabilitas tinggi (_uptime_ maksimal), _multi-user_, akses jarak jauh. | • **Windows:** Server 2016, 2019, 2022, 2025  <br>• **Linux:** Ubuntu Server, Debian, CentOS, Red Hat  <br>• **Unix:** IBM AIX, Oracle Solaris |
| ****Mobile****          | Smartphone dan tablet.                                              | Antarmuka layar sentuh, hemat baterai, isolasi aplikasi (_sandboxing_).                        | • **Android:** Android 14–16  <br>• **iOS:** iOS 17, 18, 26                                                                                    |
| ****Embedded & IoT****  | Peralatan rumah tangga, mobil, router, smart TV, kontrol pesawat.   | Ukuran sangat ringan (_tiny footprint_), berjalan di hardware terbatas.                        | • **Embedded Linux:** OpenWrt, Ubuntu Core, Yocto Project  <br>• **Real-Time OS (RTOS):** FreeRTOS, VxWorks, QNX                               |
| ****Virtual & Cloud**** | Mesin lab virtual, _container_, _cloud instances_ di _data center_. | Ringan, skalabel, dan cepat dijalankan (_rapid deployment_).                                   | • **Cloud/VM:** Ubuntu LTS, Amazon Linux, Rocky Linux  <br>• **Container-optimized:** Alpine Linux, Bottlerocket AWS, Flatcar Linux            |

---

7. Ringkasan Praktik Lab & Terminologi Kunci

- **Praktik Lab:** Melakukan investigasi sistem pada mesin virtual bekas menggunakan pintasan _About This Computer_ dan direktori _Home_ untuk mengidentifikasi distribusi OS (**Ubuntu Linux**), versi rilis, spesifikasi perangkat keras, serta struktur file di dalamnya.
- **Insight untuk Red Team:** Memahami kategori OS target saat melakukan pemindaian (_enumeration_) sangat krusial—misalnya, mayoritas _web server_ berjalan di atas **Linux** (seperti Ubuntu Server/Debian), sehingga penguasaan CLI Linux dan pemahaman pemisahan _User Space_ vs. _Kernel Space_ menjadi fondasi utama saat melakukan _Privilege Escalation_.