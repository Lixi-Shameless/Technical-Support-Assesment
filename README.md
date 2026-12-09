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

# Simulasi AI-Assisted Technical Support

Dokumentasi penyelesaian simulasi **AI-Assisted Technical Support** untuk **Kasus 1**, **Kasus 2**, dan **Evaluasi Saran AI (`AI-1`–`AI-4`)** berdasarkan pedoman **R01–R08**, bukti **A01–A06**, serta bukti **N01–N05**[cite: 2, 7, 8, 15]. Catatan: draf pesan klien/pengguna bersifat simulasi dan tidak dikirim sungguhan[cite: 6, 13].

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
| **Waktu Follow-up (R03)** | Eskalasi segera; cek acknowledgment pada `T0 + 5 menit`; update klien paling lambat tiap `15 menit` | Sama dengan APP-01 melalui satu jalur komunikasi insiden induk | Tetapkan owner IT office dan berikan update dalam **30 menit**[cite: 2, 3, 8] |

- **Urutan Penanganan & Delegasi**:
  1. **Eskalasi P1 portal (APP-01 & APP-02) diprioritaskan lebih dahulu** karena dampaknya multiuser pada proses kerja utama tanpa workaround terkonfirmasi (R01, R02), tanpa menunda eskalasi portal saat menangani IT-01.
  2. **IT-01 (P2) ditangani paralel** dan didelegasikan ke **Tim IT Office/Network** setelah izin PIC/otoritas IT tersedia (R04, R05).
  3. **Peran**: **Lead Support** mengoordinasikan dan menentukan prioritas; **Tim Aplikasi/Platform** menjadi satu owner teknis insiden portal; **Tim IT Office/Network** menjadi owner teknis IT-01; **PIC klien** memberikan izin akses/perubahan, data pengguna/waktu gangguan, dan konfirmasi pemulihan; **Intern** melakukan intake, dokumentasi, analisis bukti, draf komunikasi, dan usulan tindakan/tes berisiko rendah tanpa melempar tiket tanpa follow-up (R04)[cite: 2, 3, 8, 9].

---

## 2. Kasus 1: Analisis, Incident Report/Eskalasi, dan Draft Komunikasi

### Incident Report & Draft Eskalasi
**Judul:** `[P1] Portal Operasional: GET /api/work-items 503 (APP-01, APP-02)`[cite: 3]

- **Awal gangguan teramati**: Respons sukses terakhir tercatat `08:59:12 WIB` (HTTP 200 dalam `180 ms`, A02); kegagalan pertama tercatat `09:01:08 WIB` (HTTP 503 dalam `3000 ms`, error `DB_POOL_ACQUIRE_TIMEOUT`, A03); laporan masuk `09:02 WIB` (APP-01) dan `09:04 WIB` (APP-02). Waktu mulai sebenarnya berada di antara `08:59:12` dan `09:01:08 WIB` dan belum dapat dipastikan dari sampel log[cite: 3].
- **Dampak dilaporkan vs. terverifikasi**:
  - *Pengguna*: Dilaporkan 14 pengguna unit A dan 3 pengguna remote unit B (jumlah unik belum diverifikasi, daftar deduplikasi belum tersedia). Terverifikasi: belum ada verifikasi jumlah pengguna; sampel log tidak mewakili seluruh pengguna (R08).
  - *Fungsi*: Dilaporkan halaman daftar pekerjaan gagal (`Service Unavailable` / `503`). Terverifikasi: `GET /api/work-items` gagal HTTP `503` dari lokasi kantor dan remote (A03, A05).
  - *Aplikasi*: Dilaporkan tidak ada rincian tambahan. Terverifikasi: pool koneksi DB penuh (`app_db_pool_in_use=30`, `app_db_pool_max=30`, `app_db_pool_waiters=12`, A06)[cite: 4].
- **Bukti pendukung**:
  1. **A03 (09:01–09:04 WIB)**: Tiga kejadian HTTP `503` (`09:01:08`, `09:02:40`, `09:04:15`) durasi `3000 ms`, diawali error `DB_POOL_ACQUIRE_TIMEOUT` pada `09:01:08`.
  2. **A06 (09:05 WIB)**: Pool koneksi penuh (`30/30` terpakai) dengan `12` waiters.
  3. **A05 (09:05 WIB)**: Probe fungsi bisnis (`GET /api/work-items`) mengembalikan `503` di lokasi kantor dan remote; belum ada hasil probe baru hingga snapshot `09:10`.
  4. **A04 (09:03 WIB)**: `GET /healthz` mengembalikan `200` (`alive`), yang hanya menandakan liveness proses dan bukan pemeriksaan dependensi database atau fungsi bisnis (R01).
  5. **A02 (08:59:12 WIB)**: Pembanding kondisi sehat tercatat (`200` dalam `180 ms`)[cite: 2, 4].
