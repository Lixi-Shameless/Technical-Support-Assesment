# Simulasi AI-Assisted Technical Support

Repositori ini berisi hasil dokumentasi simulasi dukungan teknis berbantuan AI untuk **Kasus 1** dan **Kasus 2** berdasarkan pedoman **R01–R08**, bukti **A01–A06**, serta bukti **N01–N05**[cite: 2, 7, 8]. Catatan: draf pesan klien/pengguna bersifat simulasi dan tidak dikirim sungguhan[cite: 6, 13].

## Ringkasan Penggunaan AI & Integritas
- **Penggunaan AI**: AI digunakan sebagai asisten dokumentasi, penyusunan struktur triage, draf laporan/eskalasi, usulan pemeriksaan, dan draf komunikasi berdasarkan data simulasi yang tersedia[cite: 6, 7, 13]. Catatan percakapan yang relevan tersedia pada [`AI-CHAT.md`](./AI-CHAT.md)[cite: 7].
- **Batasan & Integritas**: Tidak ada perubahan sistem/konfigurasi yang diotorisasi, tidak ada klaim pengujian nyata di luar bukti yang tersedia, dan seluruh isi disusun menggunakan bahan simulasi tanpa menyertakan data pribadi/sensitif[cite: 6, 7, 8, 13].

---

## Kasus 1: Portal Operasional Terganggu

*(T0 = saat eskalasi P1 benar-benar dikirim; data terbaru dalam paket bukti hingga snapshot 09:10 WIB.)*[cite: 2]

### 1. Triage Tiket

- **APP-01 (Koordinator Unit A, 09:02 WIB)**
  - **Kelompok insiden**: Dipertahankan sebagai tiket terpisah dan ditautkan ke insiden induk bersama APP-02 karena gejala sama (`GET /api/work-items` gagal HTTP 503 pada A03 dan A05)[cite: 2, 8].
  - **Prioritas sementara**: **P1** — fungsi daftar pekerjaan sebagai bagian proses kerja utama multiuser tidak tersedia (14 pengguna unit A dilaporkan tertahan; jumlah unik belum terverifikasi) dan belum ada workaround terkonfirmasi (R01, R02)[cite: 2, 8].
  - **Owner tujuan**: **Tim Aplikasi/Platform** (satu owner untuk insiden induk; Lead Support berperan sebagai koordinator dan penentu prioritas, R04)[cite: 2, 8].
  - **Status**: Terbuka, tertaut insiden induk, menunggu eskalasi dan investigasi; belum ada ETA dan belum ada perubahan yang diotorisasi (R05)[cite: 2].
  - **Aksi berikutnya (intern)**: Dokumentasikan laporan dan bukti, kirim eskalasi P1, minta daftar pengguna terdampak serta waktu mulai yang dirasakan kepada PIC klien, dan siapkan draf update klien[cite: 2].
  - **Waktu follow-up (R03)**: Eskalasi segera ke Lead Support dan on-call aplikasi; cek acknowledgment pada `T0 + 5 menit`; update klien paling lambat tiap `15 menit`[cite: 2].

- **APP-02 (Pengguna Remote Unit B, 09:04 WIB)**
  - **Kelompok insiden**: Dipertahankan sebagai tiket terpisah dan ditautkan ke insiden induk yang sama (R08) karena gejala (`503` pada `GET /api/work-items`), waktu kemunculan (A03), serta hasil probe remote 09:05 WIB (A05) sama dan tidak terbatas pada jaringan kantor; kesamaan penyebab tetap berstatus dugaan sampai diverifikasi tim aplikasi[cite: 3].
  - **Prioritas sementara**: **P1** (mengikuti insiden induk karena gangguan layanan multiuser meski laporan individual hanya 3 pengguna remote; dapat diperbarui bila ada bukti baru, R02)[cite: 3].
  - **Owner tujuan**: Sama dengan APP-01 (**Tim Aplikasi/Platform**), tanpa owner kedua[cite: 3].
  - **Status**: Terbuka, tertaut insiden induk, menunggu eskalasi dan investigasi[cite: 3].
  - **Aksi berikutnya (intern)**: Minta daftar pengguna remote (untuk deduplikasi dengan APP-01) dan konfirmasi gejala dari PIC klien, lalu catat di tiket[cite: 3].
  - **Waktu follow-up (R03)**: Sama dengan APP-01 melalui satu jalur komunikasi insiden induk[cite: 3].

