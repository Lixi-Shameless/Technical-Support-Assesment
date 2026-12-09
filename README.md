# Simulasi AI-Assisted Technical Support

Dokumentasi penyelesaian simulasi **AI-Assisted Technical Support** untuk **Kasus 1** dan **Kasus 2** berdasarkan pedoman **R01–R08**, bukti **A01–A06**, serta bukti **N01–N05**[cite: 2, 7, 8]. Catatan: draf pesan klien/pengguna bersifat simulasi dan tidak dikirim sungguhan[cite: 6, 13].

---

## 1. Tabel Triage Tiga Tiket

*(T0 = waktu pengiriman eskalasi P1; data terbaru paket bukti Kasus 1 hingga snapshot 09:10 WIB dan Kasus 2 pada N05 pukul 09:09 WIB. Tidak ada perubahan yang telah diotorisasi, R05.)*[cite: 2, 8]

| Aspek | APP-01 (Koordinator Unit A — 09:02 WIB) | APP-02 (Pengguna Remote Unit B — 09:04 WIB) | IT-01 (PIC Klien, PC-A — 09:06 WIB) |
| :--- | :--- | :--- | :--- |
| **Kelompok / Tautan Insiden** | Dipertahankan sebagai tiket terpisah dan ditautkan ke insiden induk portal bersama APP-02 (gejala sama: `GET /api/work-items` gagal HTTP 503 di A03 & A05; R08) | Dipertahankan sebagai tiket terpisah dan ditautkan ke insiden induk portal yang sama (gejala sama, waktu muncul sama di A03, probe remote 09:05 WIB juga 503 di A05, tidak terbatas pada jaringan kantor; dugaan kesamaan penyebab menunggu verifikasi tim aplikasi) | Insiden terpisah, **tidak ditautkan** ke insiden induk portal (mekanisme gejala berbeda; N04 bukan hasil tes Portal Operasional) |
| **Prioritas Sementara** | **P1** | **P1** (mengikuti insiden induk) | **P2** |
| **Alasan Dampak & Urgensi** | Fungsi daftar pekerjaan sebagai bagian proses kerja utama multiuser tidak tersedia (14 pengguna unit A dilaporkan tertahan; jumlah unik belum diverifikasi) dan belum ada workaround terkonfirmasi (R01, R02) | Gejala sama teramati dari koneksi remote (A05); 3 pengguna remote dilaporkan, daftar/deduplikasi belum tersedia. Mengikuti insiden induk layanan multiuser (dapat diperbarui jika ada bukti baru, R02) | Satu workstation terhambat signifikan (tidak bisa membuka intranet dan webmail internal sejak 08:55 WIB) sementara PC-B di sebelah sehat (N04), tanpa bukti gangguan luas (R02); Word offline tetap bisa dipakai |
| **Owner Tujuan** | **Tim Aplikasi/Platform** (satu owner untuk insiden induk; Lead Support sebagai koordinator & penentu prioritas, R04) | Sama dengan APP-01 (**Tim Aplikasi/Platform**), tanpa owner kedua | **Tim IT Office/Network** (R04; setelah izin PIC/otoritas IT sesuai R05) |
| **Status** | Terbuka, tertaut insiden induk, menunggu eskalasi dan investigasi; belum ada ETA atau perubahan terotorisasi | Terbuka, tertaut insiden induk, menunggu eskalasi dan investigasi | Terbuka, menunggu izin PIC/otoritas IT; izin perubahan belum diberikan |
| **Aksi Berikutnya** | Dokumentasikan laporan & bukti, kirim eskalasi P1, minta daftar pengguna terdampak serta waktu mulai yang dirasakan ke PIC klien, dan siapkan draf update klien | Minta daftar pengguna remote ke PIC klien (untuk deduplikasi dengan APP-01) dan konfirmasi gejala, lalu catat di tiket | Minta pengguna menyimpan dokumen Word offline yang belum disimpan, catat baseline, minta izin akses/perubahan ke PIC/otoritas IT, dan teruskan ke Tim IT Office/Network |
| **Waktu Follow-up (R03)** | Eskalasi segera; cek acknowledgment pada `T0 + 5 menit`; update klien paling lambat tiap `15 menit` | Sama dengan APP-01 melalui satu jalur komunikasi insiden induk | Tetapkan owner IT office dan berikan update dalam **30 menit** |

- **Urutan Penanganan & Delegasi**:
  1. **Eskalasi P1 portal (APP-01 & APP-02) diprioritaskan lebih dahulu** karena berdampak multiuser pada proses kerja utama tanpa workaround terkonfirmasi (R01, R02), tanpa menunda eskalasi portal saat menangani IT-01[cite: 9].
  2. **IT-01 (P2) ditangani paralel** dan didelegasikan ke **Tim IT Office/Network** setelah izin PIC/otoritas IT tersedia (R04, R05)[cite: 9].
  3. **Peran**: **Lead Support** mengoordinasikan dan menentukan prioritas; **Tim Aplikasi/Platform** menjadi satu owner teknis insiden portal; **Tim IT Office/Network** menjadi owner teknis IT-01; **PIC klien** memberikan izin akses/perubahan, data pengguna/waktu gangguan, dan konfirmasi pemulihan; **Intern** melakukan intake, dokumentasi, analisis bukti, draf komunikasi, dan usulan tindakan/tes berisiko rendah tanpa melempar tiket tanpa follow-up (R04)[cite: 9].

