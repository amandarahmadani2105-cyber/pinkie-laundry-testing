# METRIK PENGUJIAN WEBSITE PINKIE LAUNDRY

## 1. Deskripsi

Metrik pengujian digunakan untuk mengukur hasil pengujian website Pinkie Laundry, seperti jumlah pengujian yang berhasil, pengujian yang gagal, dan defect yang berhasil diperbaiki.

## 2. Data Hasil Pengujian

Berdasarkan hasil pengujian website Pinkie Laundry, diperoleh data berikut:

| Keterangan | Jumlah |
|---|---:|
| Total test case | 10 |
| Pengujian berhasil (PASS) | 10 |
| Pengujian gagal (FAIL) | 0 |
| Defect ditemukan | 1 |
| Defect diperbaiki | 1 |

## 3. Perhitungan Metrik

### 3.1 Pass Rate (Persentase Keberhasilan)

Pass Rate digunakan untuk mengetahui persentase test case yang berhasil dijalankan sesuai hasil yang diharapkan.

**Rumus:**

Pass Rate = (Jumlah PASS ÷ Total Test Case) × 100%

**Perhitungan:**

= (10 ÷ 10) × 100%

= **100%**

Artinya, seluruh test case yang diuji mendapatkan hasil PASS.

### 3.2 Fail Rate (Persentase Kegagalan)

Fail Rate digunakan untuk mengetahui persentase test case yang tidak berhasil sesuai hasil yang diharapkan.

**Rumus:**

Fail Rate = (Jumlah FAIL ÷ Total Test Case) × 100%

**Perhitungan:**

= (0 ÷ 10) × 100%

= **0%**

Artinya, tidak terdapat test case dengan status FAIL pada hasil pengujian akhir.

### 3.3 Defect Fix Rate (Persentase Perbaikan Bug)

Defect Fix Rate digunakan untuk mengetahui persentase defect yang sudah berhasil diperbaiki dibandingkan seluruh defect yang ditemukan.

**Rumus:**

Defect Fix Rate = (Defect Diperbaiki ÷ Total Defect Ditemukan) × 100%

**Perhitungan:**

= (1 ÷ 1) × 100%

= **100%**

Artinya, satu defect yang ditemukan, yaitu BUG-001 pada validasi berat minimal cucian, sudah diperbaiki.

## 4. Ringkasan Hasil Metrik

| Metrik | Hasil |
|---|---:|
| Pass Rate | 100% |
| Fail Rate | 0% |
| Defect Fix Rate | 100% |

## 5. Kesimpulan

Berdasarkan hasil perhitungan, seluruh 10 test case memperoleh status PASS pada pengujian akhir. Selama proses pengujian ditemukan satu defect pada fitur Tambah Pesanan, yaitu sistem menerima berat cucian 0 kg. Defect tersebut telah diperbaiki dan diuji ulang.

Hasil ini menunjukkan bahwa seluruh test case yang dilaporkan berhasil dan defect yang ditemukan telah diperbaiki. Namun, hasil tersebut hanya menggambarkan pengujian yang telah dilakukan, bukan berarti seluruh aspek kualitas dan keamanan website sudah terjamin.

## 6. Catatan

Data metrik ini harus sesuai dengan hasil pengujian pada folder `02-test-case`, bukti pada folder `03-evidence`, dan dokumentasi defect pada folder `04-defect-log`.
