# 🛒 Olist Brazilian E-Commerce: Data Analysis & Executive Dashboard

<img src="assets/E-Commerce%20(1)_page-0001.jpg" width="400">

## 📌 Project Overview
Proyek ini bertujuan untuk menganalisis kinerja bisnis, efisiensi logistik, dan tingkat kepuasan pelanggan dari **Olist**, sebuah platform e-commerce terbesar di Brasil. Analisis ini divisualisasikan dalam bentuk *dashboard* interaktif menggunakan Looker Studio yang ditujukan untuk pengambilan keputusan level eksekutif (C-Level).

**Link to Interactive Dashboard:** [Klik di sini untuk membuka Looker Studio](https://datastudio.google.com/s/gpyaVY5IbTM)

## 🛠️ Tools & Technologies Used
*   **Data Visualization & BI:** Looker Studio (Google Data Studio)
*   **Data Preparation/Cleaning:** SQL, Python
*   **Dataset:** Olist E-Commerce Public Dataset (Kaggle)

## 📊 Dashboard Previews & Key Insights

### 1. Executive Summary & Sales Performance
<img src="assets/E-Commerce%20(1)_page-0002.jpg" width="400">

*   **Insight:** Total *revenue* (harga + ongkir) dari 96.478 pesanan terkirim adalah R$ 15,42 juta. Penjualan tumbuh sepanjang 2017, memuncak pada November 2017 (R$ 1,15 juta), lalu stabil di kisaran R$ 1 juta per bulan selama 2018.
*   **Top Categories:** `health_beauty` (R$ 1,41 juta), `watches_gifts` (R$ 1,26 juta), dan `bed_bath_table` (R$ 1,23 juta) adalah penyumbang terbesar. Penjualan tersebar luas: kategori teratas pun hanya 9,2% dari total.
*   **Geographical Gap:** São Paulo menyumbang 37,4% *revenue*. Bersama Rio de Janeiro dan Minas Gerais porsinya mencapai 62,5%, sehingga wilayah Utara dan Barat Brasil masih kecil kontribusinya.

### 2. Logistics & Delivery Efficiency
<img src="assets/E-Commerce%20(1)_page-0004.jpg" width="400">

*   **Insight:** Rata-rata waktu pengiriman adalah 12,5 hari. Angkanya sempat naik ke sekitar 17 hari pada Februari 2018, lalu turun menjadi sekitar 8 hari pada Agustus 2018.
*   **Performance:** Hanya 6,8% pesanan yang tiba melewati tanggal estimasi. Tingkat keterlambatan tertinggi ada di wilayah Timur Laut: AL (21,4%), MA (17,4%), dan SE (15,2%).

### 3. Customer Satisfaction
<img src="assets/E-Commerce%20(1)_page-0005.jpg" width="400">

*   **Insight:** Mayoritas pelanggan puas: 59% ulasan bernilai Bintang 5 dan 20% Bintang 4. Sekitar 10% memberi Bintang 1.
*   **Actionable Recommendation:** Di antara kategori dengan minimal 100 pesanan, rating terendah ada pada `office_furniture` (3,52), `fixed_telephony` (3,76), dan `fashion_male_clothing` (3,76). `bed_bath_table` (3,92) juga perlu diprioritaskan karena volumenya besar, lebih dari 9.000 pesanan.

## 🚀 Conclusions & Recommendations
1.  **Ekspansi Wilayah:** Lakukan riset kelayakan pusat distribusi (*fulfillment center*) di luar São Paulo, dimulai dari wilayah Timur Laut yang tingkat keterlambatannya paling tinggi.
2.  **Audit Kualitas:** Terapkan evaluasi berkala kepada mitra penjual (*seller*) di kategori dengan rating rendah, terutama `office_furniture` dan `bed_bath_table`.

## 🧪 Data Quality Notes
*   Satu baris data mewakili satu item dalam pesanan berstatus `delivered` (110.197 item).
*   Pembayaran dan ulasan diringkas menjadi satu baris per pesanan sebelum digabung, supaya pesanan dengan beberapa pembayaran tidak terhitung dobel.
*   1,3% *revenue* berasal dari produk tanpa kategori di dataset asli dan diberi label `unknown`.

---
*Created by Dian Nova Harial Putra - 2026* | *Let's connect on [LinkedIn](https://www.linkedin.com/in/nova-putra/)!*