---

## 2. Kasus 1: Analisis, Incident Report/Eskalasi, dan Draft Komunikasi

### Incident Report & Draft Eskalasi
**Judul:** `[P1] Portal Operasional: GET /api/work-items 503 (APP-01, APP-02)`[cite: 3]

- **Awal gangguan teramati**: Respons sukses terakhir tercatat `08:59:12 WIB` (HTTP 200 dalam `180 ms`, A02); kegagalan pertama tercatat `09:01:08 WIB` (HTTP 503 dalam `3000 ms`, error `DB_POOL_ACQUIRE_TIMEOUT`, A03); laporan masuk `09:02 WIB` (APP-01) dan `09:04 WIB` (APP-02). Waktu mulai sebenarnya berada di antara `08:59:12` dan `09:01:08 WIB` dan belum dapat dipastikan dari sampel log[cite: 3].
- **Dampak dilaporkan vs. terverifikasi**:
  - *Pengguna*: Dilaporkan 14 pengguna unit A dan 3 pengguna remote unit B (jumlah unik belum diverifikasi, daftar deduplikasi belum tersedia). Terverifikasi: belum ada verifikasi jumlah pengguna; sampel log tidak mewakili seluruh pengguna (R08)[cite: 4].
  - *Fungsi*: Dilaporkan halaman daftar pekerjaan gagal (`Service Unavailable` / `503`). Terverifikasi: `GET /api/work-items` gagal HTTP `503` dari lokasi kantor dan remote (A03, A05)[cite: 4].
  - *Aplikasi*: Dilaporkan tidak ada rincian tambahan. Terverifikasi: pool koneksi DB penuh (`app_db_pool_in_use=30`, `app_db_pool_max=30`, `app_db_pool_waiters=12`, A06)[cite: 4].
- **Bukti pendukung**:
  1. **A03 (09:01–09:04 WIB)**: Tiga kejadian HTTP `503` (`09:01:08`, `09:02:40`, `09:04:15`) durasi `3000 ms`, diawali error `DB_POOL_ACQUIRE_TIMEOUT` pada `09:01:08`[cite: 4].
  2. **A06 (09:05 WIB)**: Pool koneksi penuh (`30/30` terpakai) dengan `12` waiters[cite: 4].
  3. **A05 (09:05 WIB)**: Probe fungsi bisnis (`GET /api/work-items`) mengembalikan `503` di lokasi kantor dan remote; belum ada hasil probe baru hingga snapshot `09:10`[cite: 4].
  4. **A04 (09:03 WIB)**: `GET /healthz` mengembalikan `200` (`alive`), yang hanya menandakan liveness proses dan bukan pemeriksaan dependensi database atau fungsi bisnis (R01)[cite: 4].
  5. **A02 (08:59:12 WIB)**: Pembanding kondisi sehat tercatat (`200` dalam `180 ms`)[cite: 4].
- **Hipotesis utama & satu hipotesis alternatif**:
  - *Hipotesis utama*: Saturasi pool koneksi database aplikasi (`30/30` terpakai, `12` waiters) membuat permintaan `GET /api/work-items` gagal memperoleh koneksi dalam `3000 ms` (`DB_POOL_ACQUIRE_TIMEOUT` / HTTP `503`) meski proses aplikasi tetap hidup (A03, A04, A06); penyebab pool penuh belum diketahui[cite: 4].
  - *Hipotesis alternatif*: Regresi atau perubahan dari rilis aplikasi v2.4 (`08:58 WIB`, A01 — saat ini baru korelasi waktu tanpa detail perubahan, hasil regresi, atau rencana rollback), atau perlambatan/lock pada database maupun dependensi hilir yang menahan koneksi lebih lama hingga pool habis[cite: 4].
- **Data tambahan yang diperlukan**: Status kesehatan server database, query lambat, dan lock; jejak koneksi (pemegang 30 koneksi dan durasinya); konfigurasi sebelum/sesudah rilis, detail perubahan v2.4, hasil regresi, dan opsi rollback; probe terbaru setelah `09:10 WIB` dan tren pool; daftar pengguna unik serta waktu mulai yang dirasakan dari PIC klien; serta konfirmasi ada tidaknya workaround (saat ini belum ada yang disetujui, R01)[cite: 5].
- **Tim tujuan & permintaan tindakan spesifik**:
  - *Lead Support & on-call Tim Aplikasi/Platform (owner insiden)*: Beri acknowledgment dan tetapkan PIC investigasi; periksa log backend, pemakaian pool koneksi, dan kondisi database/dependensi; nilai kontribusi rilis v2.4 dan putuskan opsi mitigasi (termasuk rollback atau perubahan layanan, kewenangan tim aplikasi sesuai R04–R05); konfirmasi hasil probe setelah mitigasi[cite: 5]
