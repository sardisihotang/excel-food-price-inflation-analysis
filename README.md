# Analisis Harga Sembako dan Risiko Inflasi 2026 (Excel)

## Tentang project ini

Project ini saya buat sebagai latihan belajar analisis data menggunakan Microsoft Excel. Saya mencoba memahami data harga sembako, melihat perubahan harga, membandingkan kondisi antar komoditas dan wilayah, lalu menyusun dashboard dan beberapa insight sederhana.

Dalam pengerjaannya saya menggunakan bantuan AI Claude. Bahkan, sebagian besar proses pembuatan workbook, rumus, dashboard, dan penjelasan dibantu AI melalui prompt yang saya susun. Saya tertarik melihat bagaimana AI bisa membantu menghasilkan analisis yang cukup detail hanya dari instruksi yang tepat.

Project ini saya bagikan sebagai **portfolio belajar**, bukan sebagai hasil analisis profesional atau laporan resmi pemerintah. Saya masih dalam tahap belajar dan ingin terus memahami rumus serta hasil yang ditampilkan.

## File dalam repository

- `Analisis_Harga_Sembako_Inflasi_2026.xlsx` — workbook Excel berisi data, tabel referensi, perhitungan, dashboard, serta insight.

Repository ini sengaja hanya berisi file Excel dan README, sesuai tujuan project sebagai latihan analisis menggunakan Excel.

## Isi workbook

Workbook ini memiliki beberapa sheet yang saling terhubung:

1. **Dataset_Mentah** — data awal yang digunakan untuk analisis.
2. **Tujuan_dan_Metodologi** — penjelasan tujuan dan pendekatan analisis.
3. **Data_Clean_dan_Helper** — data yang sudah disiapkan dan beberapa kolom tambahan untuk membantu analisis.
4. **Tabel_Referensi_VLOOKUP** — tabel referensi untuk pemetaan wilayah, tier risiko, penyebab, intervensi, kelompok jarak, dan bulan.
5. **Perhitungan_dan_Rumus** — ringkasan perhitungan menggunakan formula Excel seperti COUNTIFS, SUMIFS, AVERAGEIFS, MINIFS, MAXIFS, dan RANK.
6. **Dashboard_Interaktif** — dashboard dengan pilihan filter komoditas dan wilayah, KPI, serta visualisasi.
7. **Insight_dan_Rekomendasi** — temuan utama, rekomendasi praktis, dan ide analisis lanjutan.

## Hal yang saya pelajari

Dalam project ini saya mencoba mempelajari beberapa hal menggunakan Excel, antara lain:

- Memahami dan menyiapkan data sebelum dianalisis.
- Menggunakan VLOOKUP untuk mengambil informasi dari tabel referensi.
- Membuat kolom helper untuk mempermudah pengelompokan data.
- Menggunakan formula untuk menghitung jumlah data, rata-rata, nilai minimum dan maksimum, serta indikator risiko.
- Membuat ringkasan data berdasarkan komoditas, wilayah, bulan, dan kategori lainnya.
- Membuat dashboard yang bisa berubah saat filter komoditas atau wilayah dipilih.
- Menyusun insight dari hasil perhitungan, bukan hanya menampilkan angka dan grafik.

## Ringkasan temuan dari workbook

Berdasarkan angka yang ditampilkan pada workbook saat ini:

### 1. Cabai dan bawang memiliki perubahan harga rata-rata bulanan yang tinggi

Empat komoditas dengan volatilitas MoM rata-rata tertinggi adalah:

- Bawang putih honan: sekitar 19,0%
- Bawang merah: sekitar 18,2%
- Cabai merah keriting: sekitar 17,5%
- Cabai rawit merah: sekitar 17,4%

Sementara itu, beras medium sekitar 1,9% dan Minyakita sekitar -2,0%. Ini menunjukkan bahwa perubahan harga pada data cabai dan bawang lebih besar dibanding beberapa komoditas lain.

### 2. Maret dan April terlihat sebagai periode dengan lonjakan lebih tinggi

Volatilitas rata-rata yang tercantum pada workbook sekitar 13,8% pada Maret dan 13,3% pada April. Pada bulan lain nilainya umumnya berada di kisaran 9–10,8%.

Workbook mengaitkan periode ini dengan Ramadan dan Lebaran, tetapi hubungan waktu tersebut belum membuktikan bahwa Ramadan atau Lebaran menjadi satu-satunya penyebab perubahan harga.

### 3. Ongkos angkut cukup besar di wilayah yang jauh dari sentra produksi

Pada ringkasan wilayah, Maluku & Papua memiliki jarak rata-rata ke sentra sekitar 319 km dan porsi ongkos angkut rata-rata sekitar 35,3%. Sebagai perbandingan, wilayah Jawa sekitar 2,7%.

Temuan ini memberi gambaran bahwa biaya logistik bisa menjadi bagian penting dari harga di wilayah yang jaraknya jauh.

### 4. Volatilitas berbeda berdasarkan tipe pasar

Workbook menunjukkan volatilitas MoM rata-rata sekitar:

- Ritel modern: 18,2%
- Kios: 14,0%
- Pasar tradisional: 9,9%
- Pasar induk: 5,1%

Perbedaan ini menarik untuk dipelajari lebih lanjut. Namun, dari data ini saja belum bisa dipastikan penyebabnya.

### 5. Data intervensi perlu dibaca dengan hati-hati

Pada workbook, kasus Pangan Murah Serentak memiliki volatilitas rata-rata yang tinggi. Hal ini tidak otomatis berarti programnya gagal, karena program bisa saja dilakukan ketika harga sudah naik atau kondisi pasokan sedang bermasalah.

Saya belajar bahwa saat membandingkan data, penting untuk memperhatikan konteks dan tidak langsung menyimpulkan sebab-akibat.

## Catatan dan batasan

- Saya belum memverifikasi dataset ini dengan sumber data resmi seperti BPS atau PIHPS.
- Karena sumber dan metode pengumpulan data tidak dijelaskan secara lengkap, angka pada workbook sebaiknya diperlakukan sebagai bahan latihan, bukan statistik resmi kondisi harga sembako Indonesia.
- Oktober 2026 pada workbook tercatat belum penuh sampai tanggal 19, sehingga tidak sepenuhnya sebanding dengan bulan lainnya.
- Insight dan rekomendasi dibuat berdasarkan angka yang tersedia di workbook dan masih perlu diuji dengan data tambahan.
- Dashboard dan perhitungan dibuat dengan bantuan AI Claude. Saya membagikan project ini secara terbuka sebagai bagian dari proses belajar menggunakan Excel dan AI.

## Kesimpulan

Dari project ini saya belajar bahwa Excel bukan hanya untuk memasukkan data atau membuat tabel. Dengan beberapa sheet, formula, tabel referensi, dan dashboard, Excel juga bisa digunakan untuk eksplorasi data dan menyampaikan temuan.

Saya juga belajar bahwa membuat prompt yang jelas dapat membantu AI menghasilkan pekerjaan yang lebih terstruktur. Ke depannya, saya ingin lebih memahami rumus dan logika analisisnya agar tidak hanya bergantung pada hasil AI, tetapi juga bisa memeriksa dan menjelaskan hasilnya sendiri.
