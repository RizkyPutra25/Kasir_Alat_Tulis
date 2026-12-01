Sistem Kasir Toko Alat Tulis (Flowgorithm)

Program simulasi sistem kasir sederhana berbasis flowchart menggunakan Flowgorithm untuk membantu proses transaksi penjualan pada toko alat tulis. Program ini mengotomatisasi perhitungan subtotal belanja, penerapan diskon bertingkat, total akhir pembayaran, serta validasi kecukupan uang dan perhitungan kembalian pelanggan.

📋 Daftar Isi

Fitur & Alur Kerja Program

Spesifikasi Teknis & Variabel

Pseudocode Program

Skenario Pengujian (Test Cases)

Cara Menjalankan Program

🚀 Fitur & Alur Kerja Program

Input Data Transaksi: Pengguna memasukkan nama barang, harga satuan barang, dan jumlah pembelian.

Kalkulasi Subtotal: Program menghitung total awal sebelum diskon menggunakan rumus:


$$\text{Subtotal} = \text{Harga} \times \text{Jumlah}$$

Penentuan Diskon Bertingkat (Nested IF): Program mengevaluasi besaran subtotal untuk menentukan potongan harga secara otomatis:

Subtotal $\ge$ Rp 250.000: Diskon 15%

Subtotal $\ge$ Rp 100.000 dan $<$ Rp 250.000: Diskon 8%

Subtotal $<$ Rp 100.000: Diskon 0% (Tanpa diskon)

Kalkulasi Total Akhir: Program mengurangi subtotal dengan nominal diskon yang didapat untuk menampilkan tagihan akhir.

Validasi Pembayaran (IF-ELSE): Pengguna memasukkan jumlah uang tunai yang dibayarkan.

Jika uang pembayaran mencukupi ($\ge$ total akhir), program menampilkan transaksi berhasil beserta nominal kembalian.

Jika uang pembayaran kurang ($<$ total akhir), program menampilkan peringatan bahwa pembayaran gagal beserta nominal kekurangan uang.

⚙️ Spesifikasi Teknis & Variabel

Program dibangun dengan memenuhi standar struktur algoritma dasar:

Tipe Data: String (teks), Integer (bilangan bulat), dan Real (bilangan desimal/mata uang).

Daftar Variabel (9 Variabel):

Nama Variabel

Tipe Data

Keterangan

namaBarang

String

Menyimpan nama item alat tulis yang dibeli

jumlahBeli

Integer

Menyimpan kuantitas barang

hargaBarang

Real

Menyimpan harga satuan barang

subtotal

Real

Menyimpan hasil perkalian harga dan jumlah

persenDiskon

Real

Menyimpan persentase diskon dalam bentuk desimal (0.15, 0.08, atau 0)

nominalDiskon

Real

Menyimpan nilai rupiah potongan diskon

totalBayar

Real

Menyimpan total tagihan bersih setelah dikurangi diskon

uangBayar

Real

Menyimpan nominal uang yang diserahkan pelanggan

selisihUang

Real

Menyimpan nilai uang kembalian atau kekurangan pembayaran

💻 Pseudocode Program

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
