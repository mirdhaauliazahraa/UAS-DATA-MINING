# 🛍️ UAS Data Mining: Analisis Pelanggan Online Retail II

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1LJKJkFUZpyHKp1XVqWzElgFTJ3-gckh2)

Analisis data transaksi toko online (UCI Online Retail II): prediksi churn pelanggan, segmentasi K-Means (RFM), dan association rule mining (FP-Growth).

- 👤 **Nama:** [isi nama lengkap]
- 🆔 **NPM:** 2408107010115
- 📚 **Mata kuliah:** Data Mining
- 🔗 **Notebook (sudah dijalankan):** [Google Colab](https://colab.research.google.com/drive/1LJKJkFUZpyHKp1XVqWzElgFTJ3-gckh2)

## 📦 Dataset

[Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii) (UCI), transaksi Des 2009 sampai Des 2011. Tidak disertakan di repo, notebook mengunduhnya otomatis.

## 📓 Ringkasan Notebook

1. **Load & pembersihan data:** 1.067.371 baris mentah menjadi 776.577 baris (5.852 pelanggan) setelah hapus duplikat, Customer ID kosong, invoice pembatalan, kode non-produk, dan Quantity/Price <= 0.
2. **EDA:** tren penjualan bulanan, negara teratas, produk terlaris.
3. **Prediksi churn (supervised):** Logistic Regression dan Random Forest (GridSearchCV, 5-fold CV), dibandingkan dengan baseline, plus validasi out-of-time.
4. **K-Means (unsupervised):** segmentasi pelanggan berdasarkan RFM.
5. **FP-Growth (unsupervised):** aturan asosiasi antarproduk pada transaksi United Kingdom.

## 📊 Hasil

**🔮 Prediksi churn** (5.256 pelanggan, cut-off 11 Sep 2011, window 90 hari, 56,4% churn):

| Model | Accuracy | F1 | ROC-AUC |
|---|---|---|---|
| Baseline: kelas mayoritas | 0,565 | 0,722 | 0,500 |
| Baseline: LR recency saja | 0,710 | 0,760 | 0,762 |
| Logistic Regression | 0,715 | 0,741 | 0,799 |
| Random Forest | 0,720 | 0,746 | 0,800 |

Pada validasi out-of-time, ROC-AUC kedua model tetap sekitar 0,80.

**👥 K-Means:** pelanggan dibagi menjadi 4 segmen RFM (k = 4 dipilih, sedangkan silhouette tertinggi ada di k = 2).

**🛒 Association rules:** 139 aturan (min_support 0,02, lift >= 1,5, confidence >= 0,3). Contoh: pembeli *Charlotte Bag Pink Polkadot* cenderung juga membeli *Red Retrospot Charlotte Bag* (lift sekitar 13).

## 🛠️ Teknologi

Python, pandas, NumPy, scikit-learn, matplotlib, seaborn, mlxtend, openpyxl.
