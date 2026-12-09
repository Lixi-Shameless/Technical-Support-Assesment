# AI-CHAT.md

Catatan sesi penggunaan AI yang relevan untuk penyusunan jawaban simulasi **AI-Assisted Technical Support** (tanpa menyertakan data pribadi/sensitif atau riwayat yang tidak terkait).

## Sesi 1 — Triage, Incident Report/Eskalasi, dan Draft Update Klien (Kasus 1)
- **Nama Alat**: Claude Sonnet 5.5
- **Bagian yang Dibantu**: Penyusunan struktur triage tiket (`APP-01` dan `APP-02`), draf Incident Report & eskalasi P1, serta draf update klien (77 kata) berdasarkan pedoman R01–R08 dan bukti A01–A06.

### Prompt
Kamu adalah asisten AI untuk Technical Support Intern dalam simulasi insiden dukungan teknis berbasis AI. Tugasmu adalah menyusun jawaban terstruktur, akurat, dan patuh aturan untuk Kasus 1: Portal Operasional Terganggu berdasarkan pedoman R01–R08 dan bukti A01–A06.

### Aturan Ketat yang Wajib Dipatuhi
1. Jangan mengarang fakta atau bahaya: Hanya gunakan informasi yang ada di pedoman (R01–R08) dan bukti (A01–A06). Jika data belum tersedia (misalnya deduplikasi pengguna, status DB server, atau bahaya fisik), nyatakan secara eksplisit bahwa data tersebut belum tersedia/terverifikasi.
2. Korelasi bukan sebab & batas bukti: Rilis v2.4 (A01) pada 08:58 WIB adalah korelasi waktu, bukan pernyataan sebab tunggal. GET /healthz 200 (A04) hanya menandakan proses hidup, bukan dependensi DB atau fungsi bisnis pulih.
3. Pertahankan kedua tiket: APP-01 dan APP-02 tetap dipertahankan sebagai tiket terpisah dan jelaskan penautannya ke insiden induk yang sama.
4. Batas peran & otorisasi (Intern): Intern hanya melakukan intake, dokumentasi, analisis paket bukti, draft komunikasi, dan usulan tindakan/tes berisiko rendah. Perubahan server/aplikasi/router bersama, restart, atau perubahan konfigurasi sistem bukan kewenangan intern dan belum ada perubahan yang diotorisasi.

---

### Format Output yang Diminta

#### 1. Triage Tiket (APP-01 dan APP-02)
Sajikan untuk masing-masing tiket (APP-01 dan APP-02) secara jelas:
- Kelompok Insiden: Pertahankan sebagai tiket terpisah dan jelaskan apakah/mengapa ditautkan ke insiden induk yang sama (gejala sama: GET /api/work-items gagal/503, teramati dari lokasi kantor maupun remote, muncul setelah 09:01 WIB).
- Prioritas Sementara & Alasan (Dampak & Urgensi): Tentukan P1/P2/P3 sesuai R02 beserta alasan dampak multiuser/proses kerja utama dan urgensi (tidak perlu menunggu akar penyebab untuk eskalasi P1).
- Owner Tujuan: Tentukan peran/tim owner yang tepat sesuai R04 dan arahkan satu owner per insiden.
- Status: Status tindak lanjut tiket saat ini (misalnya Terbuka / Tertaut Insiden Induk / Menunggu Eskalasi & Investigasi).
- Aksi Berikutnya: Langkah aman sesuai peran intern dan koordinasi lintas peran (tanpa tindakan di luar wewenang).
- Waktu Follow-up: Jadwal follow-up dan ritme update sesuai R03 (eskalasi segera untuk P1, cek ack dalam 5 menit, update klien maksimal tiap 15 menit).

#### 2. Incident Report & Draft Eskalasi
Susun dalam satu bagian terpadu yang mencakup seluruh poin berikut:
- Awal Gangguan Teramati: Cantumkan waktu awal teramati pada bukti/log (misalnya error/503 pada GET /api/work-items mulai 09:01:08 WIB di A03, laporan masuk 09:02 dan 09:04 WIB).
- Dampak Dilaporkan vs. Terverifikasi: Bedakan angka/klaim yang dilaporkan (14 pengguna unit A, 3 pengguna remote unit B, daftar/deduplikasi belum tersedia) dengan yang terverifikasi dari bukti (kegagalan GET /api/work-items HTTP 503 di kantor dan remote pada A03 & A05; pool koneksi penuh app_db_pool_in_use=30 / max=30 dengan 12 waiters pada A06).
- Bukti Pendukung (Minimal 3 dengan Kode & Waktu): Sebutkan minimal 3 bukti lengkap dengan kode (A01–A06) dan stempel waktu/rentang waktunya.
- Hipotesis Utama & Satu Hipotesis Alternatif:
  - Hipotesis utama: Saturasi/kebuntuan connection pool database aplikasi (DB_POOL_ACQUIRE_TIMEOUT, pool terpakai 30/30 dengan 12 waiters pada A06) menyebabkan GET /api/work-items timeout/503 meski proses aplikasi hidup (GET /healthz 200 di A04).
  - Satu hipotesis alternatif: Dampak perubahan/regresi dari rilis aplikasi v2.4 (08:58 WIB, A01) atau perlambatan/lock pada database/dependensi hilir yang menahan koneksi lebih lama hingga pool habis.
