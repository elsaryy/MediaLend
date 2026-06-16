# MediaLend Backend

REST API untuk sistem manajemen peminjaman alat multimedia kampus berbasis web (MediaLend).

## Tim Pengembang

* Sri Wahyuningsih A
* Elsa Febriyanti

## Teknologi yang Digunakan

* Node.js
* Express.js
* Sequelize ORM
* MySQL
* JSON Web Token (JWT)
* Helmet.js
* Express Rate Limit
* Express Validator

## Fitur

### Autentikasi

* Login Mahasiswa
* Login Admin

### Manajemen Data

* CRUD Alat Multimedia
* CRUD Mahasiswa

### Peminjaman

* Pengajuan Peminjaman Alat
* Monitoring Status Peminjaman

## Pengujian

Jenis pengujian yang diterapkan pada sistem:

* Unit Testing
* Regression Testing
* Security Testing
* Performance Testing (k6)

### Tools Pengujian

* Jest
* Supertest
* GitHub Actions

## Instalasi

### Clone Repository

```bash
git clone https://github.com/username/medialend-backend.git
cd medialend-backend
```

### Install Dependency

```bash
npm install
```

### Menjalankan Server

```bash
npm start
```

### Menjalankan Pengujian

```bash
npm test
```

### Menjalankan Code Coverage

```bash
npm test -- --coverage
```

## Hasil Pengujian

| Keterangan         | Hasil |
| ------------------ | ----- |
| Test Suites        | 5     |
| Test Cases         | 32    |
| Test Berhasil      | 32    |
| Statement Coverage | 81%   |
| Line Coverage      | 81%   |

## Regression Testing

Regression testing dilakukan untuk memastikan bahwa perubahan kode tidak merusak fitur yang telah berjalan sebelumnya.

### Skenario Pengujian

1. Menjalankan seluruh test dan memastikan semua test PASS.
2. Menyisipkan bug pada fungsi `create` di `alatController.js`.
3. Menjalankan kembali seluruh test hingga terjadi FAIL.
4. Mengembalikan kode ke kondisi semula.
5. Menjalankan kembali seluruh test hingga seluruh test PASS.

Hasil pengujian menunjukkan bahwa test suite berhasil mendeteksi perubahan kode yang menyebabkan kerusakan fungsi aplikasi.

## Continuous Integration

Proyek menggunakan GitHub Actions untuk menjalankan pengujian otomatis setiap kali terdapat perubahan kode pada repository.

### Workflow

* Install dependency
* Menjalankan seluruh test otomatis
* Memastikan tidak terjadi regression sebelum kode digabungkan ke branch utama

## Mata Kuliah

Pengujian dan Penjaminan Kualitas Perangkat Lunak (Software Quality Assurance - SQA)

## Lisensi

Digunakan untuk keperluan akademik dan pembelajaran.
