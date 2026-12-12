Write-Up: Defensive Security Intro

- **Platform:** TryHackMe (Pre Security Path)
- **Tingkat Kesulitan:** Easy (Beginner / Intro)
- **Peran Simulasi:** Junior SOC Analyst (Blue Team)
- **Tanggal Pengerjaan:** 2026-12-12
- **Fokus Teknik:** Brute-Force Detection, Account Containment, Threat Intelligence Attribution, Incident Reporting

---

1. Ringkasan Eksekutif (Executive Summary)

Pada simulasi operasional keamanan di **FakeBank**, sistem pemantauan mendeteksi ratusan percobaan login gagal (_brute-force attack_) secara beruntun yang menargetkan akun pengguna **`dave.saunders`**. Berdasarkan analisis _dashboard_ pemantauan, aktivitas serangan ini dikaitkan dengan kelompok ancaman siber **ShadowFigures** yang kerap menargetkan institusi perbankan. Tim SOC segera melakukan mitigasi dengan menonaktifkan akun `dave.saunders` sebelum kata sandi berhasil ditebak, memperbarui basis data _Threat Intelligence_ internal terkait taktik ShadowFigures, serta menyusun _Incident Report_ resmi sebagai dokumentasi dan evaluasi pertahanan.

---

2. Deteksi & Identifikasi Ancaman (Detection & Analysis)

Analisis Dashboard Pemantauan

- **Anomali Terdeteksi:** Ratusan percobaan login dalam waktu singkat menuju sistem autentikasi FakeBank.
- **Target Akun:** `dave.saunders`
- **Jenis Serangan:** _Credential Brute-Force Attack_ (upaya menebak kata sandi secara berulang-ulang).
- **Atribusi Ancaman (_Threat Actor_):** Kelompok **ShadowFigures** (aktor ancaman yang dikenal menyasar sektor perbankan).

---

3. Penanganan Insiden & Respons (Containment, Intelligence & Reporting)

Sesuai alur kerja _Incident Response_ pada tim _Defensive Security_, dilakukan tiga langkah penanganan berurutan:

A. Containment (Menghentikan Serangan)

- **Tindakan:** Menonaktifkan (_disable / lock_) akun **`dave.saunders`** melalui panel manajemen akun FakeBank.
- **Tujuan:** Memutus peluang penyerang mendapatkan akses masuk sebelum proses _brute-force_ berhasil menemukan kata sandi yang valid.

B. Threat Intelligence (Pembaruan Intelijen Ancaman)

- **Tindakan:** Memasukkan catatan aktivitas terbaru kelompok **ShadowFigures** ke dalam sistem _Threat Intelligence_ FakeBank.
- **Tujuan:** Berbagi informasi mengenai taktik, teknik, dan target terbaru dari kelompok penyerang agar tim keamanan internal maupun organisasi mitra dapat mengantisipasi serangan lanjutan.

C. Incident Reporting (Pelaporan Insiden)

- **Tindakan:** Menyusun dan mengirimkan _Incident Report_ formal menggunakan sistem pelaporan FakeBank yang merangkum kronologi serangan, akun terdampak, aktor ancaman, dan tindakan pemulihan yang telah diambil.
- **Tujuan:** Dokumentasi audit keamanan, bahan evaluasi peningkatan sistem deteksi, serta materi pelatihan bagi tim SOC.

---

4. Pelajaran Kunci & Sudut Pandang Red Team (Lessons Learned)

- **Konsep Defensive Security yang Dipelajari:**
    - **Kecepatan _Containment_:** Dalam serangan _brute-force_, mengunci akun target sesegera mungkin adalah langkah krusial untuk mencegah pembobolan (_account takeover_).
    - **Siklus _Threat Intelligence_:** Intelijen ancaman hanya efektif jika terus diperbarui dengan temuan insiden terbaru untuk memprediksi langkah penyerang berikutnya.
    - **Pentingnya _Incident Report_:** Setiap insiden harus didokumentasikan secara terstruktur agar organisasi belajar dari celah yang terjadi.
- **Insight untuk Red Team (Catatan Penting):**
    - Melakukan serangan _brute-force_ dengan kecepatan tinggi (ratusan percobaan sekaligus) pada satu akun akan langsung memicu _alert_ pada sistem pemantauan SOC dan berisiko membuat akun target langsung dikunci (_account lockout_).
    - Dalam skenario _Red Team_, teknik seperti _password spraying_ (mencoba 1–2 kata sandi umum ke banyak akun dengan jeda waktu lambat) lebih sering digunakan dibandingkan _brute-force_ agresif pada satu akun agar tidak terdeteksi oleh _dashboard_ pemantauan.