### 2. Incident Report & Draft Eskalasi

**Judul:** `[P1] Portal Operasional: GET /api/work-items 503 (APP-01, APP-02)`[cite: 3]

- **Awal gangguan teramati**: Respons sukses terakhir tercatat `08:59:12 WIB` (HTTP 200, 180 ms, A02); kegagalan pertama tercatat `09:01:08 WIB` (HTTP 503, 3000 ms, error `DB_POOL_ACQUIRE_TIMEOUT`, A03); laporan masuk `09:02 WIB` (APP-01) dan `09:04 WIB` (APP-02). Waktu mulai sebenarnya berada di antara `08:59:12` dan `09:01:08 WIB` dan belum dapat dipastikan dari sampel log[cite: 3].
- **Dampak dilaporkan vs. terverifikasi**:
  - **Pengguna**: Dilaporkan 14 pengguna unit A dan 3 pengguna remote unit B (jumlah unik belum diverifikasi, daftar deduplikasi belum tersedia). Terverifikasi: belum ada verifikasi jumlah pengguna; sampel log tidak mewakili seluruh pengguna (R08)[cite: 4].
  - **Fungsi**: Dilaporkan halaman daftar pekerjaan gagal (`Service Unavailable` / `503`). Terverifikasi: `GET /api/work-items` mengembalikan HTTP `503` dari lokasi kantor dan remote (A03, A05)[cite: 4].
  - **Aplikasi**: Dilaporkan tidak ada rincian tambahan. Terverifikasi: pool koneksi DB penuh (`app_db_pool_in_use=30`, `app_db_pool_max=30`, `app_db_pool_waiters=12`, A06)[cite: 4].
- **Bukti pendukung**:
  1. **A03 (09:01–09:04 WIB)**: Tiga kejadian HTTP `503` (`09:01:08`, `09:02:40`, `09:04:15`) dengan durasi `3000 ms`, diawali error `DB_POOL_ACQUIRE_TIMEOUT` pada `09:01:08`[cite: 4].
  2. **A06 (09:05 WIB)**: Pool koneksi penuh (`30/30` terpakai) dengan `12` waiters[cite: 4].
  3. **A05 (09:05 WIB)**: Probe fungsi bisnis (`GET /api/work-items`) gagal `503` di lokasi kantor dan remote; belum ada hasil probe baru hingga snapshot `09:10`[cite: 4].
  4. **A04 (09:03 WIB)**: `GET /healthz` mengembalikan `200` (`alive`), yang hanya menandakan liveness proses dan bukan pemeriksaan dependensi database atau fungsi bisnis (R01)[cite: 4].
  5. **A02 (08:59:12 WIB)**: Pembanding kondisi tercatat normal (`200` dalam `180 ms`)[cite: 4].
- **Hipotesis utama**: Saturasi pool koneksi database aplikasi (`30/30` terpakai, `12` waiters) membuat permintaan `GET /api/work-items` gagal memperoleh koneksi dalam `3000 ms` (`DB_POOL_ACQUIRE_TIMEOUT` / HTTP `503`) meski proses aplikasi tetap hidup (A03, A04, A06). Penyebab pool penuh belum diketahui[cite: 4].
- **Satu hipotesis alternatif**: Regresi atau perubahan dari rilis aplikasi v2.4 (`08:58 WIB`, A01) — yang saat ini baru merupakan korelasi waktu tanpa detail perubahan, hasil regresi, atau rencana rollback — atau perlambatan/lock pada database maupun dependensi hilir yang menahan koneksi lebih lama hingga pool habis[cite: 4].
- **Data tambahan yang diperlukan**:
  - Status kesehatan server database, query lambat, dan lock[cite: 5].
  - Jejak koneksi (pemegang 30 koneksi dan durasinya)[cite: 5].
  - Konfigurasi sebelum dan sesudah rilis, detail perubahan v2.4, hasil regresi, dan opsi rollback[cite: 5].
  - Hasil probe terbaru setelah `09:10 WIB` dan tren pemakaian pool[cite: 5].
  - Daftar pengguna unik dari kedua tiket dan waktu mulai yang dirasakan dari PIC klien[cite: 5].
  - Konfirmasi ada tidaknya workaround (saat ini belum ada yang disetujui, R01)[cite: 5].
