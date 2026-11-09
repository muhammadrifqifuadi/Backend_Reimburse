# Reimburse API

<p align="center">
  <strong>Backend REST API untuk Sistem Reimbursement Perusahaan</strong><br>
  FastAPI · PostgreSQL · SQLAlchemy · Docker
</p>

---

## 1. Gambaran Umum

**Reimburse API** adalah layanan backend untuk mendukung proses pengajuan, pemeriksaan, persetujuan, dan pembayaran klaim reimbursement karyawan. Sistem dirancang untuk memisahkan tanggung jawab setiap peran serta menyediakan pencatatan aktivitas yang berkaitan dengan proses klaim.

Backend menyediakan REST API yang dapat diintegrasikan dengan aplikasi web maupun aplikasi mobile.

### Alur proses bisnis

```text
KARYAWAN                 HRD                    FINANCE
   |                      |                        |
   |-- Buat klaim ------->|                        |
   |-- Tambah rincian     |                        |
   |-- Upload kwitansi    |                        |
   |-- Ajukan klaim ----->|                        |
   |                      |-- Review klaim         |
   |                      |-- Setujui / Tolak      |
   |                      |-- Minta revisi         |
   |                      |                        |
   |                      |       Klaim disetujui  |
   |                      |----------------------->|
   |                      |                        |-- Verifikasi
   |                      |                        |-- Setujui / Tolak
   |                      |                        |-- Proses pembayaran
   |<-----------------------------------------------|
   |               Status dan riwayat klaim        |
```

Tahapan persetujuan saat ini dikonfigurasi melalui `APPROVAL_STEPS` pada `app/core/constants.py`, dengan urutan default **HRD → Finance → Pembayaran oleh Finance**.

> **Cakupan repository:** repository ini berisi backend API. Frontend atau antarmuka pengguna dikembangkan dan dijalankan secara terpisah.

---

## 2. Peran dan Hak Akses

Sistem memiliki empat role utama.

| Role | Tanggung jawab dan akses |
|---|---|
| `admin` | Mengelola akun pengguna dan master data. Tidak mengajukan, menyetujui, atau membayar klaim. |
| `karyawan` | Membuat dan mengelola klaim milik sendiri, mengunggah bukti pengeluaran, mengajukan klaim, serta melihat status dan riwayatnya. |
| `hrd` | Meninjau klaim, menyetujui, menolak, atau meminta revisi. Dapat mengelola kebijakan limit dan mengajukan klaim sendiri. |
| `finance` | Melakukan verifikasi tahap Finance, melihat rekening tujuan pembayaran, memproses pembayaran, dan mengakses riwayat pembayaran. Dapat mengajukan klaim sendiri. |

### Ketentuan pemisahan tugas

- Pengguna tidak dapat menyetujui klaim miliknya sendiri.
- Pengguna Finance tidak dapat membayar klaim miliknya sendiri.
- HRD dan Finance dapat mengajukan klaim sebagai pemohon, tetapi keputusan harus dilakukan oleh pengguna lain yang berwenang.
- Siapkan minimal **dua akun HRD dan dua akun Finance** apabila pengguna dengan role tersebut juga akan mengajukan klaim. Hal ini diperlukan agar klaim milik mereka dapat diproses oleh rekan dengan role yang sama pada tahap terkait.
- Admin tidak memiliki hak untuk mengajukan atau memutuskan klaim.

---

## 3. Status Klaim

| Status | Keterangan |
|---|---|
| `draft` | Klaim sedang disiapkan dan belum diajukan. |
| `submitted` | Klaim telah diajukan dan menunggu keputusan tahap HRD. |
| `approved_hrd` | Klaim telah disetujui HRD dan menunggu verifikasi Finance. |
| `approved_finance` | Klaim telah melewati tahap Finance dan menunggu pembayaran. |
| `paid` | Pembayaran klaim telah dicatat oleh Finance. |
| `rejected` | Klaim ditolak. |
| `revision_requested` | Klaim dikembalikan kepada pemohon untuk diperbaiki. |
| `cancelled` | Klaim dibatalkan oleh pemohon sesuai ketentuan sistem. |

Status dan tahap persetujuan didefinisikan di `app/core/constants.py`.

---

## 4. Fitur Utama