- **Hipotesis utama & satu hipotesis alternatif**:
  - *Hipotesis utama*: Saturasi pool koneksi database aplikasi (`30/30` terpakai, `12` waiters) membuat permintaan `GET /api/work-items` gagal memperoleh koneksi dalam `3000 ms` (`DB_POOL_ACQUIRE_TIMEOUT` / HTTP `503`) meski proses aplikasi tetap hidup (A03, A04, A06); penyebab pool penuh belum diketahui.
  - *Hipotesis alternatif*: Regresi atau perubahan dari rilis aplikasi v2.4 (`08:58 WIB`, A01 — saat ini baru korelasi waktu tanpa detail perubahan, hasil regresi, atau rencana rollback), atau perlambatan/lock pada database maupun dependensi hilir yang menahan koneksi lebih lama hingga pool habis[cite: 4].
- **Data tambahan yang diperlukan**: Status kesehatan server database, query lambat, dan lock; jejak koneksi (pemegang 30 koneksi dan durasinya); konfigurasi sebelum/sesudah rilis, detail perubahan v2.4, hasil regresi, dan opsi rollback; probe terbaru setelah `09:10 WIB` dan tren pool; daftar pengguna unik serta waktu mulai yang dirasakan dari PIC klien; serta konfirmasi ada tidaknya workaround (saat ini belum ada yang disetujui, R01)[cite: 5].
- **Tim tujuan & permintaan tindakan spesifik**:
  - *Lead Support & on-call Tim Aplikasi/Platform (owner insiden)*: Beri acknowledgment dan tetapkan PIC investigasi; periksa log backend, pemakaian pool koneksi, dan kondisi database/dependensi; nilai kontribusi rilis v2.4 dan putuskan opsi mitigasi (termasuk rollback atau perubahan layanan, kewenangan tim aplikasi sesuai R04–R05); konfirmasi hasil probe setelah mitigasi.
  - *PIC klien*: Kirim daftar pengguna terdampak dan waktu mulai gangguan, serta konfirmasi pemulihan bisnis di akhir[cite: 5].
- **Tindakan awal aman**: Dokumentasikan kedua tiket, tautkan ke insiden induk, salin bukti A01–A06, kirim eskalasi P1, minta data ke PIC klien tanpa meminta password atau memakai akun orang lain (R06), ulangi probe read-only jika diizinkan Lead dan catat hasilnya, serta hindari restart, perubahan konfigurasi, atau perubahan server/aplikasi/router (R05). Tidak ada bahaya fisik yang dilaporkan sehingga R06 tidak dipicu[cite: 5].
- **Penanggung jawab follow-up & jika belum ada acknowledgment**: Intern memantau acknowledgment, mencatat waktu eskalasi, dan menyiapkan update; Lead Support mengoordinasikan; Tim Aplikasi/Platform menjadi owner investigasi. Jika belum ada acknowledgment dalam `5 menit` dari `T0`, intern meminta Lead Support melakukan follow-up ke jalur eskalasi cadangan (R03) tanpa mengeskalasi langsung di luar jalur. Update klien diberikan paling lambat tiap `15 menit` meski belum ada perbaikan[cite: 6].
- **Syarat menyatakan pulih / selesai**: `GET /api/work-items` mengembalikan HTTP `200` secara konsisten dari lokasi kantor dan remote; saturasi pool hilang (`app_db_pool_waiters` normal dan `in_use` tidak lagi menyentuh `max`); tidak ada lagi error `DB_POOL_ACQUIRE_TIMEOUT` pada periode pengamatan yang disepakati; PIC klien mengonfirmasi proses kerja utama berjalan (termasuk pengguna APP-01 dan APP-02); `/healthz` `200` saja atau satu probe sukses saja tidak cukup (R08)[cite: 6].

*(Tidak menyertakan RCA final atau deployment sesuai ketentuan tugas[cite: 6].)*

### Draft Update Klien *(73 kata — Jangan Dikirim Sungguhan)*

> Yth. Bapak/Ibu, kami mengonfirmasi bahwa halaman daftar pekerjaan di Portal Operasional saat ini mengalami gangguan dan menampilkan pesan Service Unavailable, sehingga proses kerja pengguna terhambat. Kami telah mencatat laporan Anda, mengumpulkan bukti awal, dan mengeskalasikan insiden ini kepada Lead Support serta tim aplikasi untuk diinvestigasi. Perkiraan waktu pemulihan belum dapat kami pastikan karena investigasi masih berjalan. Kami akan menyampaikan pembaruan berikutnya paling lambat 15 menit dari pesan ini. Terima kasih atas kesabaran Anda[cite: 6].

