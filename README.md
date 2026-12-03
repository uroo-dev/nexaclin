# NEXACLIN

## Product Requirements Document (PRD)

**Product:** NEXACLIN — Smart Clinic Management System  
**Version:** 1.0.0  
**Status:** Development Planning  
**Platform:** Web Application  
**Target:** Klinik Pratama dan Klinik Umum  
**Architecture:** Modular Clinic Management Platform

---

## 1. Product Overview

NEXACLIN adalah platform manajemen klinik berbasis web yang mengintegrasikan proses operasional klinik dalam satu sistem.

Sistem mencakup pendaftaran pasien, manajemen antrean, konsultasi dokter, rekam medis elektronik, resep, farmasi, pembayaran, hingga laporan operasional.

NEXACLIN dirancang agar setiap bagian klinik dapat bekerja melalui satu ekosistem dengan hak akses sesuai tanggung jawab masing-masing.

### Product Vision

Membangun sistem manajemen klinik yang terintegrasi, efisien, aman, dan mudah dikembangkan untuk membantu klinik mengelola pelayanan kesehatan serta operasional bisnis.

### Product Goals

1. Mengintegrasikan seluruh proses operasional klinik.
2. Mengurangi pencatatan manual dan duplikasi data.
3. Mempercepat proses pendaftaran dan pelayanan pasien.
4. Menyediakan rekam medis digital yang terstruktur.
5. Mengelola farmasi dan keuangan secara terintegrasi.
6. Menyediakan informasi operasional secara real-time.
7. Menyediakan fondasi untuk pengembangan multi-klinik dan AI.

---

## 2. Target Users & Roles

Sistem menggunakan Role-Based Access Control (RBAC).

| Role | Tanggung Jawab |
|------|----------------|
| Platform Super Admin | Mengelola platform dan tenant klinik |
| Clinic Owner | Mengelola klinik dan memantau keseluruhan operasional |
| Clinic Admin | Mengelola pengguna, layanan, dan konfigurasi |
| Receptionist | Pendaftaran, data pasien, dan antrean |
| Doctor | Konsultasi, diagnosis, tindakan, dan rekam medis |
| Nurse | Triage dan pencatatan tanda vital |
| Pharmacist | Resep, dispensing, dan stok obat |
| Cashier | Invoice, pembayaran, dan transaksi |
| Patient | Registrasi, booking, dan akses informasi pribadi |

**Access Rules:**
- Setiap role memiliki permission berbeda.
- Permission harus divalidasi di backend, bukan hanya menyembunyikan menu.
- Data klinik harus terisolasi berdasarkan tenant.
- Dokter hanya dapat mengakses data klinis sesuai penugasan dan kewenangan.
- Pasien hanya dapat melihat data miliknya sendiri.
- Aktivitas penting harus tercatat dalam audit log.

---

## 3. Functional Requirements

### A. Authentication & User Management

- Login dan logout.
- Forgot password.
- Manajemen akun pengguna.
- Role dan permission.
- Aktivasi dan penonaktifan akun.
- Pengelolaan sesi login.
- Riwayat aktivitas pengguna.
- Undangan staf dan persetujuan akun.

### B. Clinic & Branch Management

- Registrasi klinik.
- Pengaturan identitas klinik.
- Manajemen cabang.
- Pengaturan poli.
- Manajemen ruang pemeriksaan.
- Jam operasional.
- Layanan dan tarif.
- Pengaturan nomor rekam medis.
- Konfigurasi klinik per tenant.

### C. Patient Management

- Registrasi pasien baru.
- Pencarian pasien.
- Nomor rekam medis otomatis.
- Profil pasien.
- Identitas dan kontak.
- Kontak darurat.
- Riwayat alergi.
- Riwayat kunjungan.
- Riwayat diagnosis dan tindakan.
- Riwayat resep.
- Upload dokumen medis.
- Deteksi kemungkinan pasien duplikat.
- Merge pasien dengan audit dan otorisasi.

### D. Appointment Management

- Booking jadwal dokter.
- Kalender jadwal dokter.
- Pengaturan jam praktik.
- Pengaturan kapasitas jadwal.
- Pemeriksaan bentrok jadwal.
- Status appointment.
- Reschedule dan cancellation.
- Waitlist pasien.
- Pengingat jadwal.
- Riwayat appointment.

Status:
- Pending
- Confirmed
- Checked-in
- Completed
- Cancelled
- No-show

### E. Registration & Queue Management