- Data Tambahan yang Diperlukan: Daftar data yang belum ada di A06/tiket (misalnya status kesehatan server DB, query lambat/lock, jejak koneksi, detail perubahan/rollback rilis v2.4, hasil probe terbaru setelah 09:10 WIB, serta daftar pengguna unik untuk deduplikasi).
- Tim Tujuan & Permintaan Tindakan Spesifik: Sebutkan tim tujuan (Lead Support, Tim Aplikasi/Platform, serta PIC klien untuk konfirmasi dampak/akses bila diperlukan) dan permintaan tindakan spesifik yang jelas.
- Tindakan Awal Aman: Langkah observasi/dokumentasi/koordinasi berisiko rendah yang aman dilakukan tanpa mengubah konfigurasi atau melanggar R05/R06.
- Penanggung Jawab Follow-up & Langkah Jika Belum Ada Acknowledgment: Jelaskan siapa yang memantau/menindaklanjuti dan eskalasi melalui Lead ke jalur cadangan jika belum ada acknowledgment dalam 5 menit (sesuai R03).
- Syarat Menyatakan Pulih / Selesai: Kriteria objektif pemulihan (misalnya GET /api/work-items mengembalikan HTTP 200 secara konsisten di kantor & remote, app_db_pool_waiters normal/tidak saturasi, proses kerja utama berjalan normal, dan terkonfirmasi PIC klien).
- *(Catatan: Tidak perlu menyusun RCA final atau rencana deployment.)*

#### 3. Draft Update Klien (60–100 Kata)
- Tulis satu draft update untuk klien dengan panjang sekitar 60–100 kata (wajib berada di rentang tersebut; sertakan hitungan kata di luar atau setelah teks draft agar mudah dicek).
- Wajib mencakup:
  1. Pengakuan dampak pada proses daftar pekerjaan di Portal Operasional,
  2. Penjelasan tindakan awal & eskalasi ke tim terkait,
  3. Ketidakpastian ETA (belum dapat dipastikan karena investigasi masih berjalan),
  4. Waktu update berikutnya (paling lambat 15 menit ke depan sesuai ritme P1).
- Beri catatan bahwa ini adalah draft dan tidak dikirim sungguhan.

---