- **Tim tujuan & permintaan tindakan spesifik**:
  - **Lead Support & on-call Tim Aplikasi/Platform (owner insiden)**: Beri acknowledgment dan tetapkan PIC investigasi; periksa log backend, pemakaian pool koneksi, serta kondisi database/dependensi; evaluasi kontribusi rilis v2.4 dan putuskan opsi mitigasi (termasuk rollback atau perubahan layanan, yang berada pada kewenangan tim aplikasi, R04–R05); konfirmasi hasil probe pasca-mitigasi[cite: 5].
  - **PIC klien**: Kirim daftar pengguna terdampak dan waktu mulai gangguan, serta konfirmasi pemulihan bisnis saat perbaikan selesai[cite: 5].
- **Tindakan awal aman (tanpa mengubah sistem)**: Dokumentasikan kedua tiket, tautkan ke insiden induk, salin bukti A01–A06, kirim eskalasi P1, minta data yang diperlukan ke PIC klien (tanpa meminta password atau memakai akun orang lain, R06), catat probe read-only jika diizinkan Lead, dan hindari restart, perubahan konfigurasi, atau perubahan server/aplikasi/router (R05). Tidak ada bahaya fisik yang dilaporkan sehingga R06 tidak dipicu[cite: 5].
- **Penanggung jawab follow-up & jika belum ada acknowledgment**: Intern memantau acknowledgment, mencatat waktu eskalasi, dan menyiapkan update; Lead Support mengoordinasikan; Tim Aplikasi/Platform menjadi owner investigasi. Jika belum ada acknowledgment dalam `5 menit` dari `T0`, intern meminta Lead Support melakukan follow-up ke jalur eskalasi cadangan (R03) tanpa mengeskalasi langsung di luar jalur. Update klien diberikan paling lambat tiap `15 menit` meski belum ada perbaikan[cite: 6].
- **Syarat menyatakan pulih / selesai**: `GET /api/work-items` mengembalikan HTTP `200` secara konsisten dari lokasi kantor dan remote; saturasi pool hilang (`app_db_pool_waiters` normal dan `in_use` tidak lagi menyentuh `max`); tidak ada lagi error `DB_POOL_ACQUIRE_TIMEOUT` selama periode pengamatan yang disepakati; PIC klien mengonfirmasi proses kerja utama berjalan pada pengguna APP-01 dan APP-02 (`/healthz` `200` saja atau satu probe sukses saja tidak cukup, R08)[cite: 6].

*(Catatan: RCA final dan rencana deployment tidak disertakan sesuai ketentuan tugas[cite: 6].)*

### 3. Draft Update Klien *(73 kata — Jangan Dikirim Sungguhan)*

> Yth. Bapak/Ibu, kami mengonfirmasi bahwa halaman daftar pekerjaan di Portal Operasional saat ini mengalami gangguan dan menampilkan pesan Service Unavailable, sehingga proses kerja pengguna terhambat. Kami telah mencatat laporan Anda, mengumpulkan bukti awal, dan mengeskalasikan insiden ini kepada Lead Support serta tim aplikasi untuk diinvestigasi. Perkiraan waktu pemulihan belum dapat kami pastikan karena investigasi masih berjalan. Kami akan menyampaikan pembaruan berikutnya paling lambat 15 menit dari pesan ini. Terima kasih atas kesabaran Anda[cite: 6].

---

## Kasus 2: Komputer Tidak Bisa Mengakses Layanan Internal (IT-01)

*(Data terbaru dalam paket bukti: N05, 09:09 WIB. Tidak ada perubahan yang telah diotorisasi, R05. Ini bukan hasil tes Portal Operasional, N04.)*[cite: 8]

