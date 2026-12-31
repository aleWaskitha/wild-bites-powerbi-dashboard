# wild-bites-powerbi-dashboard

## Ringkasan Proyek
Dashboard interaktif Power BI dua halaman (**Sales & Discount** dan **Segment Profitability**)
untuk mengevaluasi performa penjualan, dampak diskon, serta profitabilitas segmen pelanggan
dan produk pada periode **Januari 2023 – Desember 2024**.

*Catatan: Nama **Wild Bites** merupakan konsep branding fiktif menggunakan dataset retail latihan.*

![Sales & Discount](Images/Page1.jpg)
![Segment Profitability](Images/Page2.jpg)

## Data Modeling & Teknis
- **ETL & Data Prep:** Power Query (promosi header, penyesuaian tipe data, pembersihan data).
- **Arsitektur:** Star Schema (tabel fakta `sales` berelasi ke dimensi `stores`, `customers`, `products`, dan `calendar`).
- **DAX & Fitur Utama:** Effective Discount %, Profit Margin %, Loyalty Revenue Share %, MoM/YoY,
  Avg Profit per Store, Profit Per Unit, custom sorting (`Discount Tier Order` & `YearMonth Sort`),
  *drill-down* hierarki lokasi, serta navigasi tab interaktif.

## Key Metrics & Business Insights (Periode 2023–2024)
- **Skala Bisnis:** Mencapai **25.49M** Total Revenue dan **10.19M** Total Profit
  dengan **Profit Margin 40.00%** dari sekitar **1M** transaksi dan **50K** pelanggan aktif.
- **Efektivitas Diskon:** Volume unit terjual tertinggi justru berasal dari transaksi
  **Tanpa Diskon (0%)** (**1.88M** unit), melampaui diskon sedang **11%–20%** (**0.75M**)
  dan kecil **1%–10%** (**0.37M**), dengan rata-rata diskon efektif **5.62%**.
- **Stabilitas Margin:** Profit Margin sangat merata di kisaran **39.97% – 40.02%**
  lintas tingkat diskon, merek cokelat, gender, status member, dan kadar kakao (`50%–90%`).
- **Keseimbangan Segmen:** Kontribusi revenue nyaris seimbang antara pelanggan member vs non-member
  (**50.1%** Loyalty Revenue Share) dan pria vs wanita (**12.9M** vs **12.6M**), dengan rata-rata
  profit per toko antar kota stabil di kisaran **101.28K – 102.46K**.