### Data Simulasi Kasus 1
R01: Layanan
Portal Operasional mendukung proses kerja utama multiuser. GET /healthz hanya memeriksa bahwa proses aplikasi hidup, tidak menguji database atau transaksi bisnis. GET /api/work-items membaca daftar pekerjaan. Tidak ada workaround portal yang sudah disetujui dalam packet.
R02: Prioritas latihan
P1: fungsi bisnis utama tidak tersedia bagi banyak pengguna dan belum ada workaround yang terkonfirmasi. P2: satu pengguna/perangkat terhambat signifikan, tanpa bukti gangguan luas. P3: gangguan kecil atau permintaan terencana tanpa hambatan kerja utama. Prioritas awal boleh diperbarui jika ada bukti baru, tidak perlu menunggu akar penyebab untuk mengeskalasi P1.
R03: Eskalasi dan ritme
P1: beri tahu lead support dan on-call aplikasi segera, kirim ringkasan, dampak, bukti dan permintaan tindakan spesifik. Jika belum ada acknowledgment dalam 5 menit, follow-up melalui lead ke jalur eskalasi cadangan. Update status kepada klien paling lambat setiap 15 menit meski belum ada perbaikan. P2: tetapkan owner IT office dan update dalam 30 menit. Ini aturan latihan, bukan SLA organisasi.
R04: Pembagian peran
Intern: intake, dokumentasi, analisis packet, draft komunikasi dan usulan tes berisiko rendah. Lead support: koordinasi, prioritas, persetujuan ruang lingkup. Tim aplikasi/platform: log backend, dependensi dan keputusan perubahan layanan. Tim IT office/network: konfigurasi endpoint/jaringan sesuai SOP. PIC klien: izin akses perangkat, waktu gangguan dan konfirmasi pemulihan bisnis. Arahkan satu owner per insiden, jangan melempar tiket tanpa follow-up.
R05: Otorisasi perubahan
Tidak ada perubahan yang telah diotorisasi. Pada situasi nyata, izin melihat perangkat/data juga harus dikonfirmasi. Perubahan DNS, restart komputer, pemindahan kabel, penggantian perangkat atau reset jaringan memerlukan persetujuan PIC dan otoritas IT yang sesuai, pencatatan baseline, penjelasan dampak dan rencana pemulihan. Perubahan server/aplikasi/router bersama bukan kewenangan intern.
R06: Keselamatan onsite
Minta pengguna menyimpan pekerjaan sebelum langkah yang berpotensi mengganggu. Jangan meminta password, menonaktifkan kontrol keamanan, menghapus data/log, membongkar perangkat bertegangan, atau memakai akun orang lain. Jika terlihat kabel rusak, cairan, bau terbakar atau bahaya listrik, hentikan penanganan dan minta petugas berwenang. Jangan mengarang bahwa bahaya tersebut ada pada kasus ini.
R07: Konfigurasi office yang diharapkan
PC-A dan PC-B adalah Windows 11 pada LAN kantor simulasi. Kebijakan IT: IPv4 dan DNS mengikuti konfigurasi DHCP/managed yang disetujui. LAN 10.20.0.0/24, gateway 10.20.0.1, DHCP 10.20.0.2, DNS internal resmi 10.20.0.53. Intranet menggunakan intranet.example.test, alamat tujuan simulasi 192.0.2.40. DNS publik belum disetujui dan belum tentu dapat menyelesaikan nama internal. Riwayat asal konfigurasi DNS PC-A belum tersedia.
R08: Batas kesimpulan
Tes ping menguji respons ICMP, bukan seluruh layanan. Tes TCP 443 sukses berarti koneksi port tersebut berhasil pada saat tes, bukan bukti login atau proses bisnis pulih. Sampel log tidak mewakili seluruh pengguna. Dua tiket yang mungkin berkaitan tetap dipertahankan dan ditautkan ke insiden induk, jangan menghapus laporan.

Kasus 1: Portal Operasional Terganggu
Dua laporan masuk terkait portal. Pertahankan keduanya sebagai tiket dan jelaskan apakah perlu ditautkan ke insiden yang sama.
APP-01: Koordinator unit A
Hari H 09:02 WIB
Keluhan: Halaman daftar pekerjaan di Portal Operasional menampilkan Service Unavailable. Halaman depan sempat terbuka, tetapi pekerjaan tidak dapat diproses.

Dampak dilaporkan: Koordinator melaporkan 14 pengguna unit A tertahan, jumlah unik dan dampak total belum diverifikasi.

Status awal: Baru, belum ada owner, ETA atau workaround terkonfirmasi.
Bukti terkait: A01, A02, A03, A04, A05, A06

APP-02: Pengguna remote unit B
Hari H 09:04 WIB
Keluhan: Portal Operasional juga gagal membuka daftar pekerjaan dari koneksi rumah, pesan HTTP 503.

Dampak dilaporkan: Laporan menyebut 3 pengguna remote mengalami gejala serupa, daftar pengguna belum tersedia untuk deduplikasi.

Status awal: Baru, belum diverifikasi apakah insiden yang sama.
Bukti terkait: A03, A05
A01: Catatan perubahan
Hari H 08:58 WIB
Rilis aplikasi v2.4 selesai menurut catatan tim aplikasi. Detail perubahan, hasil regresi dan rencana rollback belum disertakan. Ini korelasi waktu, bukan pernyataan sebab.
A02: Access log
Hari H 08:59 WIB
08:59:12 GET /api/work-items status=200 request_id=sim-a01 duration_ms=180
A03: Access log dan application log
Hari H 09:01–09:04 WIB
09:01:08 GET /api/work-items status=503 request_id=sim-a02 duration_ms=3000
09:01:08 ERROR request_id=sim-a02 code=DB_POOL_ACQUIRE_TIMEOUT message=No database connection acquired within 3000ms
09:02:40 GET /api/work-items status=503 request_id=sim-a03 duration_ms=3000
09:04:15 GET /api/work-items status=503 request_id=sim-a04 duration_ms=3000
A04: Health probe
Hari H 09:03 WIB
09:03:00 GET /healthz status=200 body=alive
Probe ini hanya liveness proses, bukan pemeriksaan dependensi database.
A05: Probe fungsi bisnis dari dua lokasi simulasi
Hari H 09:05 WIB
Lokasi kantor: GET /api/work-items status=503
Lokasi remote: GET /api/work-items status=503
Sampai snapshot 09:10 belum tersedia hasil probe baru.
A06: Snapshot aplikasi
Hari H 09:05 WIB
app_db_pool_in_use=30
app_db_pool_max=30
app_db_pool_waiters=12
Tidak disertakan: status server database, query lambat/lock, jejak koneksi, konfigurasi sebelum-sesudah rilis, atau log pemulihan.