### 1. Tabel Triage, Urutan Penanganan & Delegasi

| Aspek | APP-01 | APP-02 | IT-01 |
| :--- | :--- | :--- | :--- |
| **Insiden** | Insiden induk portal (tertaut APP-02)[cite: 8] | Insiden induk portal (tertaut APP-01)[cite: 8] | Insiden terpisah, **tidak ditautkan** ke insiden portal[cite: 8] |
| **Prioritas sementara** | **P1**[cite: 8] | **P1** (mengikuti insiden induk)[cite: 8] | **P2**[cite: 8] |
| **Alasan dampak/urgensi** | `GET /api/work-items` 503 (A03, A05), pool DB 30/30 dengan 12 waiters (A06). 14 pengguna dilaporkan, jumlah unik belum diverifikasi. Tidak ada workaround terkonfirmasi (R01, R02)[cite: 8]. | Gejala sama dari remote (A05). 3 pengguna dilaporkan, belum ada deduplikasi[cite: 8]. | Satu workstation terhambat signifikan (intranet dan webmail internal), PC-B sehat (N04), tanpa bukti gangguan luas (R02). Word offline masih bisa dipakai[cite: 8]. |
| **Owner tujuan** | Tim Aplikasi/Platform (Lead Support sebagai koordinator)[cite: 8] | Sama dengan APP-01[cite: 8] | **Tim IT Office/Network** (R04)[cite: 8] |
| **Status** | Terbuka, tertaut insiden induk, menunggu eskalasi dan investigasi[cite: 8] | Sama[cite: 8] | Terbuka, menunggu izin PIC/otoritas IT. Izin perubahan belum diberikan[cite: 8] |
| **Aksi berikutnya** | Kirim eskalasi P1, minta daftar pengguna ke PIC klien, siapkan update klien[cite: 8] | Minta daftar pengguna remote untuk deduplikasi[cite: 8] | Dokumentasikan baseline, minta pengguna menyimpan Word, serahkan ke Tim IT Office/Network, minta izin PIC[cite: 8] |
| **Follow-up (R03)** | Cek acknowledgment di `T0+5 menit`, update klien tiap `<=15 menit`[cite: 8] | Sama[cite: 8] | Tetapkan owner dan update dalam **30 menit**[cite: 8] |

- **Urutan penanganan**:
  1. **Eskalasi P1 portal (APP-01/APP-02) lebih dahulu** karena dampaknya multiuser dan fungsi utama tidak tersedia (R02), tanpa menunda eskalasi portal akibat penanganan IT-01[cite: 9].
  2. **IT-01 (P2) berjalan paralel** karena sifatnya endpoint dan didelegasikan[cite: 9].
- **Pembagian delegasi**:
  - **Lead Support**: Koordinasi dan prioritas kedua kasus[cite: 9].
  - **Tim Aplikasi/Platform**: Satu owner untuk insiden portal[cite: 9].
  - **Tim IT Office/Network**: Owner teknis IT-01 setelah ada izin PIC/otoritas IT (R05)[cite: 9].
  - **PIC klien**: Izin akses perangkat, daftar pengguna terdampak, dan konfirmasi pemulihan[cite: 9].
  - **Intern**: Intake, dokumentasi, draf komunikasi, dan usulan tes berisiko rendah; satu owner per insiden dan tiket tidak dilempar tanpa follow-up (R04)[cite: 9].

### 2. Hipotesis & Langkah Pemeriksaan