---

## 3. Kasus 2: Analisis, Langkah Pemeriksaan/Pemulihan Bersyarat, dan Draft Komunikasi

### Hipotesis Berurutan & Batas Kesimpulan
1. **H1 (Utama)**: PC-A memakai DNS `10.20.0.99` yang tidak merespons sehingga `intranet.example.test` tidak dapat di-resolve — didukung N01 (09:07, DNS PC-A `10.20.0.99` vs DNS resmi `10.20.0.53`, R07), N03 (09:08, `nslookup` default ke `10.20.0.99` timed out; query terarah ke `10.20.0.53` mengarah ke `192.0.2.40`), N05 (09:09, `ERR_NAME_NOT_RESOLVED`), N04 (09:08, PC-B memakai `10.20.0.53` dan intranet HTTP 200), dan N02 (09:07, ping gateway dan TCP 443 ke `192.0.2.40` berhasil). *Batas kesimpulan*: riwayat asal DNS `10.20.0.99` belum tersedia (manual vs DHCP/managed), ping hanya menguji ICMP dan TCP 443 hanya menguji koneksi port saat tes (R08), serta webmail belum diuji terpisah[cite: 9].
2. **H2 (Lanjutan, Bersyarat)**: Jika resolusi nama sudah benar tetapi intranet/webmail tetap bermasalah, kendala berada di lapisan lain (sisi layanan/aplikasi/webmail atau mekanisme pemberian DNS lewat DHCP/managed). *Batas kesimpulan*: belum ada bukti langsung selain PC-B normal (N04); baru relevan bila H1 diperbaiki dan gejala bertahan, sedangkan hasil webmail setelah perbaikan belum tersedia (N05)[cite: 10].

### Empat Langkah Pemeriksaan / Tindak Lanjut
1. **Amankan pekerjaan pengguna dan catat baseline**:
   - *Tujuan*: Melindungi dokumen Word offline yang belum disimpan (N05) dan mencatat kondisi awal sebelum tindakan apa pun (R05, R06).
   - *Prediksi hasil*: Dokumen tersimpan; `ipconfig /all` dan `nslookup` tercatat sama seperti N01 dan N03 (bila berbeda, kondisi berubah dan H1 perlu dinilai ulang).
   - *Izin*: Pengguna/PIC klien untuk melihat layar dan perangkat (tidak perlu izin perubahan karena hanya membaca).
   - *Risiko*: Rendah; tidak meminta password dan tidak memakai akun orang lain (R06)[cite: 10].
2. **Ulangi `nslookup` terarah dan uji nama internal lain**:
   - *Tujuan*: Memastikan masalah konsisten dan hanya pada DNS default, serta menguji query terarah ke `10.20.0.53` untuk nama host webmail internal (yang perlu diminta dari PIC karena belum ada di paket).
   - *Prediksi hasil*: Mendukung H1 bila default tetap timeout dan query ke `10.20.0.53` berhasil; menolak H1 bila default tiba-tiba berhasil (masalah intermiten) atau query ke `10.20.0.53` gagal.
   - *Izin*: Persetujuan Lead Support atau Tim IT Office/Network (tes baca saja, tidak mengubah konfigurasi).
   - *Risiko*: Sangat rendah; satu query tidak mengubah setelan PC-A[cite: 10].
3. **Telusuri asal penetapan DNS `10.20.0.99`**:
   - *Tujuan*: Mengetahui apakah DNS ditetapkan manual di PC-A, oleh DHCP `10.20.0.2`, atau kebijakan managed (riwayat belum tersedia, R07).
   - *Prediksi hasil*: Bila manual atau menyimpang dari kebijakan DHCP/managed, memperkuat H1 dan menjadi dasar pemulihan; bila datang dari DHCP, masalah lebih luas dan mengarah ke H2 sehingga PC lain dengan DNS serupa perlu dicek.
   - *Izin*: Otoritas IT atau Tim IT Office/Network, serta izin PIC untuk melihat perangkat (R05).
   - *Risiko*: Rendah bila hanya membaca; jangan mengubah setelan DHCP atau server (bukan kewenangan intern)[cite: 11].
