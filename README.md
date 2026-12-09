# Technical-Support-Assesment

### Respons Relevan
1. Triage Tiket
APP-01 (Koordinator Unit A — 09:02 WIB)

Kelompok Insiden: Dipertahankan sebagai tiket terpisah dan ditautkan ke insiden induk bersama APP-02 karena gejala identik (GET /api/work-items gagal HTTP 503 di A03 & A05).

Prioritas: P1 — fungsi kerja utama multiuser terhenti bagi banyak pengguna (14 user unit A dilaporkan, unik belum terverifikasi) dan belum ada workaround terkonfirmasi (R01, R02).

Owner & Status: Tim Aplikasi/Platform (satu owner teknis insiden induk; Lead Support sebagai koordinator). Status: Terbuka, tertaut insiden induk, menunggu investigasi (tanpa ETA/otorisasi perubahan).

Aksi & Follow-up: Dokumentasi bukti, eskalasi P1, minta daftar pengguna terdampak ke PIC klien. Eskalasi segera; cek acknowledgment di T0+5 menit; update klien maksimal tiap 15 menit (R03).

APP-02 (Pengguna Remote Unit B — 09:04 WIB)

Kelompok Insiden: Dipertahankan terpisah dan ditautkan ke insiden induk yang sama (R08) karena gejala (503), waktu kemunculan (A03), dan hasil probe remote 09:05 WIB (A05) identik.

Prioritas: P1 (mengikuti insiden induk karena gangguan layanan multiuser meski laporan individual hanya 3 user remote; dapat diperbarui bila ada bukti baru, R02).

Owner & Status: Tim Aplikasi/Platform (satu owner bersama APP-01). Status: Terbuka, tertaut insiden induk.

Aksi & Follow-up: Minta daftar user remote ke PIC klien untuk deduplikasi; ritme follow-up terpusat pada insiden induk (ack 5 menit, update klien 15 menit, R03).

2. Incident Report & Draft Eskalasi
Judul: [P1] Portal Operasional: GET /api/work-items 503 (APP-01, APP-02)

Awal Gangguan: Sukses terakhir 08:59:12 WIB (A02); kegagalan pertama tercatat 09:01:08 WIB (503, DB_POOL_ACQUIRE_TIMEOUT, A03); tiket masuk 09:02 dan 09:04 WIB.

Dampak Dilaporkan vs. Terverifikasi:

Dilaporkan: 14 user unit A + 3 user remote unit B (angka unik/deduplikasi belum tersedia).

Terverifikasi: Kegagalan GET /api/work-items (HTTP 503) di kantor & remote (A03, A05) dan saturasi pool DB aplikasi (in_use=30/30, waiters=12, A06).

Bukti Pendukung:

A02 (08:59:12 WIB): GET /api/work-items HTTP 200 dalam 180 ms (baseline normal).

A03 (09:01–09:04 WIB): Tiga kejadian HTTP 503 (3000 ms) disertai DB_POOL_ACQUIRE_TIMEOUT.

A04 (09:03 WIB): GET /healthz 200 (alive — hanya liveness proses, bukan kesehatan DB/bisnis, R01).

A05 (09:05 WIB): Probe fungsi bisnis gagal 503 dari kantor maupun remote.

A06 (09:05 WIB): Pool koneksi penuh (30/30), 12 waiters.

Hipotesis:

Utama: Saturasi connection pool DB aplikasi (30/30, 12 waiters) membuat permintaan GET /api/work-items timeout (3000 ms) meski proses aplikasi hidup.

Alternatif: Regresi rilis v2.4 (08:58 WIB, A01 — baru korelasi waktu) atau lock/perlambatan pada server DB/dependensi hilir yang menahan koneksi.

Data Tambahan Dibutuhkan: Status server DB (slow query/lock), jejak pemegang 30 koneksi, detail perubahan/opsi rollback v2.4, probe terbaru pasca-09:10 WIB, daftar user unik dari PIC klien, dan konfirmasi workaround.

Tim Tujuan & Permintaan Spesifik:

Lead Support & On-Call Tim Aplikasi/Platform: Beri acknowledgment, cek log backend/pool/DB, evaluasi dampak rilis v2.4 & putuskan mitigasi/rollback (kewenangan tim aplikasi, R04–R05), lalu verifikasi probe pasca-mitigasi.

PIC Klien: Kirim daftar user terdampak untuk deduplikasi dan konfirmasi pemulihan bisnis.

Tindakan Aman & Ritme Follow-up: Intern mendokumentasikan tiket/bukti, mengirim eskalasi P1, dan meminta data klien tanpa mengubah sistem atau meminta kredensial (R05, R06). Intern memantau ack; jika belum ada dalam 5 menit, Lead Support mengeskalasi ke jalur cadangan (R03). Update klien maksimal tiap 15 menit.

Syarat Pulih: GET /api/work-items stabil HTTP 200 di kantor & remote, pool tidak saturasi (waiters normal), nihil DB_POOL_ACQUIRE_TIMEOUT, dan proses bisnis terkonfirmasi normal oleh PIC klien (/healthz 200 saja tidak cukup, R08).

3. Draft Update Klien (73 kata — Jangan Dikirim Sungguhan)
Yth. Bapak/Ibu, kami mengonfirmasi bahwa halaman daftar pekerjaan di Portal Operasional saat ini mengalami gangguan dan menampilkan pesan Service Unavailable, sehingga proses kerja pengguna terhambat. Kami telah mencatat laporan Anda, mengumpulkan bukti awal, dan mengeskalasikan insiden ini kepada Lead Support serta tim aplikasi untuk diinvestigasi. Perkiraan waktu pemulihan belum dapat kami pastikan karena investigasi masih berjalan. Kami akan menyampaikan pembaruan berikutnya paling lambat 15 menit dari pesan ini. Terima kasih atas kesabaran Anda.