- Pendaftaran kunjungan.
- Pembuatan nomor antrean otomatis.
- Antrean berdasarkan poli.
- Antrean berdasarkan dokter.
- Check-in menggunakan QR Code.
- Pemanggilan pasien.
- Pemindahan antrean.
- Tampilan antrean ruang tunggu.
- Update status secara real-time.

Status antrean:
- Waiting
- Called
- In Consultation
- Completed
- Skipped
- Cancelled

### F. Triage & Medical Examination

- Pencatatan keluhan awal.
- Pemeriksaan tanda vital.
- Tekanan darah.
- Suhu tubuh.
- Denyut nadi.
- Respiratory rate.
- Saturasi oksigen.
- Berat dan tinggi badan.
- Perhitungan BMI.
- Catatan perawat.
- Penandaan nilai abnormal berdasarkan rentang referensi yang dikonfigurasi.

### G. Electronic Medical Records (EMR)

- Riwayat pemeriksaan pasien.
- Catatan SOAP.
- Diagnosis menggunakan ICD-10.
- Keluhan utama.
- Pemeriksaan fisik.
- Assessment.
- Treatment plan.
- Tindakan medis.
- Riwayat alergi.
- Riwayat penyakit.
- Upload hasil pemeriksaan.
- Lampiran PDF dan gambar.
- Riwayat perubahan catatan.
- Finalisasi rekam medis.
- Tanda tangan elektronik sesuai mekanisme yang sah.

Aturan:
- Rekam medis yang telah difinalisasi tidak boleh diubah secara diam-diam.
- Koreksi dilakukan melalui mekanisme addendum.
- Setiap perubahan harus mempunyai identitas pelaku dan waktu perubahan.

### H. Prescription Management

- Pembuatan resep oleh dokter.
- Pencarian obat.
- Dosis dan aturan penggunaan.
- Jumlah obat.
- Durasi penggunaan.
- Catatan penggunaan.
- Riwayat resep.
- Cetak resep.
- Integrasi resep dengan farmasi.
- Pengecekan alergi obat.
- Peringatan potensi interaksi obat berdasarkan referensi terverifikasi.

AI atau sistem peringatan tidak boleh menggantikan keputusan dokter.

### I. Pharmacy & Inventory Management

- Master data obat.
- Kategori obat.
- Satuan obat.
- Supplier.
- Batch obat.
- Tanggal kedaluwarsa.
- Stok masuk dan keluar.
- Penyesuaian stok.
- Purchase order.
- Penerimaan barang.
- Pengeluaran obat.
- Stock opname.
- Minimum stock alert.
- Expiry alert.
- Riwayat pergerakan stok.
- Laporan persediaan.

Inventory Rules:
- Gunakan metode FEFO (First Expired, First Out).
- Stok tidak boleh menjadi negatif.
- Pengeluaran obat harus tercatat.
- Setiap batch mempunyai informasi kedaluwarsa.
- Stok diperbarui berdasarkan transaksi yang berhasil.

### J. Billing & Payment Management

- Pembuatan invoice otomatis.
- Biaya konsultasi.
- Biaya tindakan.
- Biaya obat.
- Biaya layanan tambahan.
- Diskon dengan otorisasi.
- Pajak jika berlaku.
- Pembayaran tunai dan non-tunai.
- Pembayaran parsial.
- Sisa tagihan.
- Refund dengan otorisasi.
- Cetak invoice.
- Riwayat pembayaran.
- Status pembayaran.

Status invoice:
- Draft
- Unpaid
- Partially Paid
- Paid
- Cancelled
- Refunded

### K. Financial Management

- Pendapatan harian.
- Pendapatan bulanan.
- Pengeluaran operasional.
- Kategori pengeluaran.
- Transaksi kas.
- Rekap pembayaran.
- Laporan pendapatan.
- Laporan pengeluaran.
- Laporan keuntungan operasional.
- Filter berdasarkan periode dan cabang.
- Export laporan PDF dan Excel.

### L. Patient Portal

- Registrasi dan login pasien.
- Profil pasien.
- Booking appointment.
- Pilihan dokter dan layanan.
- QR check-in.
- Informasi nomor antrean.
- Jadwal pemeriksaan.
- Riwayat kunjungan.
- Riwayat resep yang boleh diakses pasien.
- Invoice dan status pembayaran.
- Pengingat jadwal.

Portal hanya menampilkan informasi yang telah disetujui untuk dibagikan kepada pasien.

### M. Notification Management