### 4.1 Autentikasi dan Pengelolaan Akun

- Login menggunakan email dan password.
- Access token dan refresh token berbasis JWT.
- Informasi profil pengguna melalui endpoint `/auth/me`.
- Penggantian password.
- Lupa password dan reset password menggunakan token melalui email.
- Password sementara dibuat otomatis saat admin membuat akun.
- Pengguna wajib mengganti password sementara pada login pertama.
- Logout membatalkan sesi aktif melalui mekanisme versi token.
- Admin dapat menonaktifkan akun dan melakukan reset password pengguna.

### 4.2 Pengajuan Reimbursement

- Membuat klaim dalam status draft.
- Menambahkan, mengubah, dan menghapus item pengeluaran.
- Mengunggah lampiran kwitansi untuk item klaim.
- Mengajukan klaim setelah data memenuhi validasi.
- Memilih rekening tujuan saat pengajuan.
- Mengubah klaim yang masih berada pada status yang dapat diedit.
- Membatalkan klaim sesuai status yang diizinkan.
- Melihat detail, daftar, dan status klaim.

### 4.3 Persetujuan dan Verifikasi

- Daftar klaim yang menunggu keputusan pengguna sesuai role.
- Riwayat keputusan persetujuan.
- Persetujuan klaim.
- Penolakan klaim dengan alasan.
- Permintaan revisi kepada pemohon.
- Persetujuan nominal per item dapat dilakukan sebagian sesuai aturan sistem.

### 4.4 Pembayaran

- Daftar klaim yang siap dibayar.
- Riwayat pembayaran.
- Akses rekening tujuan pembayaran oleh Finance.
- Pencatatan tanggal pembayaran dan referensi bank.
- Unggah bukti pembayaran.
- Unduh bukti transfer sesuai hak akses.

### 4.5 Master Data

Master data yang tersedia meliputi:

- Data departemen.
- Level jabatan.
- Kategori pengeluaran.
- Kebijakan limit reimbursement berdasarkan level jabatan dan kategori.
- Data pengguna.
- Daftar bank untuk pilihan rekening.

Pengelolaan master data dilakukan sesuai pembatasan role pada endpoint terkait.

### 4.6 Laporan dan Dokumen

- Ringkasan klaim berdasarkan status, kategori, dan departemen.
- Filter laporan berdasarkan rentang tanggal dan departemen.
- Ekspor rekap klaim ke Excel.
- Pembuatan dokumen klaim dalam format PDF.

### 4.7 Logging dan Audit

- Request log mencatat metode, path, status respons, IP, user agent, dan durasi request.
- Audit log mencatat aktivitas penting pada entitas terkait.
- Akses Finance terhadap nomor rekening penuh dicatat dalam audit log.
- Perubahan data rekening dan aktivitas akun tertentu dicatat sebagai aktivitas audit.

---

## 5. Teknologi yang Digunakan

| Komponen | Teknologi |
|---|---|
| Bahasa pemrograman | Python 3.11 |
| Backend framework | FastAPI |
| ASGI server | Uvicorn |
| ORM | SQLAlchemy 2 |
| Database | PostgreSQL 16 |
| Validasi data | Pydantic 2 |
| Konfigurasi environment | pydantic-settings |
| Autentikasi token | PyJWT |
| Hash password | bcrypt |
| Enkripsi data rekening | cryptography (Fernet) |
| Ekspor Excel | openpyxl |
| Pembuatan PDF | ReportLab |
| Pengiriman email | SMTP |
| Containerization | Docker dan Docker Compose |
| Upload file | python-multipart |

---

## 6. Arsitektur Backend

Backend menggunakan pemisahan tanggung jawab berdasarkan domain dan lapisan aplikasi.

```text
Client (Web / Mobile)
        |
        v
   FastAPI Router
        |
        v
    Controller
        |
        +------ Schema (validasi request/response)
        |
        v
      Model
        |
        v
   SQLAlchemy ORM
        |
        v
    PostgreSQL

Controller / Service
        |
        +------ Email Service
        +------ File Storage
        +------ PDF Generator
        +------ Excel Export
        +------ Audit Service
        +------ Approval Workflow
```

### Prinsip pemisahan

