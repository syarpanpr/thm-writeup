Notes: Windows Basics

- **Platform:** TryHackMe (Pre Security Path)
- **OS Lab:** Windows Server 2019
- **Tanggal:** 2026-12-13

---

1. Tipe Akun di Windows (Level Hak Akses)

Sebelum masuk ke Desktop, sistem bakal ngecek identitasmu (_authentication_). Hak akses tiap user dibagi jadi 3:

- **Guest:** Akun tamu sementara, izinnya super terbatas, nggak bisa ubah pengaturan apa-apa.
- **Standard:** Akun user harian. Bisa buka aplikasi dan ubah setting pribadi, tapi nggak bisa ngotak-ngatik sistem utama.
- **Administrator:** Akun "dewa" di Windows (setara `root` di Linux). Bisa instal aplikasi, ubah konfigurasi sistem, dan ngatur akun lain.

---

2. Bagian Utama Tampilan Windows

- **Desktop:** Layar utama tempat naruh file, folder, dan _shortcut_ (ibarat ruang tunggu utama).
- **Taskbar:** Bilah panjang di bawah layar buat akses cepat:
    - **Start Menu:** Tombol logo Windows di pojok kiri bawah buat buka aplikasi, _Settings_, atau _Shut down/Restart_.
    - **Search & Task View:** Buat nyari file/aplikasi cepat dan ngintip semua jendela yang lagi kebuka.
    - **System Tray (Pojok Kanan):** Info Wi-Fi/jaringan, suara, jam/kalender, dan notifikasi.

---

3. File Explorer & Jalur Folder (_File Path_)

- Windows nyusun folder secara berjenjang mulai dari huruf _drive_ (misal `C:\`), dan pemisahnya pakai garis miring terbalik (`\`).
- **Contoh Path:** `C:\Users\Administrator\Desktop\TryHatMe Onboarding`
- Folder standar yang paling sering dipakai: `Desktop`, `Documents`, dan `Downloads`.

---

4. Instal, Update, & Hapus Aplikasi

- **Update:** Lewat **Windows Update** (di _Settings_) buat nutup celah keamanan (_security patch_), atau lewat fitur update bawaan masing-masing aplikasi.
- **Install:** Bisa lewat **Microsoft Store** (aman & terkurasi, tapi nggak ada di Windows Server) atau unduh file installer **`.exe`** / **`.msi`** dari web resmi (di lab: instal `TryHatMeWelcome`).
- **Uninstall:** Bisa lewat _Settings (Add or remove programs)_, _Control Panel (Uninstall a program)_, atau _uninstaller_ bawaan aplikasinya.

---

5. Settings, Control Panel & Task Manager

Settings vs. Control Panel

- **Windows Settings:** Menu pengaturan versi modern (tampilan simpel buat atur layar, jaringan, akun, update).
- **Control Panel:** Menu pengaturan versi klasik (_legacy_) yang masih nyimpen setting teknis tingkat lanjut.

Task Manager (Intip Aktivitas Sistem Real-Time)

Punya **5 tab utama** yang penting banget buat dipahami:

1. **Processes:** Aplikasi dan proses latar belakang yang lagi jalan + seberapa berat makan CPU/RAM. _(Red Team: buat ngecek ada antivirus jalan atau nggak)._
2. **Performance:** Grafik pemakaian CPU, RAM, Disk, dan Jaringan.
3. **Users:** Siapa aja akun yang lagi _login_ di komputer itu.
4. **Details:** Info teknis proses lengkap sama nomor **PID (Process ID)** dan nama file `.exe`-nya. _(Red Team: kepake buat nyuntik/mindahin payload ke proses tertentu)._
5. **Services:** Daftar layanan sistem yang berjalan di latar belakang (_Running / Stopped_). _(Red Team: sering jadi celah buat naik hak akses / Privilege Escalation)._

---

6. Keamanan Bawaan Windows (_Native Security_)

Windows Security (4 Bagian Utama)

1. **Virus & threat protection:** Antivirus bawaan (Windows Defender) buat deteksi dan _scan_ file berbahaya (di lab: coba _Custom Scan_ ke folder `TryHatMe Onboarding` dan nemu file tes).
2. **Firewall & network protection:** Ngatur lalu lintas jaringan masuk & keluar.
3. **App & browser control:** Ngeblokir aplikasi atau web mencurigakan.
4. **Device security:** Perlindungan berbasis _hardware_.

Windows Defender Firewall (3 Profil Jaringan)

Firewall nyaring koneksi berdasarkan jenis jaringan yang lagi tersambung:

- **Domain:** Kalau komputer nyambung ke jaringan kantor/perusahaan.
- **Private:** Jaringan yang dipercaya (Wi-Fi rumah atau jaringan lab).
- **Public:** Jaringan umum yang nggak aman (Wi-Fi kafe/bandara)—aturannya paling ketat.
- Di menu **Advanced settings**, kita bisa ngatur aturan spesifik untuk trafik masuk (**Inbound**) dan keluar (**Outbound**).