- Notifikasi pendaftaran.
- Notifikasi appointment.
- Notifikasi perubahan jadwal.
- Notifikasi antrean.
- Notifikasi resep.
- Notifikasi stok menipis.
- Notifikasi obat kedaluwarsa.
- Notifikasi tagihan.
- Pengingat kontrol.
- Riwayat pengiriman notifikasi.

Channel:
- In-app notification.
- Email.
- WhatsApp melalui provider resmi jika sudah terintegrasi.

### N. Dashboard & Analytics

Dashboard berbeda berdasarkan role.

**Clinic Owner / Admin**
- Total pasien.
- Kunjungan hari ini.
- Jumlah antrean.
- Pendapatan.
- Invoice belum lunas.
- Obat hampir habis.
- Obat mendekati kedaluwarsa.
- Statistik layanan.
- Grafik kunjungan.
- Ringkasan operasional cabang.

**Doctor**
- Jadwal praktik.
- Antrean pasien.
- Pasien dalam pemeriksaan.
- Riwayat konsultasi.
- Tugas pemeriksaan.

**Receptionist**
- Pendaftaran hari ini.
- Appointment.
- Antrean aktif.
- Pasien menunggu.

**Pharmacist**
- Resep masuk.
- Resep belum diproses.
- Stok kritis.
- Obat mendekati kedaluwarsa.

**Cashier**
- Transaksi hari ini.
- Invoice belum dibayar.
- Pembayaran parsial.
- Rekap kas.

### O. AI Administrative Assistant

Fitur AI dikembangkan sebagai asisten administratif, bukan pengganti tenaga medis.

- Draft ringkasan kunjungan.
- Pencarian informasi administratif.
- Draft pesan follow-up.
- Ringkasan laporan operasional.
- Saran pengadaan stok berdasarkan pola penggunaan.
- Analisis tren kunjungan.
- Pencarian data menggunakan bahasa natural.

Aturan AI:
- AI tidak boleh menetapkan diagnosis atau meresepkan obat secara mandiri.
- Output harus ditinjau pengguna yang berwenang.
- Setiap output yang disimpan harus mencatat status persetujuan.
- Data kesehatan tidak boleh dikirim ke penyedia AI tanpa dasar pemrosesan dan pengamanan yang sesuai.
- Sediakan opsi non-AI jika layanan tidak tersedia.

### P. Audit Trail & Security

- Login history.
- Activity log.
- Riwayat perubahan data.
- Riwayat akses rekam medis.
- Permission management.
- Enkripsi koneksi.
- Pengamanan session.
- Rate limiting.
- Validasi input.
- Backup database.
- Pemulihan data.
- Pemisahan data tenant.
- Pembatasan akses file medis.

### Q. Integration Readiness

- Persiapan interoperabilitas SATUSEHAT.
- Struktur data pasien dan kunjungan yang terstandar.
- Persiapan mapping terminologi medis.
- Export dan import data.
- API internal.
- Integrasi provider pembayaran.
- Integrasi WhatsApp.
- Integrasi laboratorium pada fase lanjutan.

Integrasi eksternal hanya dinyatakan aktif jika API, kredensial, akses, dan pengujian resminya sudah tersedia.

---

## 4. Main User Workflow

### Workflow 1 — Patient Registration

1. Pasien datang atau melakukan booking online.
2. Receptionist mencari data pasien.
3. Jika pasien baru, receptionist membuat profil.
4. Sistem menghasilkan nomor rekam medis.
5. Receptionist membuat kunjungan.
6. Sistem menghasilkan nomor antrean.
7. Pasien menunggu pemanggilan.

### Workflow 2 — Medical Examination

1. Perawat membuka antrean pasien.
2. Perawat melakukan triage.
3. Perawat mengisi tanda vital.
4. Dokter memanggil pasien.
5. Dokter melihat riwayat pasien.
6. Dokter melakukan pemeriksaan.
7. Dokter mengisi catatan SOAP dan diagnosis.
8. Dokter membuat resep atau tindakan jika diperlukan.
9. Dokter memfinalisasi catatan pemeriksaan.

### Workflow 3 — Pharmacy

1. Apoteker menerima resep.
2. Sistem memeriksa ketersediaan obat.
3. Apoteker memproses obat berdasarkan batch dan FEFO.
4. Apoteker mencatat jumlah obat yang diserahkan.
5. Stok berkurang berdasarkan transaksi.
6. Status resep diperbarui.

### Workflow 4 — Billing

