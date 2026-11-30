# DEFECT LOG WEBSITE PINKIE LAUNDRY

## 1. Deskripsi

Defect Log merupakan dokumentasi kesalahan atau masalah yang ditemukan selama proses pengujian website Pinkie Laundry. Dokumen ini mencatat identitas defect, penyebab masalah, proses perbaikan, dan hasil pengujian ulang setelah perbaikan dilakukan.

## 2. Daftar Defect

| ID Defect | Nama Defect | Fitur | Keparahan | Status |
|---|---|---|---|---|
| BUG-001 | Kesalahan Validasi Berat Minimal Cucian | Tambah Pesanan | Medium | FIXED |

## 3. Detail Defect

### BUG-001 – Kesalahan Validasi Berat Minimal Cucian

**a. Deskripsi Masalah**

Ditemukan kesalahan pada fitur Tambah Pesanan. Sistem masih menerima pesanan dengan berat cucian 0 kg, padahal berat minimal yang ditentukan adalah 0,1 kg. Hal ini menyebabkan pengguna dapat menyimpan pesanan dengan berat yang tidak sesuai ketentuan.

**b. Langkah Menemukan Defect**

1. Pengguna masuk ke website Pinkie Laundry.
2. Membuka halaman Tambah Pesanan.
3. Mengisi data pesanan dengan berat cucian 0 kg.
4. Menekan tombol untuk menyimpan pesanan.
5. Sistem ternyata masih menerima dan menyimpan pesanan tersebut.

**c. Hasil Aktual Sebelum Perbaikan**

Sistem menerima input berat 0 kg dan pesanan berhasil disimpan. Padahal, seharusnya sistem menolak berat di bawah 0,1 kg.

**d. Penyebab dan Pihak yang Bertanggung Jawab**

Kesalahan berasal dari proses pengembangan website, yaitu penulisan kondisi validasi oleh pengembang. Kondisi awal hanya menolak berat di bawah 0 kg sehingga input 0 kg masih diterima sistem.

**e. Kode Sebelum Perbaikan**

```php
if ($weight < 0 || $weight > 1000) {
    $errors[] = 'Berat cucian tidak valid.';
}
```

**f. Proses Perbaikan**

Kondisi validasi diperbaiki agar sistem dapat menolak berat di bawah 0,1 kg, menerima berat minimal 0,1 kg, dan menolak berat di atas 1.000 kg.

**Kode Sesudah Perbaikan**

```php
if (!is_finite($weight)) {
    $errors[] = 'Berat cucian tidak valid.';
} elseif ($weight < 0.1) {
    $errors[] = 'Berat cucian minimal 0,1 kg.';
} elseif ($weight > 1000) {
    $errors[] = 'Berat cucian maksimal 1.000 kg.';
}
```

**g. Hasil Pengujian Ulang**

Setelah kode diperbaiki, dilakukan pengujian ulang untuk memastikan validasi berat cucian sudah berjalan sesuai ketentuan.

| Input Berat | Hasil yang Diharapkan | Hasil Aktual | Status |
|---|---|---|---|
| 0 kg | Ditolak | Ditolak | PASS |
| 0,1 kg | Diterima | Diterima | PASS |

**h. Status Perbaikan**

Defect BUG-001 dinyatakan FIXED karena hasil pengujian ulang menunjukkan bahwa sistem sudah menolak berat 0 kg dan menerima berat minimal 0,1 kg.

## 4. Dokumentasi Bukti Pengujian

Bukti pengujian disimpan pada folder `03-evidence` di repository GitHub.

| ID Bukti | Dokumentasi |
|---|---|
| EV-001 | Tampilan kode sebelum perbaikan |
| EV-002 | Tampilan website saat input 0 kg sebelum perbaikan |
| EV-003 | Tampilan kode setelah perbaikan |
| EV-004 | Tampilan website saat pengujian ulang setelah perbaikan |

## 5. Kesimpulan

Berdasarkan hasil pengujian, ditemukan satu defect pada fitur Tambah Pesanan, yaitu sistem menerima berat cucian 0 kg. Kesalahan tersebut disebabkan oleh kondisi validasi yang belum sesuai dengan ketentuan berat minimal.

Setelah dilakukan perbaikan dan pengujian ulang, sistem sudah dapat menolak berat 0 kg dan menerima berat 0,1 kg. Dengan demikian, BUG-001 dinyatakan berhasil diperbaiki dengan status FIXED.