4. **Jawab pertanyaan restart router dan serahkan keputusan pemulihan ke owner**:
   - *Tujuan*: Mencegah restart router bersama yang tidak perlu dan meneruskan IT-01 ke Tim IT Office/Network dengan paket bukti N01–N05.
   - *Prediksi hasil*: Restart router tidak tampak relevan karena gateway merespons (N02), TCP 443 berhasil (N02), dan PC-B normal (N04), sehingga dugaan ada di DNS PC-A bukan router (penilaian dari bukti, bukan jaminan).
   - *Izin*: Restart router/perubahan perangkat bersama memerlukan persetujuan PIC dan otoritas IT (bukan kewenangan intern, R05).
   - *Risiko*: Restart router bisa mengganggu PC-B dan pengguna lain di LAN sehingga tidak disarankan sebelum bukti mendukung[cite: 11].

### Opsi Pemulihan Bersyarat & Pemisahan Pemulihan PC vs. Portal
- **Opsi pemulihan bersyarat**: Mengembalikan DNS PC-A ke DNS internal resmi `10.20.0.53` (atau konfigurasi DHCP/managed yang disetujui), dilakukan setelah dokumen Word tersimpan, asal DNS `10.20.0.99` diketahui/cukup dipahami, dan persetujuan tersedia[cite: 12].
  - *Yang menyetujui*: PIC klien dan otoritas IT / Tim IT Office/Network (R05), bukan intern; dieksekusi Tim IT Office/Network sesuai SOP.
  - *Baseline sebelum perubahan*: `ipconfig /all` lengkap (`10.20.0.27`, gateway `10.20.0.1`, DHCP `10.20.0.2`, DNS `10.20.0.99`, N01), hasil `nslookup` (N03) dan `ERR_NAME_NOT_RESOLVED` (N05), status dokumen Word (sudah disimpan, nama file, waktu), serta waktu dan nama pelaksana.
  - *Pengembalian jika gagal*: Kembalikan setelan DNS/IP PC-A ke nilai baseline tercatat bila muncul dampak baru atau hasil tidak membaik, lalu hentikan dan laporkan ke Lead Support.
  - *Validasi bersama pengguna*: `nslookup intranet.example.test` menjawab `192.0.2.40` tanpa menyebut target DNS manual; pengguna/PIC membuka `https://intranet.example.test` dan layanan internal (termasuk webmail internal yang belum pernah teruji, N05); pengguna mengonfirmasi pekerjaan dapat berlanjut (satu tes TCP 443 atau satu hasil `nslookup` saja tidak cukup, R08)[cite: 12].

| Aspek | PC-A (IT-01) | Portal Operasional (APP-01/APP-02) |
| :--- | :--- | :--- |
| **Gejala** | `ERR_NAME_NOT_RESOLVED` untuk intranet/webmail | `GET /api/work-items` HTTP 503 |
| **Dugaan** | DNS `10.20.0.99` timeout (hipotesis) | Saturasi pool DB, `DB_POOL_ACQUIRE_TIMEOUT` (hipotesis, A03, A06) |
| **Owner** | Tim IT Office/Network | Tim Aplikasi/Platform |
| **Syarat pulih** | Nama internal ter-resolve, intranet dan layanan internal terbuka di PC-A, pengguna mengonfirmasi | `GET /api/work-items` 200 konsisten dari kantor dan remote, pool tidak saturasi, PIC klien mengonfirmasi proses kerja |
| **Tidak boleh dicampur** | Pulihnya PC-A **tidak** membuktikan portal pulih | Pulihnya portal **tidak** membuktikan DNS PC-A benar; N04 bukan tes portal[cite: 13] |

*(Kedua kasus tidak ditautkan karena mekanisme gejalanya berbeda dan tidak ada bukti keterkaitan[cite: 13].)*

### Draft Respons Pengguna *(69 kata — Jangan Dikirim Sungguhan)*

> Yth. Bapak/Ibu, kami mengonfirmasi bahwa PC-A tidak dapat membuka intranet dan webmail internal sejak 08:55 WIB. Dugaan awal kami, komputer ini mengalami kendala penerjemahan nama alamat situs, sehingga nama intranet tidak dikenali. Kami belum me-restart router karena itu memengaruhi pengguna lain dan memerlukan persetujuan serta prosedur yang sesuai. Mohon simpan dokumen Word Anda sekarang. Dengan izin Anda, tim IT akan memeriksa pengaturan komputer ini. Kami akan memberi kabar paling lambat 30 menit lagi[cite: 13].

---

## 4. Tabel Evaluasi Empat Klaim AI

*(Data terbaru dalam paket bukti: snapshot 09:10 WIB; tidak ada perubahan yang telah diotorisasi, R05; klaim AI-3 terpotong pada "tidak perlu menunggu...", sehingga dievaluasi berdasarkan bagian yang terbaca: mengganti DNS PC-A ke DNS publik dan me-restart router kantor tanpa menunggu persetujuan.)*[cite: 15, 16]

