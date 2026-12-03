# Contributing to NEXACLIN

Terima kasih telah berkontribusi pada NEXACLIN — Smart Clinic Management System. Kami sangat menghargai kontribusi Anda untuk membuat sistem manajemen klinik ini lebih baik.

## 📋 Daftar Isi

- [Code of Conduct](#code-of-conduct)
- [Cara Berkontribusi](#cara-berkontribusi)
- [Standar Pengembangan](#standar-pengembangan)
- [Panduan Commit](#panduan-commit)
- [Panduan Pull Request](#panduan-pull-request)
- [Laporan Bug & Fitur Baru](#laporan-bug--fitur-baru)

## 🤝 Code of Conduct

Semua kontributor diharapkan untuk menuruti [Code of Conduct](CODE_OF_CONDUCT.md). Dengan berpartisipasi, Anda setuju untuk menjaga lingkungan yang ramah dan inklusif.

## 🚀 Cara Berkontribusi

### 1. Fork Repository

Fork repository ini ke akun GitHub Anda, lalu clone ke mesin lokal:

```bash
git clone https://github.com/uroo-dev/nexaclin.git
cd nexaclin
```

### 2. Buat Branch Fitur

Buat branch baru dari branch `main`:

```bash
git checkout -b fitur/nama-fitur
```

Contoh penamaan branch:
- `fitur/pembayaran-partial`
- `fix/bug-antrean-duplikat`
- `refactor/dashboard-statistik`

### 3. Lakukan Perubahan

- Pastikan kode mengikuti [Laravel Best Practices](https://laravel.com/docs/13.x/structure).
- Gunakan Tailwind CSS untuk styling frontend.
- Gunakan Blade untuk view.
- Pastikan database menggunakan PostgreSQL.
- Pastikan setiap fitur utama diuji dengan PHPUnit/Pest.

### 4. Commit Perubahan

Gunakan format [Conventional Commits](https://www.conventionalcommits.org/):

```bash
git commit -m "feat: deskripsi singkat fitur"
```

Contoh:
- `feat: tambah manajemen antrean pasien`
- `fix: perbaiki validasi stok obat negatif`
- `docs: perbarui PRD rekam medis`
- `refactor: sederhanakan layanan invoice`

### 5. Push dan Buat Pull Request

```bash
git push origin fitur/nama-fitur
```

Buka Pull Request di GitHub dan jelaskan perubahan yang Anda buat.

## 🛠️ Standar Pengembangan

### Backend (Laravel 13 + PHP 8.3+)

- Menggunakan Eloquent ORM.
- Validasi menggunakan Form Request.
- Otorisasi menggunakan Policies dan Middleware.
- Proses bisnis kompleks menggunakan Service Layer.
- Proses kritis menggunakan Database Transactions.
- Hindari N+1 query, gunakan eager loading.

### Frontend (Blade + Tailwind CSS)

- View menggunakan Blade.
- Styling menggunakan Tailwind CSS.
- Ikon menggunakan Lucide Icons.
- Chart menggunakan ApexCharts.
- JavaScript untuk interaksi sederhana.

### Database (PostgreSQL)

- Menggunakan foreign key, unique constraints, dan indexing.
- Tenant isolation konsisten di semua tabel.
- Migrasi dan seeder untuk setiap entitas baru.

### Testing

- Gunakan PHPUnit atau Pest.
- Buat fitur test dan unit test.
- Cakupan minimal 80%.

## 📝 Panduan Commit

Gunakan conventional commit prefix berikut:

| Prefix | Digunakan Untuk |
|--------|-----------------|
| `feat` | Fitur baru |
| `fix` | Perbaikan bug |
| `docs` | Dokumentasi |
| `style` | Formatting, styling tanpa perubahan logika |
| `refactor` | Refactor kode tanpa perubahan fitur |
| `perf` | Optimasi performa |
| `test` | Menambah atau memperbaiki tes |
| `chore` | Tugas pemeliharaan |
| `ci` | Perubahan konfigurasi CI |

Contoh commit:
```bash
git commit -m "feat: tambah fitur booking appointment dokter"
```

## 🔀 Panduan Pull Request

1. Pastikan branch Anda sinkron dengan `main`.
2. Jalankan seluruh test sebelum mengajukan PR.
3. Isi template Pull Request dengan lengkap.
4. Sebutkan issue yang terkait (jika ada).
5. Tunggu code review dari maintainer.

Checklist sebelum PR:
- [ ] Kode sudah di-test
- [ ] Tidak ada perubahan yang breaking tanpa dokumentasi
- [ ] Dokumentasi diperbarui (jika diperlukan)
- [ ] Commit message mengikuti conventional commits

## 🐛 Laporan Bug & Fitur Baru

Gunakan issue templates yang tersedia di `.github/ISSUE_TEMPLATE/`:

- [Bug Report](https://github.com/uroo-dev/nexaclin/issues/new?template=bug_report.md)
- [Feature Request](https://github.com/uroo-dev/nexaclin/issues/new?template=feature_request.md)

## 📄 Lisensi

Dibawah lisensi [MIT](LICENSE). Dengan berkontribusi, Anda menyetujui bahwa kontribusi Anda juga dilisensikan di bawah MIT License.

---

**NEXACLIN** — "Smarter Operations. Better Healthcare."