- **Routes:** mendefinisikan endpoint HTTP, dependency, dan response.
- **Controllers:** menangani proses bisnis dan interaksi data.
- **Schemas:** mendefinisikan validasi serta struktur request dan response.
- **Models:** merepresentasikan tabel dan relasi database.
- **Services:** menangani proses pendukung seperti email, penyimpanan file, audit, workflow, PDF, dan Excel.
- **Core:** menyimpan konfigurasi, koneksi database, keamanan, dependency, dan konstanta aplikasi.

---

## 7. Struktur Folder

```text
Backend_Reimburse/
├── app/
│   ├── api/
│   │   └── routes/
│   │       ├── approval/
│   │       ├── auth/
│   │       ├── bank_account/
│   │       ├── masterdata/
│   │       ├── payment/
│   │       ├── reimbursement/
│   │       └── report/
│   │
│   ├── controllers/
│   │   ├── approval/
│   │   ├── auth/
│   │   ├── bank_account/
│   │   ├── masterdata/
│   │   ├── payment/
│   │   ├── reimbursement/
│   │   └── report/
│   │
│   ├── core/
│   │   ├── config.py
│   │   ├── constants.py
│   │   ├── database.py
│   │   ├── dependencies.py
│   │   ├── security.py
│   │   └── startup.py
│   │
│   ├── db/
│   │   └── schema.sql
│   │
│   ├── middleware/
│   │   └── auth_logging.py
│   │
│   ├── models/
│   │   ├── approval/
│   │   ├── auth/
│   │   ├── bank_account/
│   │   ├── log/
│   │   ├── masterdata/
│   │   ├── payment/
│   │   └── reimbursement/
│   │
│   ├── schemas/
│   │   ├── approval/
│   │   ├── auth/
│   │   ├── bank_account/
│   │   ├── masterdata/
│   │   ├── payment/
│   │   └── reimbursement/
│   │
│   ├── services/
│   │   ├── approval_workflow.py
│   │   ├── audit.py
│   │   ├── email_utils.py
│   │   ├── export_excel.py
│   │   ├── file_storage.py
│   │   ├── pdf_generator.py
│   │   └── policy_validator.py
│   │
│   ├── utils/
│   ├── static/
│   ├── main.py
│   └── seed.py
│
├── scripts/
│   └── generate_schema.py
│
├── .dockerignore
├── .env.example
├── .gitignore
├── Dockerfile
├── docker-compose.yml
└── requirements.txt
```

---

## 8. Persyaratan Sistem

Sebelum menjalankan backend, siapkan:

- Python 3.11 atau lebih baru untuk mode lokal.
- PostgreSQL 16 atau kompatibel.
- Docker Desktop / Docker Engine dan Docker Compose untuk mode Docker.
- Akun email pengirim dengan akses SMTP untuk pengiriman password sementara dan reset password.
- Git untuk mengambil source code.

---

## 9. Instalasi dan Menjalankan Aplikasi

### Opsi A — Menggunakan Docker Compose

Cara ini menjalankan PostgreSQL dan backend API melalui Docker Compose.

**1. Clone repository**

```bash
git clone https://github.com/muhammadrifqifuadi/Backend_Reimburse.git
cd Backend_Reimburse
```

**2. Buat file environment**

Linux / macOS:

```bash
cp .env.example .env
```

Windows CMD:

```cmd
copy .env.example .env
```

**3. Atur koneksi database pada `.env`**

Untuk koneksi dari container API ke container PostgreSQL, gunakan hostname service `db`, bukan `localhost`.

```env
DATABASE_URL=postgresql+psycopg2://postgres:UBAH_PASSWORD@db:5432/reimburse
```

Sesuaikan password tersebut dengan `POSTGRES_PASSWORD` pada `docker-compose.yml`. Untuk penggunaan kantor, ubah kredensial default pada konfigurasi Compose dan gunakan secret yang aman.

**4. Jalankan container**

```bash
docker compose up --build -d
```

**5. Buat akun Admin pertama**

Pastikan container API sudah berjalan, kemudian jalankan:

```bash
docker compose exec api python -m app.seed
```

Ikuti prompt untuk mengisi email, nama, dan password Admin pertama. Password diminta secara interaktif jika `ADMIN_PASSWORD` tidak diisi pada `.env`.