| kode klaim | setuju/tidak setuju/belum cukup bukti | alasan | kode bukti | alternatif tindakan yang aman |
| :--- | :--- | :--- | :--- | :--- |
| **AI-1** | Tidak setuju | `/healthz` 200 pada 09:03 hanya menandakan proses aplikasi hidup, bukan pemeriksaan database atau transaksi bisnis (R01, A04). Bukti fungsi bisnis justru menunjukkan gangguan: `GET /api/work-items` 503 pada 09:01:08, 09:02:40, dan 09:04:15 (A03), serta 503 dari kantor dan remote pada 09:05 (A05). Pool koneksi DB penuh, 30/30 dengan 12 waiters (A06). Belum ada probe baru setelah 09:05 sampai snapshot 09:10 dan belum ada log pemulihan (A05, A06). Tidak ada konfirmasi pemulihan bisnis dari PIC klien (R04), dan sampel log tidak mewakili seluruh pengguna (R08). | A03, A04, A05, A06, R01, R04, R08 | Pertahankan insiden P1 tetap terbuka beserta APP-01 dan APP-02. Eskalasi ke Lead Support dan on-call aplikasi (R03). Tutup hanya bila `GET /api/work-items` 200 konsisten dari kantor dan remote, pool tidak saturasi, `DB_POOL_ACQUIRE_TIMEOUT` tidak muncul lagi, dan PIC klien mengonfirmasi proses kerja berjalan. |
| **AI-2** | Tidak setuju | Ping ke gateway `10.20.0.1` hanya menguji respons ICMP, bukan DNS atau layanan lain (R08, N02). Bukti DNS justru bermasalah: DNS PC-A `10.20.0.99` bukan DNS resmi `10.20.0.53` (N01, R07), dan `nslookup` default ke `10.20.0.99` mengalami *DNS request timed out* (N03). Query terarah ke `10.20.0.53` berhasil mengarah ke `192.0.2.40` (N03), PC-B memakai `10.20.0.53` dan intranet terbuka (N04), serta browser PC-A menampilkan `ERR_NAME_NOT_RESOLVED` (N05). Klaim "pasti browser" tidak didukung: kegagalan resolusi nama terlihat juga di `nslookup`, di luar browser. Asal DNS `10.20.0.99` belum diketahui (R07, N01). | N01, N02, N03, N04, N05, R07, R08 | Minta pengguna menyimpan dokumen Word dahulu (R06, N05). Catat baseline `ipconfig /all` dan `nslookup`. Ulangi `nslookup` terarah (baca saja) dengan persetujuan Lead atau Tim IT Office/Network. Serahkan IT-01 (P2) ke Tim IT Office/Network untuk menelusuri asal DNS `10.20.0.99`. Penyebab tetap berstatus hipotesis. |
| **AI-3** | Tidak setuju | Mengganti DNS PC-A ke DNS publik tidak disetujui dan belum tentu menyelesaikan nama internal (R07). Perubahan DNS dan restart perangkat memerlukan persetujuan PIC dan otoritas IT, baseline, penjelasan dampak, dan rencana pemulihan (R05). Router bersama bukan kewenangan intern (R05), dan restart dapat memengaruhi PC-B dan pengguna lain di LAN (dampak berdasarkan sifat perangkat bersama, bukan data dari paket). Bukti tidak menunjuk router sebagai masalah: gateway merespons dan TCP 443 ke `192.0.2.40` berhasil saat tes (N02), PC-B normal (N04). Dokumen Word PC-A belum disimpan (N05, R06). | N01, N02, N03, N04, N05, R05, R06, R07 | Jangan ubah DNS dan jangan restart router. Minta pengguna menyimpan Word. Dokumentasikan baseline (N01, N03). Serahkan ke Tim IT Office/Network, dan minta izin PIC. Opsi pemulihan bersyarat: kembalikan DNS PC-A ke `10.20.0.53` atau konfigurasi DHCP/managed yang disetujui, dilakukan oleh pihak berwenang dengan rencana pengembalian baseline dan validasi bersama pengguna. |
| **AI-4** | Belum cukup bukti | Rilis v2.4 selesai 08:58 (A01), diikuti 200 pada 08:59:12 (A02) dan kegagalan mulai 09:01:08 (A03). Urutan waktu ini hanya korelasi, dan A01 sendiri menyatakan bukan pernyataan sebab. Detail perubahan, hasil regresi, rencana rollback, konfigurasi sebelum-ses