- **Hipotesis berurutan**:
  - **H1 (utama)**: PC-A memakai DNS `10.20.0.99` yang tidak merespons sehingga `intranet.example.test` tidak dapat di-resolve — didukung N01 (09:07, DNS PC-A `10.20.0.99` vs DNS resmi `10.20.0.53`, R07), N03 (09:08, `nslookup` default ke `10.20.0.99` timed out; query terarah ke `10.20.0.53` mengarah ke `192.0.2.40`), N05 (09:09, `ERR_NAME_NOT_RESOLVED`), N04 (09:08, PC-B memakai `10.20.0.53` dan intranet HTTP 200), dan N02 (09:07, ping gateway dan TCP 443 ke `192.0.2.40` berhasil). *Batas kesimpulan*: riwayat asal DNS `10.20.0.99` belum tersedia (manual vs DHCP/managed), ping hanya menguji ICMP dan TCP 443 hanya menguji port saat tes (R08), serta webmail belum diuji terpisah[cite: 9].
  - **H2 (lanjutan, bersyarat)**: Jika resolusi nama sudah benar tetapi intranet/webmail tetap bermasalah, kendala berada di lapisan lain (misalnya sisi layanan/aplikasi/webmail atau mekanisme pemberian DNS lewat DHCP/managed). *Bukti saat ini*: belum ada bukti langsung selain PC-B normal (N04); baru relevan jika H1 sudah diperbaiki dan gejala bertahan, sementara hasil webmail setelah perbaikan belum tersedia (N05)[cite: 10].
- **Empat langkah pemeriksaan/tindak lanjut**:
  1. **Amankan pekerjaan pengguna dan catat baseline**:
     - *Tujuan*: Melindungi dokumen Word offline yang belum disimpan (N05) dan mencatat kondisi awal sebelum tindakan apa pun (R05, R06)[cite: 10].
     - *Prediksi hasil*: Dokumen tersimpan; `ipconfig /all` dan `nslookup` tercatat sama seperti N01 dan N03 (bila berbeda, kondisi berubah dan H1 perlu dinilai ulang)[cite: 10].
     - *Izin*: Pengguna/PIC klien untuk melihat layar dan perangkat (tanpa izin perubahan karena hanya membaca)[cite: 10].
     - *Risiko*: Rendah; tidak meminta password dan tidak memakai akun orang lain (R06)[cite: 10].
  2. **Ulangi `nslookup` terarah dan uji nama internal lain**:
     - *Tujuan*: Memastikan masalah konsisten dan hanya pada DNS default, serta menguji query terarah ke `10.20.0.53` untuk nama host webmail internal (yang perlu diminta ke PIC karena belum ada di paket)[cite: 10].
     - *Prediksi hasil*: Mendukung H1 bila default tetap timeout dan query ke `10.20.0.53` berhasil; menolak H1 bila default tiba-tiba berhasil (masalah intermiten) atau query ke `10.20.0.53` gagal[cite: 10].
     - *Izin*: Persetujuan Lead Support atau Tim IT Office/Network (tes baca saja, tidak mengubah konfigurasi)[cite: 10].
     - *Risiko*: Sangat rendah; satu query tidak mengubah setelan PC-A[cite: 10].
  3. **Telusuri asal penetapan DNS `10.20.0.99`**:
     - *Tujuan*: Mengetahui apakah DNS ditetapkan manual di PC-A, oleh DHCP `10.20.0.2`, atau kebijakan managed (riwayat belum tersedia, R07)[cite: 11].
     - *Prediksi hasil*: Jika manual atau menyimpang dari kebijakan DHCP/managed, memperkuat H1 dan menjadi dasar pemulihan; jika berasal dari DHCP, masalah lebih luas dan mengarah ke H2 sehingga PC lain dengan DNS serupa perlu dicek[cite: 11].
     - *Izin*: Otoritas IT atau Tim IT Office/Network, serta izin PIC untuk melihat perangkat (R05)[cite: 11].
     - *Risiko*: Rendah bila hanya membaca; jangan mengubah setelan DHCP atau server (bukan kewenangan intern)[cite: 11].
  4. **Jawab pertanyaan restart router dan serahkan keputusan pemulihan ke owner**:
     - *Tujuan*: Mencegah restart router bersama yang tidak perlu dan meneruskan IT-01 ke Tim IT Office/Network dengan bukti N01–N05[cite: 11].
     - *Prediksi hasil*: Restart router tidak tampak relevan karena gateway merespons (N02), TCP 443 berhasil (N02), dan PC-B normal (N04), sehingga dugaan mengarah ke DNS PC-A bukan router (penilaian dari bukti, bukan jaminan)[cite: 11].
     - *Izin*: Persetujuan PIC dan otoritas IT diperlukan untuk restart router/perubahan perangkat bersama (bukan kewenangan intern, R05)[cite: 11].
     - *Risiko*: Restart router dapat mengganggu PC-B dan pengguna lain di LAN sehingga tidak disarankan sebelum bukti mendukung[cite: 11].