1. Sistem membuat invoice dari layanan dan obat.
2. Kasir memeriksa tagihan.
3. Pasien melakukan pembayaran.
4. Sistem mencatat pembayaran.
5. Jika belum lunas, sistem menyimpan sisa tagihan.
6. Jika lunas, sistem memperbarui status invoice.
7. Bukti pembayaran dapat dicetak.

### Workflow 5 — Follow-up

1. Dokter menentukan jadwal kontrol.
2. Sistem membuat pengingat.
3. Pasien menerima notifikasi.
4. Pasien dapat melakukan booking ulang.
5. Riwayat kontrol tersimpan.

---

## 5. Core Database Entities

Daftar entitas utama untuk perancangan database PostgreSQL.

**Identity & Tenant**
- tenants
- clinics
- branches
- users
- roles
- permissions
- role_permissions
- user_roles

**Clinic Operations**
- departments
- rooms
- services
- doctors
- doctor_schedules
- patients
- patient_documents
- appointments
- visits
- queues

**Medical Records**
- triages
- vital_signs
- medical_records
- diagnoses
- icd_codes
- medical_actions
- allergies
- prescriptions
- prescription_items
- medical_attachments

**Pharmacy**
- medicines
- medicine_categories
- medicine_units
- suppliers
- medicine_batches
- stock_movements
- purchase_orders
- purchase_order_items
- stock_adjustments

**Finance**
- invoices
- invoice_items
- payments
- payment_methods
- expenses
- expense_categories
- cash_transactions

**System**
- notifications
- notification_logs
- audit_logs
- user_sessions
- tenant_settings
- system_settings
- ai_requests

Database wajib menggunakan foreign key, unique constraints, indexing, transaksi database, dan aturan tenant isolation yang konsisten.

---

## 6. Business Rules

1. Setiap pasien memiliki nomor rekam medis unik dalam satu klinik.
2. Setiap kunjungan harus terhubung dengan pasien dan klinik.
3. Appointment tidak boleh melampaui kapasitas jadwal dokter.
4. Nomor antrean harus unik dalam lingkup tanggal dan antrean terkait.
5. Pemeriksaan harus dilakukan oleh tenaga medis dengan kewenangan yang sesuai.
6. Rekam medis final tidak boleh dihapus atau diubah tanpa mekanisme koreksi.
7. Resep hanya dapat dibuat oleh dokter yang berwenang.
8. Obat yang diserahkan harus tercatat dalam transaksi farmasi.
9. Stok obat tidak boleh negatif.
10. Invoice dihitung dan divalidasi di server.
11. Pembayaran parsial harus mempertahankan saldo tagihan.
12. Refund memerlukan otorisasi.
13. Semua transaksi penting menggunakan database transaction.
14. Semua data harus terisolasi berdasarkan tenant.
15. Semua aktivitas sensitif harus masuk audit log.

---

## 7. Non-Functional Requirements

**Performance**
- Halaman operasional harus responsif.
- Gunakan pagination untuk tabel besar.
- Optimalkan query database.
- Hindari N+1 query.
- Proses berat dapat menggunakan queue.

**Security**
- Backend authorization.
- Password hashing.
- CSRF protection.
- Rate limiting.
- Validasi dan sanitasi input.
- Secure file storage.
- Tenant isolation.
- Audit logging.
- Backup dan recovery.

**Usability**
- Responsive desktop, tablet, dan mobile.
- Navigasi konsisten.
- Form mudah digunakan.
- Status transaksi mudah dipahami.
- Loading, empty, success, dan error states tersedia.

**Reliability**
- Transaksi keuangan dan stok harus konsisten.
- Proses penting dapat ditelusuri.
- Backup terjadwal.
- Error tercatat pada log.

**Privacy**
- Data pasien termasuk data pribadi spesifik.
- Terapkan prinsip least privilege.
- Batasi akses berdasarkan kebutuhan pekerjaan.
- Terapkan kebijakan retensi data.
- Gunakan data sintetis untuk demo dan testing.

---

## 8. Technical Architecture

**Backend**
- Laravel 13
- PHP 8.3+
- Laravel Eloquent ORM
- Laravel Policies dan Middleware
- Laravel Validation
- Laravel Queues

**Frontend**
- Blade
- Tailwind CSS
- JavaScript
- ApexCharts
- Lucide Icons

**Database**
- PostgreSQL

**Realtime**
- Laravel Reverb

**Development Tools**
- Git
- GitHub
- Composer
- Node.js / npm
- PHPUnit atau Pest

**Architecture Pattern**
- Modular Monolith
- Service Layer untuk proses bisnis kompleks
- Form Request untuk validasi
- Policies untuk otorisasi
- Database Transactions untuk proses kritis