**6. Periksa layanan**

```bash
docker compose ps
docker compose logs -f api
```

Akses API:

| Layanan | Alamat |
|---|---|
| Root API | `http://localhost:8000/` |
| Swagger UI | `http://localhost:8000/docs` |
| ReDoc | `http://localhost:8000/redoc` |
| RapiDoc | `http://localhost:8000/rapidoc` |
| Health check | `http://localhost:8000/health` |

RapiDoc menggunakan file lokal jika `app/static/rapidoc/rapidoc-min.js` tersedia. Jika tidak, halaman mengambil library dari CDN.

**Perintah Docker lainnya**

```bash
# Melihat log API
docker compose logs -f api

# Menghentikan container
docker compose down

# Menjalankan kembali container
docker compose up -d

# Menghapus container dan volume database (PERMANEN menghapus data database)
docker compose down -v
```

> Jangan menjalankan `docker compose down -v` pada lingkungan yang berisi data perusahaan kecuali penghapusan data memang direncanakan dan backup sudah tersedia.

### Opsi B — Menjalankan secara Lokal

**1. Clone repository dan masuk ke folder proyek**

```bash
git clone https://github.com/muhammadrifqifuadi/Backend_Reimburse.git
cd Backend_Reimburse
```

**2. Buat virtual environment**

Windows:

```cmd
python -m venv .venv
.venv\Scripts\activate
```

Linux / macOS:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

**3. Install dependency**

```bash
pip install -r requirements.txt
```

**4. Siapkan database PostgreSQL**

Buat database, misalnya:

```sql
CREATE DATABASE reimburse;
```

**5. Atur `.env`**

```bash
cp .env.example .env
```

Untuk koneksi PostgreSQL yang berjalan langsung di komputer lokal, contoh:

```env
DATABASE_URL=postgresql+psycopg2://postgres:PASSWORD_DATABASE@localhost:5432/reimburse
```

**6. Jalankan API**

```bash
uvicorn app.main:app --reload
```

**7. Buat Admin pertama**

Buka terminal lain pada virtual environment yang sama:

```bash
python -m app.seed
```

Aplikasi membuat tabel secara otomatis saat startup jika `AUTO_CREATE_TABLES=true`.

---

## 10. Konfigurasi Environment

Salin `.env.example` menjadi `.env`. Berikut variabel konfigurasi utama:

| Variabel | Fungsi |
|---|---|
| `APP_NAME` | Nama aplikasi pada dokumentasi API. |
| `DEBUG` | Mode debug. Nonaktifkan pada production. |
| `DATABASE_URL` | URL koneksi PostgreSQL. |
| `CORS_ORIGINS` | Daftar origin frontend yang diizinkan, dipisahkan koma. |
| `SECRET_KEY` | Kunci penandatanganan JWT. |
| `ENCRYPTION_KEY` | Kunci enkripsi nomor rekening menggunakan Fernet. |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | Masa berlaku access token. |
| `REFRESH_TOKEN_EXPIRE_DAYS` | Masa berlaku refresh token. |
| `RESET_TOKEN_EXPIRE_MINUTES` | Masa berlaku token reset password. |
| `UPLOAD_DIR` | Direktori penyimpanan lampiran dan bukti pembayaran. |
| `MAX_UPLOAD_MB` | Batas ukuran file upload. |
| `CLAIM_MAX_AGE_DAYS` | Batas umur tanggal klaim. |
| `RECEIPT_REQUIRED_ABOVE` | Ambang nominal yang mewajibkan kwitansi. |
| `AUTO_CREATE_TABLES` | Mengaktifkan pembuatan tabel otomatis saat startup. |
| `ADMIN_EMAIL` | Email untuk pembuatan Admin pertama. |
| `ADMIN_NAME` | Nama Admin pertama. |
| `ADMIN_PASSWORD` | Password Admin pertama; dapat dikosongkan agar diminta secara interaktif. |
| `SMTP_HOST` | Host SMTP untuk pengiriman email. |
| `SMTP_PORT` | Port SMTP. |
| `SMTP_USER` | Username akun SMTP. |
| `SMTP_PASSWORD` | Password atau App Password SMTP. |
| `SMTP_FROM` | Alamat email pengirim. |
| `FRONTEND_LOGIN_URL` | URL halaman login yang dicantumkan pada email akun. |
| `FRONTEND_RESET_URL` | URL frontend untuk proses reset password; mendukung placeholder `{token}`. |