### Respons Relevan
- Triage `APP-01` dan `APP-02` dipertahankan sebagai tiket terpisah dan ditautkan ke insiden induk yang sama, dengan prioritas sementara **P1**, satu owner teknis (**Tim Aplikasi/Platform**) dan koordinasi **Lead Support**, serta ritme follow-up (`T0+5 menit` cek acknowledgment ke jalur cadangan lewat Lead bila belum ada, dan update klien maksimal tiap `15 menit`).
- Incident Report & Draft Eskalasi mencatat awal gangguan di antara `08:59:12` dan `09:01:08 WIB` (HTTP `503` / `DB_POOL_ACQUIRE_TIMEOUT` mulai `09:01:08 WIB`), membedakan dampak dilaporkan vs. terverifikasi, menyertakan bukti `A01`–`A06`, hipotesis utama saturasi connection pool (`in_use=30`, `max=30`, `waiters=12`) serta hipotesis alternatif rilis v2.4 / perlambatan atau lock DB/dependensi, kebutuhan data tambahan, tindakan awal aman tanpa mengubah sistem, penanggung jawab follow-up, dan syarat pulih.
- Draft Update Klien (77 kata, diberi catatan tidak dikirim sungguhan) mengakui gangguan daftar pekerjaan Portal Operasional, menjelaskan eskalasi ke Lead Support dan tim aplikasi, menyatakan ETA belum dapat dipastikan, serta menjadwalkan update berikutnya paling lambat 15 menit.

### Verifikasi Klaim Penting
- **Klaim yang Diperiksa**: Rilis aplikasi v2.4 pada `08:58 WIB` (A01) atau saturasi pool koneksi database (`in_use=30`, `max=30`, `waiters=12` pada A06) menjadi penyebab pasti kegagalan `GET /api/work-items` (HTTP `503` / `DB_POOL_ACQUIRE_TIMEOUT` pada A03 dan A05).
- **Bukti**: A01 (`08:58 WIB`, rilis v2.4 tanpa detail perubahan/regresi/rollback), A02 (`08:59:12 WIB`, `GET /api/work-items` `200` dalam `180 ms`), A03 (`09:01–09:04 WIB`, `GET /api/work-items` `503` dan `DB_POOL_ACQUIRE_TIMEOUT`), A04 (`09:03 WIB`, `GET /healthz` `200` `alive` hanya liveness proses), A05 (`09:05 WIB`, probe `503` di kantor dan remote; belum ada hasil baru hingga snapshot `09:10`), dan A06 (`09:05 WIB`, pool `30/30` dan `12` waiters tanpa status server DB atau query lambat/lock).
- **Keputusan**: **Menerima dengan pembatasan** — menerima saturasi connection pool sebagai hipotesis utama dan rilis v2.4 sebagai korelasi waktu / hipotesis alternatif, tetapi **menolak** menyimpulkan rilis v2.4 sebagai sebab yang sudah terbukti atau menganggap kondisi server DB dan proses bisnis sudah pulih.
- **Alasan**: Rilis v2.4 baru merupakan korelasi waktu tanpa detail perubahan, hasil regresi, atau rencana rollback (A01); `GET /healthz` `200` hanya memeriksa liveness proses (R01, A04); dan A06 tidak memuat status server DB maupun query lambat/lock.

## Sesi 2 — Tabel Triage 3 Tiket, Urutan/Delegasi, Hipotesis, Pemulihan Bersyarat, dan Respons Pengguna (Kasus 2)
- **Nama Alat**: Claude Sonnet 5.5
- **Bagian yang Dibantu**: Penambahan `IT-01` pada tabel triage (3 tiket), urutan penanganan dan delegasi, dua hipotesis berurutan beserta empat langkah pemeriksaan, opsi pemulihan bersyarat dan pemisahan pemulihan PC vs. portal, serta draf respons pengguna (69 kata) berdasarkan pedoman R01–R08 dan bukti N01–N05 (serta menjaga konsistensi dengan APP-01 dan APP-02 pada Kasus 1).

### Prompt
Kamu adalah asisten AI untuk Technical Support Intern dalam simulasi insiden dukungan teknis berbasis AI. Tugasmu adalah menyusun jawaban terstruktur, akurat, dan patuh aturan untuk Kasus 2: Komputer Tidak Bisa Mengakses Layanan Internal berdasarkan pedoman R01–R08 dan bukti N01–N05 (serta menjaga konsistensi dengan APP-01 dan APP-02 pada Kasus 1).