Hindari memecah sistem menjadi microservices pada tahap awal.

---

## 9. Development Priorities

### Phase 1 — Core Foundation (MVP)

- Authentication.
- Tenant dan clinic setup.
- User dan role management.
- Patient management.
- Doctor management.
- Appointment.
- Registration.
- Queue management.
- Triage.
- Medical records.
- Prescription.
- Basic pharmacy.
- Invoice.
- Payment.
- Basic dashboard.

### Phase 2 — Operational Upgrade

- Batch inventory.
- FEFO.
- Supplier dan purchase order.
- Expense management.
- Financial analytics.
- Patient portal.
- QR check-in.
- Realtime queue.
- Notification.
- PDF dan Excel export.
- Audit trail yang lebih lengkap.

### Phase 3 — Advanced Features

- AI Administrative Assistant.
- Multi-branch analytics.
- Waitlist automation.
- Drug interaction reference integration.
- Advanced operational analytics.
- SATUSEHAT integration.
- External payment integration.
- WhatsApp integration.

---

## 10. MVP Acceptance Criteria

MVP dianggap berhasil jika:

1. Admin dapat membuat dan mengelola klinik.
2. Admin dapat mengatur akun dan hak akses.
3. Receptionist dapat mendaftarkan pasien.
4. Sistem dapat menghasilkan nomor rekam medis dan antrean.
5. Dokter dapat melakukan pemeriksaan dan menyimpan SOAP.
6. Dokter dapat membuat resep.
7. Apoteker dapat memproses resep dan stok.
8. Kasir dapat membuat invoice dan menerima pembayaran.
9. Sistem dapat mencatat pembayaran parsial.
10. Dashboard menampilkan data transaksi dan kunjungan yang benar.
11. Pengguna tidak dapat mengakses data di luar kewenangannya.
12. Aktivitas penting dapat ditelusuri.
13. Semua alur utama dapat diuji dari awal sampai akhir.

---

## 11. Project Success Metrics

- Seluruh alur pasien berhasil dijalankan tanpa pencatatan ganda.
- Tidak ada transaksi stok yang menghasilkan stok negatif.
- Tidak ada perhitungan invoice yang dipercayakan kepada frontend.
- Data antar-tenant tidak dapat diakses silang.
- Setiap role hanya mengakses fitur sesuai permission.
- Data rekam medis dapat ditelusuri.
- Laporan sesuai dengan transaksi sumber.
- Sistem dapat digunakan melalui desktop dan mobile.

---

## 12. Product Differentiation

NEXACLIN tidak hanya berfokus pada pencatatan administrasi klinik.

Keunggulan produk yang ingin diwujudkan:

1. **Unified Workflow:** Seluruh proses dari pendaftaran sampai pembayaran terhubung.
2. **Patient 360:** Informasi pasien dan riwayat layanan dalam satu timeline.
3. **Smart Pharmacy:** Batch tracking, FEFO, dan expiry monitoring.
4. **Financial Visibility:** Pendapatan, pengeluaran, invoice, dan pembayaran terintegrasi.
5. **Operational Intelligence:** Dashboard yang membantu pemilik memahami kondisi klinik.
6. **Human-Controlled AI:** AI membantu pekerjaan administratif tanpa mengambil keputusan medis.
7. **Security First:** Tenant isolation, RBAC, dan audit trail.
8. **Scalable Architecture:** Fondasi untuk banyak klinik dan cabang.

---

## 13. Out of Scope for Initial Release

Fitur berikut tidak menjadi prioritas MVP:

- Diagnosis otomatis oleh AI.
- Resep otomatis oleh AI.
- Telemedicine video.
- Aplikasi native Android dan iOS.
- Sistem rawat inap kompleks.
- Sistem asuransi dan klaim BPJS penuh.
- Payroll dan HR kompleks.
- Integrasi eksternal yang belum memiliki akses API resmi.

Fitur tersebut dapat masuk roadmap setelah core system stabil.

---

## 14. Final Product Statement

NEXACLIN adalah Smart Clinic Management System yang dirancang untuk mengintegrasikan pelayanan pasien, rekam medis, antrean, farmasi, keuangan, dan analisis operasional dalam satu platform.

Dengan pendekatan modular, kontrol akses yang ketat, pengelolaan data terintegrasi, dan fitur otomasi, NEXACLIN bertujuan membantu klinik menjalankan operasional secara lebih efisien, terstruktur, dan terukur.

**Product Tagline:**

"Smarter Operations. Better Healthcare."