### Membuat kunci keamanan

**SECRET_KEY**

Buat string acak yang kuat:

```bash
python -c "import secrets; print(secrets.token_urlsafe(48))"
```

**ENCRYPTION_KEY**

Buat kunci Fernet:

```bash
python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"
```

> **Penting:** simpan `SECRET_KEY` dan `ENCRYPTION_KEY` dengan aman. Jangan commit file `.env` ke repository. Jangan mengganti `ENCRYPTION_KEY` setelah data rekening terenkripsi tersimpan, karena data lama tidak dapat didekripsi menggunakan kunci baru.

---

## 11. Konfigurasi Email (SMTP)

Email digunakan untuk mengirim password sementara saat akun dibuat dan token reset password saat pengguna meminta pemulihan akun.

Sistem membutuhkan satu akun pengirim. Pengguna dapat menggunakan alamat email masing-masing sebagai alamat login dan penerima email.

Contoh konfigurasi Gmail:

```env
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=reimburse.perusahaan@gmail.com
SMTP_PASSWORD=APP_PASSWORD_GMAIL
SMTP_FROM=reimburse.perusahaan@gmail.com
```

Gunakan **Google App Password**, bukan password login Gmail biasa. Aktifkan Verifikasi 2 Langkah pada akun Google sebelum membuat App Password.

Jika SMTP belum dikonfigurasi, proses pembuatan akun pengguna yang membutuhkan pengiriman password sementara akan ditolak oleh API. Konfigurasikan dan uji layanan email sebelum onboarding pengguna.

---

## 12. Dokumentasi API

Dokumentasi interaktif tersedia melalui Swagger UI:

```text
http://localhost:8000/docs
```

Semua endpoint yang memerlukan autentikasi menggunakan header:

```http
Authorization: Bearer <access_token>
```

### Ringkasan endpoint

| Modul | Method | Endpoint | Fungsi |
|---|---|---|---|
| Auth | `POST` | `/auth/login` | Login pengguna. |
| Auth | `POST` | `/auth/refresh` | Memperbarui token. |
| Auth | `GET` | `/auth/me` | Mendapatkan profil pengguna. |
| Auth | `POST` | `/auth/change-password` | Mengganti password. |
| Auth | `POST` | `/auth/forgot-password` | Meminta token reset password. |
| Auth | `POST` | `/auth/reset-password` | Mengatur password baru. |
| Auth | `POST` | `/auth/logout` | Mengakhiri sesi aktif. |
| Master Data | `GET` | `/masterdata/banks` | Daftar bank. |
| Master Data | `GET/POST/PUT` | `/masterdata/departments` | Data departemen. |
| Master Data | `GET/POST/PUT` | `/masterdata/job-levels` | Data level jabatan. |
| Master Data | `GET/POST/PUT` | `/masterdata/categories` | Kategori pengeluaran. |
| Master Data | `GET/POST/PUT` | `/masterdata/policies` | Kebijakan limit klaim. |
| Master Data | `GET/POST/PUT` | `/masterdata/users` | Pengelolaan pengguna. |
| Master Data | `POST` | `/masterdata/users/{user_id}/reset-password` | Reset password oleh Admin. |
| Bank Account | `GET/POST` | `/bank-accounts` | Melihat dan menambahkan rekening sendiri. |
| Bank Account | `PUT/DELETE` | `/bank-accounts/{account_id}` | Mengubah atau menghapus rekening. |
| Bank Account | `PATCH` | `/bank-accounts/{account_id}/default` | Menetapkan rekening utama. |
| Reimbursement | `POST/GET` | `/reimbursements` | Membuat dan melihat klaim sendiri. |
| Reimbursement | `GET` | `/reimbursements/all` | Melihat daftar klaim sesuai role. |
| Reimbursement | `GET/PUT` | `/reimbursements/{claim_id}` | Melihat dan mengubah detail klaim. |
| Reimbursement | `POST/PUT/DELETE` | `/reimbursements/{claim_id}/items` | Mengelola item klaim. |
| Reimbursement | `POST` | `/reimbursements/{claim_id}/items/{item_id}/attachments` | Mengunggah kwitansi. |
| Reimbursement | `POST` | `/reimbursements/{claim_id}/submit` | Mengajukan klaim. |
| Reimbursement | `POST` | `/reimbursements/{claim_id}/cancel` | Membatalkan klaim. |
| Approval | `GET` | `/approvals/pending` | Daftar klaim menunggu keputusan. |
| Approval | `GET` | `/approvals/history` | Riwayat keputusan. |
| Approval | `POST` | `/approvals/{claim_id}/approve` | Menyetujui klaim. |
| Approval | `POST` | `/approvals/{claim_id}/reject` | Menolak klaim. |
| Approval | `POST` | `/approvals/{claim_id}/request-revision` | Meminta revisi klaim. |
| Payment | `GET` | `/payments/pending` | Daftar klaim siap dibayar. |
| Payment | `GET` | `/payments` | Riwayat pembayaran. |
| Payment | `GET` | `/payments/{claim_id}/destination` | Melihat rekening tujuan pembayaran. |
| Payment | `POST` | `/payments/{claim_id}/pay` | Mencatat pembayaran dan bukti transfer. |
| Report | `GET` | `/reports/summary` | Ringkasan laporan klaim. |
| Report | `GET` | `/reports/export` | Ekspor laporan Excel. |
| Report | `GET` | `/reports/{claim_id}/pdf` | Mengunduh dokumen klaim PDF. |