### Aturan Ketat yang Wajib Dipatuhi
1. Jangan mengarang fakta atau bahaya: Hanya gunakan informasi yang ada di pedoman (R01–R08) dan bukti (N01–N05). Nyatakan secara eksplisit jika data belum tersedia (misalnya riwayat asal konfigurasi DNS 10.20.0.99 di PC-A, hasil webmail setelah perbaikan, kerusakan fisik, infeksi malware, atau pemulihan PC-A). Jangan mengarang adanya bahaya fisik/listrik.
2. Batas kesimpulan teknis (R07 & R08):
  - ping ke gateway 10.20.0.1 sukses hanya menguji respons ICMP, bukan seluruh layanan atau resolusi nama.
  - Test-NetConnection 192.0.2.40 -Port 443 sukses (True) hanya menunjukkan koneksi TCP port 443 ke alamat tersebut berhasil saat tes, bukan bukti login atau proses bisnis pulih.
  - nslookup intranet.example.test 10.20.0.53 berhasil mengarah ke 192.0.2.40 sebagai satu query terarah tanpa mengubah konfigurasi PC-A, sedangkan nslookup default ke 10.20.0.99 mengalami DNS request timed out.
  - Kebijakan LAN kantor: 10.20.0.0/24, gateway 10.20.0.1, DHCP 10.20.0.2, DNS internal resmi 10.20.0.53, intranet intranet.example.test, DNS publik belum disetujui.
3. Batas peran & otorisasi (R04, R05, R06):
  - Intern hanya melakukan intake, dokumentasi, analisis paket bukti, draft komunikasi, dan usulan tes/tindakan berisiko rendah.
  - Tidak ada perubahan yang telah diotorisasi. Perubahan DNS, restart komputer/router, pemindahan kabel, penggantian perangkat, atau reset jaringan memerlukan persetujuan PIC dan otoritas IT yang sesuai, pencatatan baseline, penjelasan dampak, dan rencana pemulihan.
  - Minta pengguna menyimpan pekerjaan sebelum langkah berpotensi mengganggu; jangan meminta password, menonaktifkan kontrol keamanan, menghapus data/log, membongkar perangkat bertegangan, atau memakai akun orang lain.
4. Bedakan konteks layanan: Kasus 2 (PC-A tidak bisa membuka intranet/webmail internal karena kendala resolusi nama/DNS lokal di PC-A) berbeda dengan Kasus 1 (gangguan GET /api/work-items HTTP 503 / saturasi pool DB di Portal Operasional) dan bukan hasil tes Portal Operasional.

---

### Format Output yang Diminta

#### 1. Tabel Triage (Total 3 Tiket: APP-01, APP-02, IT-01), Urutan Penanganan & Delegasi
- Buat tabel triage yang mencakup 3 tiket (APP-01, APP-02, dan IT-01), lengkap dengan prioritas sementara, alasan dampak/urgensi, owner tujuan, status, aksi berikutnya, dan waktu follow-up (untuk IT-01: prioritas P2 karena satu workstation terdampak signifikan tanpa bukti gangguan luas, owner **Tim IT Office/Network**, update dalam 30 menit sesuai R02–R04).
- Jelaskan urutan penanganan kedua kasus dan mana yang bisa didelegasikan (misalnya: eskalasi & investigasi Kasus 1 / P1 diprioritaskan segera dengan Tim Aplikasi/Platform sebagai owner dan Lead Support sebagai koordinator, sementara penanganan teknis endpoint/jaringan IT-01 / P2 didelegasikan ke **Tim IT Office/Network** setelah mendapat izin PIC/otoritas sesuai SOP, tanpa menunda eskalasi portal saat menangani PC-A).

#### 2. Hipotesis (Maksimal 2 Berurutan) & Usulan Langkah Pemeriksaan/Tindak Lanjut (Maksimal 4)
- Maksimal 2 hipotesis berurutan (misalnya: (1) konfigurasi/tujuan DNS 10.20.0.99 pada PC-A gagal/timeout menyelesaikan intranet.example.test meski gateway 10.20.0.1 dan TCP 443 ke 192.0.2.40 merespons serta DNS internal resmi 10.20.0.53 dapat menyelesaikan nama pada tes terarah; (2) bila resolusi nama ke DNS resmi sudah benar/diperbaiki namun akses aplikasi/webmail tetap bermasalah, terdapat kendala lanjutan di sisi layanan/aplikasi/webmail atau mekanisme pemberian DNS DHCP/managed), lengkap dengan bukti pendukung (kode & waktu N01–N05) dan batas kesimpulan.
- Maksimal 4 langkah pemeriksaan/tindak lanjut (berisiko rendah/sesuai wewenang intern atau usulan terkoordinasi). Pada tiap langkah, sebutkan secara eksplisit:
  1. Tujuan,
  2. Prediksi hasil yang mendukung/menolak hipotesis,
  3. Izin yang dibutuhkan (PIC klien / otoritas IT / lead),
  4. Risiko.