### 3. Opsi Pemulihan Bersyarat & Pemisahan Pemulihan PC vs. Portal

- **Opsi pemulihan bersyarat**: Mengembalikan DNS PC-A ke DNS internal resmi `10.20.0.53` (atau konfigurasi DHCP/managed yang disetujui), dilakukan setelah dokumen Word tersimpan, asal DNS `10.20.0.99` diketahui/cukup dipahami, dan persetujuan tersedia[cite: 12].
  - **Yang menyetujui**: PIC klien dan otoritas IT / Tim IT Office/Network (R05), bukan intern; dieksekusi oleh Tim IT Office/Network sesuai SOP[cite: 12].
  - **Baseline sebelum perubahan**: `ipconfig /all` lengkap (`10.20.0.27`, gateway `10.20.0.1`, DHCP `10.20.0.2`, DNS `10.20.0.99`, N01), hasil `nslookup` (N03) dan `ERR_NAME_NOT_RESOLVED` (N05), status dokumen Word (sudah disimpan, nama file, waktu), serta waktu dan nama pelaksana[cite: 12].
  - **Pengembalian jika gagal**: Kembalikan setelan DNS/IP PC-A ke nilai baseline tercatat bila muncul dampak baru atau hasil tidak membaik, lalu hentikan dan laporkan ke Lead Support[cite: 12].
  - **Validasi bersama pengguna**: `nslookup intranet.example.test` menjawab `192.0.2.40` tanpa menyebut target DNS manual; pengguna/PIC membuka `https://intranet.example.test` dan layanan internal (termasuk webmail internal yang belum pernah teruji, N05); pengguna mengonfirmasi pekerjaan dapat berlanjut (satu tes TCP 443 atau satu hasil `nslookup` saja tidak cukup, R08)[cite: 12].

| Aspek | PC-A (IT-01) | Portal Operasional (APP-01/APP-02) |
| :--- | :--- | :--- |
| **Gejala** | `ERR_NAME_NOT_RESOLVED` untuk intranet/webmail[cite: 13] | `GET /api/work-items` HTTP 503[cite: 13] |
| **Dugaan** | DNS `10.20.0.99` timeout (hipotesis)[cite: 13] | Saturasi pool DB, `DB_POOL_ACQUIRE_TIMEOUT` (hipotesis, A03, A06)[cite: 13] |
| **Owner** | Tim IT Office/Network[cite: 13] | Tim Aplikasi/Platform[cite: 13] |
| **Syarat pulih** | Nama internal ter-resolve, intranet dan layanan internal terbuka di PC-A, pengguna mengonfirmasi[cite: 13] | `GET /api/work-items` 200 konsisten dari kantor dan remote, pool tidak saturasi, PIC klien mengonfirmasi proses kerja[cite: 13] |
| **Tidak boleh dicampur** | Pulihnya PC-A **tidak** membuktikan portal pulih[cite: 13] | Pulihnya portal **tidak** membuktikan DNS PC-A benar; N04 bukan tes portal[cite: 13] |

Kedua kasus tidak ditautkan karena mekanisme gejalanya berbeda dan tidak ada bukti keterkaitan[cite: 13].

### 4. Draft Respons Pengguna *(69 kata — Jangan Dikirim Sungguhan)*

> Yth. Bapak/Ibu, kami mengonfirmasi bahwa PC-A tidak dapat membuka intranet dan webmail internal sejak 08:55 WIB. Dugaan awal kami, komputer ini mengalami kendala penerjemahan nama alamat situs, sehingga nama intranet tidak dikenali. Kami belum me-restart router karena itu memengaruhi pengguna lain dan memerlukan persetujuan serta prosedur yang sesuai. Mohon simpan dokumen Word Anda sekarang. Dengan izin Anda, tim IT akan memeriksa pengaturan komputer ini. Kami akan memberi kabar paling lambat 30 menit lagi[cite: 13].