> Ringkasan di atas merupakan daftar endpoint utama. Detail parameter, format body, response, dan pembatasan akses dapat dilihat pada Swagger UI atau OpenAPI schema.

---

## 13. Aturan Bisnis dan Validasi

### Pengajuan klaim

- Klaim dibuat dalam status `draft`.
- Pemohon hanya dapat mengelola klaim miliknya sendiri.
- Klaim hanya dapat diedit pada status yang diizinkan, yaitu `draft` dan `revision_requested`.
- Pengajuan membutuhkan rekening tujuan dan harus memenuhi validasi klaim.
- Pembatalan hanya diperbolehkan pada status yang ditentukan oleh sistem.

### Kebijakan limit

Kebijakan limit dapat dikaitkan dengan kombinasi level jabatan dan kategori pengeluaran. Batas yang didukung meliputi limit per transaksi, per bulan, dan ketentuan lain sesuai konfigurasi kebijakan.

Pelanggaran kebijakan tertentu dapat ditandai sebagai `policy_flags` untuk menjadi bahan pemeriksaan reviewer. Validasi wajib tetap diberlakukan saat proses pengajuan.

### Lampiran kwitansi

Format file yang diterima:

- JPG / JPEG
- PNG
- PDF

Validasi file meliputi ekstensi, ukuran maksimum, dan pemeriksaan signature/magic bytes. File disimpan menggunakan nama acak, bukan nama file asli. Checksum SHA-256 digunakan untuk mendeteksi penggunaan file kwitansi yang sama pada klaim aktif lain.

### Data rekening

- Nomor rekening disimpan dalam bentuk terenkripsi menggunakan Fernet.
- Nomor rekening ditampilkan dalam bentuk tersamarkan pada endpoint rekening pengguna.
- Nomor rekening penuh hanya tersedia bagi Finance pada proses pembayaran yang diizinkan.
- Data rekening yang digunakan pada pengajuan disimpan sebagai snapshot pada klaim.

---

## 14. Keamanan Aplikasi

Implementasi keamanan yang terdapat pada source code meliputi:

- Autentikasi menggunakan JWT Bearer Token.
- Hash password menggunakan bcrypt.
- Pembatasan akses berdasarkan role.
- Enkripsi nomor rekening menggunakan Fernet.
- Password sementara acak dan kewajiban mengganti password pada login pertama.
- Token reset password sekali pakai dengan masa berlaku.
- Invalidasi sesi melalui `token_version`.
- Validasi tipe dan ukuran file upload.
- Pencatatan request dan audit aktivitas tertentu.
- Pembatasan akses ke informasi rekening penuh.

### Rekomendasi sebelum deployment perusahaan

Hal berikut perlu dipastikan dan dikonfigurasi oleh tim IT sebelum sistem digunakan pada lingkungan operasional:

1. Ganti seluruh credential dan secret default.
2. Gunakan HTTPS melalui reverse proxy atau gateway yang dikelola.
3. Batasi `CORS_ORIGINS` hanya ke domain frontend resmi.
4. Pastikan PostgreSQL tidak diekspos ke jaringan publik.
5. Terapkan rate limiting pada endpoint autentikasi dan reset password di lapisan proxy atau layanan terkait.
6. Siapkan backup database terjadwal dan uji proses restore.
7. Lindungi direktori upload dan pastikan backup lampiran dilakukan.
8. Kelola secret menggunakan mekanisme secret management yang sesuai.
9. Evaluasi konfigurasi logging, retensi log, monitoring, dan alert.
10. Lakukan pengujian keamanan, pengujian beban, serta UAT bersama pemilik proses bisnis.

> Dokumentasi ini menjelaskan implementasi yang terlihat pada repository. Pencantuman fitur keamanan bukan pengganti audit keamanan atau persetujuan deployment dari tim IT perusahaan.

---

## 15. Database dan Pengelolaan Skema

Model database dikelola menggunakan SQLAlchemy ORM. Definisi skema SQL juga tersedia pada:

```text
app/db/schema.sql
```

Saat ini aplikasi mendukung pembuatan tabel otomatis melalui konfigurasi:

```env
AUTO_CREATE_TABLES=true
```

`Base.metadata.create_all()` membuat tabel yang belum tersedia, tetapi bukan mekanisme migrasi untuk mengubah struktur tabel yang sudah ada.

Untuk pengembangan skema jangka panjang dan deployment production, gunakan mekanisme migrasi database seperti Alembic setelah alur migrasi disiapkan dan diuji.

---

## 16. Penyimpanan File dan Backup

File lampiran disimpan pada direktori yang ditentukan oleh:

```env
UPLOAD_DIR=uploads
```

Pada konfigurasi Docker Compose, direktori `./uploads` di-mount ke `/app/uploads` pada container API.

Data PostgreSQL disimpan pada named volume Docker `pgdata`.

**Komponen yang perlu masuk dalam prosedur backup:**

- Database PostgreSQL.
- Direktori upload yang berisi lampiran dan bukti pembayaran.
- Salinan aman konfigurasi dan secret yang diperlukan untuk pemulihan.

Backup harus disimpan pada lokasi yang terpisah dari server aplikasi dan diuji melalui prosedur restore berkala.

---

## 17. Batasan dan Pengembangan Selanjutnya

Hal-hal berikut belum tersedia atau masih perlu disiapkan berdasarkan kondisi repository saat ini:

- Frontend aplikasi tidak termasuk dalam repository backend ini.
- Tabel role terpisah belum digunakan; role disimpan pada kolom `users.role`.
- Konfigurasi tahapan approval saat ini berada pada konstanta `APPROVAL_STEPS`, belum dikelola melalui tabel workflow.
- Delegasi persetujuan HRD saat cuti belum tersedia.
- Persetujuan berjenjang berdasarkan nominal belum tersedia.
- Notifikasi in-app belum tersedia.
- Mekanisme upload bukti transfer tersedia pada proses pembayaran Finance; pengembangan notifikasi dan alur pendukungnya masih dapat diperluas.
- Migrasi database terstruktur untuk production perlu disiapkan.

Daftar ini dapat diperbarui mengikuti perubahan kebutuhan dan pengembangan aplikasi.

---

## 18. Informasi Repository

| Informasi | Detail |
|---|---|
| Nama proyek | Backend Reimburse |
| Jenis aplikasi | REST API |
| Framework | FastAPI |
| Database | PostgreSQL |
| Repository | [Backend_Reimburse](https://github.com/muhammadrifqifuadi/Backend_Reimburse) |
| Dokumentasi API lokal | `http://localhost:8000/docs` |

---

## 19. Lisensi dan Penggunaan

Repository ini merupakan proyek backend aplikasi reimbursement. Ketentuan penggunaan, distribusi, dan kontribusi mengikuti kebijakan pemilik repository atau organisasi yang menaunginya.

---

<p align="center">
  <sub>Backend Reimburse · Technical Documentation</sub>
</p>