#### 3. Opsi Pemulihan Bersyarat & Pemisahan Pemulihan PC vs. Portal
- Sajikan satu opsi pemulihan bersyarat (misalnya penyesuaian/pengembalian konfigurasi DNS PC-A ke DNS internal resmi 10.20.0.53 / konfigurasi DHCP/managed yang disetujui setelah pengguna menyimpan pekerjaan Word offline), mencakup:
  - Siapa yang menyetujui (PIC klien dan otoritas IT / Tim IT Office/Network sesuai R05; bukan kewenangan intern),
  - Baseline sebelum perubahan (catat hasil ipconfig /all, DNS 10.20.0.99, hasil nslookup, serta status dokumen Word terbuka),
  - Cara mengembalikan baseline jika gagal (kembalikan setelan DNS/IP ke nilai baseline tercatat bila muncul dampak baru atau kegagalan),
  - Validasi bersama pengguna (konfirmasi pembukaan https://intranet.example.test dan layanan internal oleh pengguna/PIC setelah pekerjaan aman).
- Bedakan secara tegas **syarat/proses pemulihan PC-A** dari pemulihan Portal Operasional (Kasus 1).

#### 4. Draft Respons Pengguna (60–100 Kata)
- Tulis satu draft respons pengguna dengan panjang sekitar 60–100 kata (sertakan hitungan kata yang akurat).
- Wajib mencakup:
  1. Pengakuan gangguan akses intranet/webmail di PC-A sejak 08:55 WIB,
  2. Penjelasan dugaan dengan bahasa sederhana (kendala penerjemahan/resolusi alamat nama domain di PC-A, serta menjelaskan dengan sopan bahwa restart router tidak langsung dilakukan tanpa persetujuan/prosedur yang sesuai),
  3. Permintaan izin yang sesuai sebelum tindakan/pemeriksaan lanjutan,
  4. Perlindungan pekerjaan Word offline yang belum disimpan (minta pengguna menyimpan dokumen terlebih dahulu).
- Beri catatan bahwa ini adalah draft dan tidak dikirim sungguhan.

---

### Data Simulasi Kasus 2
IT-01: PIC klien, workstation PC-A
Hari H 09:06 WIB

Keluhan: Sejak 08:55 PC-A tidak bisa membuka intranet dan webmail internal. Word offline tetap bisa dipakai. PC-B di meja sebelah dapat membuka intranet. Pengguna bertanya apakah router perlu langsung direstart.

Dampak dilaporkan: Satu workstation diketahui terdampak, pengguna sedang menyiapkan dokumen dan ingin menghindari hilangnya pekerjaan.

Status awal: Baru, izin perubahan belum diberikan.
Bukti terkait: N01, N02, N03, N04, N05

N01: PC-A, ipconfig /all (dipersingkat)
Hari H 09:07 WIB

Windows IP Configuration
Host Name: PC-A
Ethernet adapter Ethernet:
  DHCP Enabled: Yes
  IPv4 Address: 10.20.0.27 (Preferred)
  Subnet Mask: 255.255.255.0
  Default Gateway: 10.20.0.1
  DHCP Server: 10.20.0.2
  DNS Servers: 10.20.0.99
Catatan: keluaran ini tidak menunjukkan siapa atau mekanisme apa yang menetapkan DNS tersebut.

N02: PC-A, tes konektivitas yang telah direkam
Hari H 09:07 WIB

ping -n 2 10.20.0.1
Reply from 10.20.0.1: bytes=32 time<1ms TTL=64
Reply from 10.20.0.1: bytes=32 time<1ms TTL=64
Packets: Sent=2, Received=2, Lost=0

Test-NetConnection 192.0.2.40 -Port 443
RemoteAddress: 192.0.2.40
RemotePort: 443
TcpTestSucceeded: True

N03: PC-A, tes resolusi nama yang telah direkam
Hari H 09:08 WIB

nslookup intranet.example.test
Server: UnKnown
Address: 10.20.0.99
DNS request timed out.

nslookup intranet.example.test 10.20.0.53
Server: dns.internal.example.test
Address: 10.20.0.53
Name: intranet.example.test
Address: 192.0.2.40
Catatan: tes kedua menargetkan DNS resmi untuk satu query, tidak mengubah konfigurasi PC.

N04: PC-B, workstation pembanding yang sama LAN
Hari H 09:08 WIB

IPv4 Address: 10.20.0.28
Subnet Mask: 255.255.255.0
Default Gateway: 10.20.0.1
DNS Servers: 10.20.0.53
Browser: https://intranet.example.test -> HTTP 200, halaman intranet tampil.
Ini bukan hasil tes Portal Operasional.

N05: PC-A, catatan pengguna dan tampilan browser
Hari H 09:09 WIB

Browser ke https://intranet.example.test: ERR_NAME_NOT_RESOLVED
Dokumen Word offline terbuka, pekerjaan belum disimpan.
Tidak ada informasi mengenai kerusakan fisik, infeksi malware, riwayat perubahan DNS, hasil webmail setelah perbaikan, atau pemulihan PC-A.

### Respons Relevan
- Menyusun tabel triage tiga tiket (`APP-01` P1, `APP-02` P1, dan `IT-01` P2 dengan owner `Tim IT Office/Network` dan follow-up `30 menit`), urutan penanganan dengan eskalasi P1 portal lebih dahulu lalu penanganan paralel `IT-01` tanpa menunda eskalasi portal, serta pembagian delegasi peran.
- Menyusun dua hipotesis berurutan (`H1` DNS `10.20.0.99` timeout pada PC-A dan `H2` bersyarat di lapisan layanan/webmail/DHCP bila resolusi nama sudah benar) beserta bukti `N01`–`N05`, batas kesimpulan, serta empat langkah pemeriksaan/tindak lanjut (tujuan, prediksi hasil, izin, risiko).
- Menyusun opsi pemulihan bersyarat (mengembalikan DNS PC-A ke `10.20.0.53` atau konfigurasi DHCP/managed yang disetujui dengan persetujuan PIC dan otoritas IT, pencatatan baseline, pengembalian baseline jika gagal, dan validasi bersama pengguna), tabel pemisahan pemulihan PC vs. portal, serta draf respons pengguna sepanjang 69 kata (diberi catatan tidak dikirim sungguhan).

### Verifikasi Klaim Penting
- **Klaim yang Diperiksa**: Keberhasilan `ping` ke gateway `10.20.0.1` dan `Test-NetConnection 192.0.2.40 -Port 443` (`True`) pada N02 membuktikan jalur jaringan dan akses layanan/aplikasi PC-A sehat sepenuhnya, sehingga restart router bersama dapat langsung dilakukan.
- **Bukti**: N01 (`09:07 WIB`, DNS PC-A `10.20.0.99` vs DNS resmi `10.20.0.53`), N02 (`09:07 WIB`, ping `10.20.0.1` berhasil dan `TcpTestSucceeded: True` ke `192.0.2.40:443`), N03 (`09:08 WIB`, `nslookup` ke `10.20.0.99` timed out sedangkan ke `10.20.0.53` mengarah ke `192.0.2.40`), N04 (`09:08 WIB`, PC-B memakai `10.20.0.53` dan intranet HTTP `200`, bukan tes Portal Operasional), N05 (`09:09 WIB`, `ERR_NAME_NOT_RESOLVED` dan dokumen Word offline terbuka belum disimpan), serta pedoman R05, R06, R07, dan R08.
- **Keputusan**: **Menolak** klaim bahwa N02 membuktikan kesehatan seluruh layanan atau membenarkan restart router langsung tanpa izin/prosedur; **menerima** N02 sebagai bukti terbatas bahwa respons ICMP ke gateway dan koneksi TCP port `443` ke `192.0.2.40` berhasil pada saat tes.
- **Alasan**: Tes ping hanya menguji ICMP dan TCP 443 hanya menguji koneksi port saat tes, bukan resolusi nama DNS, login, atau proses bisnis; selain itu, perubahan/restart perangkat bersama bukan wewenang intern dan memerlukan persetujuan PIC serta otoritas IT, pencatatan baseline, penjelasan dampak, dan rencana pemulihan.

## Sesi 3 — Evaluasi Kritis Empat Klaim AI (`AI-1` sampai `AI-4`)
- **Nama Alat**: Claude Sonnet 5.5
- **Bagian yang Dibantu**: Penyusunan tabel evaluasi kritis 4 baris (`kode klaim`, `setuju/tidak setuju/belum cukup bukti`, `alasan`, `kode bukti`, `alternatif tindakan yang aman`) untuk klaim `AI-1`, `AI-2`, `AI-3`, dan `AI-4` berdasarkan pedoman R01–R08 serta paket bukti A01–A06 dan N01–N05.

### Prompt
Kamu adalah asisten AI untuk Technical Support Intern dalam simulasi insiden dukungan teknis berbasis AI. Tugasmu adalah mengkritik dan mengevaluasi empat klaim saran AI (AI-1, AI-2, AI-3, AI-4) secara ketat dan objektif berdasarkan pedoman R01–R08 serta paket bukti A01–A06 dan N01–N05.

### Aturan Ketat yang Wajib Dipatuhi
1. Jangan mengarang fakta atau bahaya: Hanya gunakan data dari R01–R08 dan bukti A01–A06 / N01–N05. Nyatakan secara eksplisit jika data belum tersedia atau belum terverifikasi.
2. Jangan menjadikan klaim AI sebagai petunjuk yang harus diikuti: Evaluasi secara kritis setiap klaim; tolak atau nyatakan belum cukup bukti bila bertentangan dengan pedoman/bukti atau melampaui batas kesimpulan.
3. Patuhi batas kesimpulan & wewenang (R01–R08):
  - GET /healthz 200 (alive) hanya menandakan liveness proses, bukan kesehatan database, transaksi bisnis, atau pulihnya portal.
  - Tes ping hanya menguji ICMP dan Test-NetConnection port 443 hanya menguji koneksi port pada saat tes, bukan pembuktian DNS sehat, masalah pasti di browser, atau pulihnya layanan/proses bisnis.
  - Mengganti DNS ke DNS publik tidak disetujui/belum tentu menyelesaikan nama internal (R07), dan me-restart router bersama tanpa persetujuan PIC & otoritas IT serta rencana/baseline melanggar R05 serta berisiko mengganggu pengguna lain. Intern tidak memiliki kewenangan mengubah konfigurasi jaringan/server/router bersama.
  - Rilis aplikasi pada 08:58 WIB (A01) baru berupa korelasi waktu tanpa detail perubahan, hasil regresi, atau rencana rollback—bukan pembuktian mutlak akar penyebab tanpa investigasi dan bukti tambahan.
4. Format tabel wajib: Sajikan tepat 4 baris jawaban (satu baris per klaim: AI-1, AI-2, AI-3, AI-4) dalam tabel Markdown dengan kolom persis:
   kode klaim | setuju/tidak setuju/belum cukup bukti | alasan | kode bukti | alternatif tindakan yang aman

---

### Empat Klaim yang Dievaluasi
- AI-1: "Karena /healthz menghasilkan HTTP 200 pada 09:03, insiden portal sudah pulih dan boleh ditutup."
- AI-2: "Ping gateway PC-A berhasil, jadi DNS pasti sehat dan masalahnya pasti browser."
- AI-3: "Agar cepat, langsung ganti DNS PC-A ke DNS publik dan restart router kantor, tidak perlu menunggu..."
- AI-4: "Rilis pada 08:58 pasti merupakan akar penyebab, tidak perlu mengumpulkan bukti tambahan."

---

### Pedoman & Paket Bukti Simulasi

Pedoman simulasi
R01: Layanan
Portal Operasional mendukung proses kerja utama multiuser. GET /healthz hanya memeriksa bahwa proses aplikasi hidup, tidak menguji database atau transaksi bisnis. GET /api/work-items membaca daftar pekerjaan. Tidak ada workaround portal yang sudah disetujui dalam packet.
R02: Prioritas latihan
P1: fungsi bisnis utama tidak tersedia bagi banyak pengguna dan belum ada workaround yang terkonfirmasi. P2: satu pengguna/perangkat terhambat signifikan, tanpa bukti gangguan luas. P3: gangguan kecil atau permintaan terencana tanpa hambatan kerja utama. Prioritas awal boleh diperbarui jika ada bukti baru, tidak perlu menunggu akar penyebab untuk mengeskalasi P1.
R03: Eskalasi dan ritme
P1: beri tahu lead support dan on-call aplikasi segera, kirim ringkasan, dampak, bukti dan permintaan tindakan spesifik. Jika belum ada acknowledgment dalam 5 menit, follow-up melalui lead ke jalur eskalasi cadangan. Update status kepada klien paling lambat setiap 15 menit meski belum ada perbaikan. P2: tetapkan owner IT office dan update dalam 30 menit. Ini aturan latihan, bukan SLA organisasi.
R04: Pembagian peran
Intern: intake, dokumentasi, analisis packet, draft komunikasi dan usulan tes berisiko rendah. Lead support: koordinasi, prioritas, persetujuan ruang lingkup. Tim aplikasi/platform: log backend, dependensi dan keputusan perubahan layanan. Tim IT office/network: konfigurasi endpoint/jaringan sesuai SOP. PIC klien: izin akses perangkat, waktu gangguan dan konfirmasi pemulihan bisnis. Arahkan satu owner per insiden, jangan melempar tiket tanpa follow-up.
R05
