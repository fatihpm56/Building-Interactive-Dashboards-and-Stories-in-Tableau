# Building Interactive Dashboards and Stories in Tableau

Dashboard interaktif dan story di Tableau untuk menganalisis performa penjualan **Olist**, marketplace e-commerce asal Brasil.

**Penulis:** Fatih Putra Maulana

**[Lihat dashboard dan story di Tableau Public](https://public.tableau.com/views/OlistE-CommercePerformanceDashboard_17844217528980/OlistBusinessPerformanceInsights?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)**

![Dashboard](images/1-dashboard.png)

## Story

### Distribusi per negara bagian
Peta ini diwarnai berdasarkan payment value. São Paulo (SP) menyumbang sekitar 37%, disusul Rio de Janeiro (RJ) dan Minas Gerais (MG).

![Distribusi per negara bagian](images/2-revenue-by-state.png)

### Tren bulanan
Nilai penjualan dan jumlah pesanan naik sepanjang 2017, dengan puncak pesanan pada November 2017, lalu berfluktuasi pada 2018. Penurunan di akhir periode kemungkinan karena data bulan tersebut belum lengkap.

![Tren bulanan](images/3-monthly-trend.png)

### 10 kategori teratas berdasarkan revenue
`beleza_saude` dan `relogios_presentes` berada di posisi teratas.

![Top 10 revenue](images/4-top10-revenue.png)

### 10 kategori teratas berdasarkan jumlah pesanan
`cama_mesa_banho`, `beleza_saude`, dan `esporte_lazer` memiliki pesanan terbanyak.

![Top 10 jumlah pesanan](images/5-top10-qty.png)

## Isi project

| File | Keterangan |
|---|---|
| [Olist_E-Commerce_Performance_Dashboard.twbx](Olist_E-Commerce_Performance_Dashboard.twbx) | Packaged workbook Tableau (dashboard dan story) |
| [data/Olist_Dataset.xlsx](data/Olist_Dataset.xlsx) | Dataset: orders, payments, customers, sellers |
| [Reflection_Questions.pdf](Reflection_Questions.pdf) | Jawaban reflection questions |

## Catatan data

Harga dan ongkos kirim berulang pada pesanan dengan lebih dari satu baris pembayaran, sehingga grafik berbasis `price` di dashboard terhitung lebih tinggi:

- Total Revenue: sekitar 12,43 juta (tampil 13,00 juta).
- Total Freight Value: sekitar 1,99 juta (tampil 2,09 juta).
- Revenue per kategori: `esporte_lazer` seharusnya di atas `cama_mesa_banho`, dan `brinquedos` (bukan `ferramentas_jardim`) berada di peringkat ke-10.

## Cara membuka

Unduh file `.twbx`, lalu buka dengan Tableau Desktop atau Tableau Public.

## Sumber data

[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce), lisensi CC BY-NC-SA 4.0. File di repo ini sudah disusun ulang dari versi asli.
