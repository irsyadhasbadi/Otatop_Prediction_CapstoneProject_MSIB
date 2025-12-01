# Otatop_Prediction_CapstoneProject_MSIB
Proyek ini bertujuan merevolusi industri manufaktur Potato Chips dengan mengimplementasikan sistem deteksi kualitas kentang berbasis computer vision dan AI. Sistem ini akan menganalisis citra kentang untuk menilai kualitas dan menyortir bahan, menggantikan penilaian subjektif, sehingga meningkatkan konsistensi, efisiensi, dan kepuasan konsumen.

Pada tahap awal, proyek ini menggunakan modeling berbasis Keras dengan arsitektur ResNet-50 untuk memprediksi penyakit pada kentang tanpa pemrosesan citra tambahan.

Selanjutnya, proyek dikembangkan dengan pendekatan lebih canggih menggunakan algoritma K-Nearest Neighbor (KNN) yang dilengkapi pemrosesan citra. Ekstraksi fitur dilakukan dengan:

Warna (HSV): Menangkap indikasi kesehatan tanaman melalui perubahan warna.

Tekstur (Local Binary Pattern / LBP): Mendeteksi pola permukaan yang berubah akibat penyakit.

Dengan kombinasi fitur warna dan tekstur ini, sistem KNN mampu mengklasifikasikan kentang lebih akurat, meningkatkan efektivitas deteksi penyakit sekaligus menjaga kualitas bahan baku untuk produksi.
