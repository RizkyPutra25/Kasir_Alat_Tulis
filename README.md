# Sistem Kasir Toko Alat Tulis (Flowgorithm)

![Flowgorithm](https://img.shields.io/badge/Flowgorithm-v3.0-blue)
![Algorithm](https://img.shields.io/badge/Logic-Nested%20IF%20%26%20IF--ELSE-green)

Program simulasi sistem kasir sederhana berbasis flowchart menggunakan **Flowgorithm** untuk membantu proses transaksi penjualan pada toko alat tulis. Program ini mengotomatisasi perhitungan subtotal belanja, penerapan diskon bertingkat, total akhir pembayaran, serta validasi kecukupan uang dan perhitungan kembalian pelanggan.

---

## 📋 Daftar Isi
- [Fitur & Alur Kerja Program](#-fitur--alur-kerja-program)
- [Spesifikasi Teknis & Variabel](#-spesifikasi-teknis--variabel)
- [Pseudocode Program](#-pseudocode-program)
- [Skenario Pengujian (Test Cases)](#-skenario-pengujian-test-cases)
- [Cara Menjalankan Program](#-cara-menjalankan-program)
- [Uji coba via web](https://rizkyputra25.github.io/Kasir_Alat_Tulis/Aplikasi%20Kasir.html)
---

## 🚀 Fitur & Alur Kerja Program

1. **Input Data Transaksi:** Pengguna memasukkan nama barang, harga satuan barang, dan jumlah pembelian.
2. **Kalkulasi Subtotal:** Program menghitung total awal sebelum diskon menggunakan rumus:
   $$\text{Subtotal} = \text{Harga} \times \text{Jumlah}$$
3. **Penentuan Diskon Bertingkat (*Nested IF*):** Program mengevaluasi besaran subtotal untuk menentukan potongan harga secara otomatis:
   * **Subtotal $\ge$ Rp 250.000:** Diskon **15%**
   * **Subtotal $\ge$ Rp 100.000 dan $<$ Rp 250.000:** Diskon **8%**
   * **Subtotal $<$ Rp 100.000:** Diskon **0%** (Tanpa diskon)
4. **Kalkulasi Total Akhir:** Program mengurangi subtotal dengan nominal diskon yang didapat untuk menampilkan tagihan akhir.
5. **Validasi Pembayaran (*IF-ELSE*):** Pengguna memasukkan jumlah uang tunai yang dibayarkan.
   * Jika uang pembayaran mencukupi ($\ge$ total akhir), program menampilkan transaksi berhasil beserta nominal **kembalian**.
   * Jika uang pembayaran kurang ($<$ total akhir), program menampilkan peringatan bahwa pembayaran gagal beserta nominal **kekurangan uang**.

---

## ⚙️ Spesifikasi Teknis & Variabel

Program dibangun dengan memenuhi standar struktur algoritma dasar:
* **Tipe Data:** `String` (teks), `Integer` (bilangan bulat), dan `Real` (bilangan desimal/mata uang).
* **Daftar Variabel (9 Variabel):**

| Nama Variabel | Tipe Data | Keterangan |
| :--- | :--- | :--- |
| `namaBarang` | `String` | Menyimpan nama item alat tulis yang dibeli |
| `jumlahBeli` | `Integer` | Menyimpan kuantitas barang |
| `hargaBarang` | `Real` | Menyimpan harga satuan barang |
| `subtotal` | `Real` | Menyimpan hasil perkalian harga dan jumlah |
| `persenDiskon` | `Real` | Menyimpan persentase diskon dalam bentuk desimal (`0.15`, `0.08`, atau `0`) |
| `nominalDiskon` | `Real` | Menyimpan nilai rupiah potongan diskon |
| `totalBayar` | `Real` | Menyimpan total tagihan bersih setelah dikurangi diskon |
| `uangBayar` | `Real` | Menyimpan nominal uang yang diserahkan pelanggan |
| `selisihUang` | `Real` | Menyimpan nilai uang kembalian atau kekurangan pembayaran |

---

## 💻 Pseudocode Program

```text
PROGRAM Kasir_Toko_Alat_Tulis

DEKLARASI:
    namaBarang : String
    jumlahBeli : Integer
    hargaBarang, subtotal, persenDiskon, nominalDiskon, totalBayar, uangBayar, selisihUang : Real

ALGORITMA:
    // 1. Input Data Transaksi
    OUTPUT "Masukkan Nama Barang:"
    INPUT namaBarang
    OUTPUT "Masukkan Harga Barang (Rp):"
    INPUT hargaBarang
    OUTPUT "Masukkan Jumlah Pembelian:"
    INPUT jumlahBeli

    // 2. Hitung Subtotal
    subtotal <- hargaBarang * jumlahBeli

    // 3. Penentuan Diskon (Nested IF)
    IF subtotal >= 250000 THEN
        persenDiskon <- 0.15
    ELSE
        IF subtotal >= 100000 THEN
            persenDiskon <- 0.08
        ELSE
            persenDiskon <- 0
        ENDIF
    ENDIF

    nominalDiskon <- subtotal * persenDiskon
    totalBayar <- subtotal - nominalDiskon

    // 4. Tampilkan Rincian Pembayaran
    OUTPUT "--- RINCIAN PEMBAYARAN ---"
    OUTPUT "Nama Barang: ", namaBarang
    OUTPUT "Subtotal: Rp ", subtotal
    OUTPUT "Diskon: Rp ", nominalDiskon
    OUTPUT "Total Pembayaran: Rp ", totalBayar

    // 5. Input Uang dan Cek Pembayaran (IF-ELSE)
    OUTPUT "Masukkan Jumlah Uang Dibayarkan (Rp):"
    INPUT uangBayar

    IF uangBayar >= totalBayar THEN
        selisihUang <- uangBayar - totalBayar
        OUTPUT "Transaksi Berhasil. Kembalian: Rp ", selisihUang
    ELSE
        selisihUang <- totalBayar - uangBayar
        OUTPUT "Uang Pelanggan Kurang Sebesar: Rp ", selisihUang
    ENDIF

SELESAI
```

---

## 🧪 Skenario Pengujian (Test Cases)

Program telah diuji menggunakan 3 skenario transaksi yang berbeda untuk memastikan seluruh cabang logika berjalan tanpa kesalahan:

| Skenario | Nama Barang | Harga Satuan | Jumlah | Uang Bayar | Hasil Output Program |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1 (Normal / Uang Pas)** | Buku Tulis Campus | Rp 15.000 | 4 | Rp 60.000 | Subtotal: Rp 60.000 \| Diskon: Rp 0 \| Total: Rp 60.000 \| **Kembalian: Rp 0** |
| **2 (Diskon 8% & Kembalian)** | Paket Spidol Warna | Rp 40.000 | 3 | Rp 150.000 | Subtotal: Rp 120.000 \| Diskon: Rp 9.600 \| Total: Rp 110.400 \| **Kembalian: Rp 39.600** |
| **3 (Diskon 15% & Uang Kurang)** | Kertas A4 1 Rim | Rp 55.000 | 5 | Rp 200.000 | Subtotal: Rp 275.000 \| Diskon: Rp 41.250 \| Total: Rp 233.750 \| **Uang Kurang: Rp 33.750** |

---

## 🛠️ Cara Menjalankan Program

1. Unduh atau *clone* repositori ini ke komputer lokal Anda.
2. Pastikan aplikasi **Flowgorithm** sudah terpasang di perangkat Anda.
3. Buka file `Kasir_Alat_Tulis.fprg` melalui menu **File > Open**.
4. Klik ikon **Run** (tombol Play berwarna hijau) atau tekan tombol `F5` pada keyboard.
5. Masukkan data input sesuai petunjuk yang muncul pada jendela konsol.
  ## NOTE FILE HTML UNTUK MENCOBA VIA WEB JANGAN DI SATUKAN KE Flowgorithm ##
