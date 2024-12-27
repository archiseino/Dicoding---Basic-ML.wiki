## Types of Classification
There's three types of classification
- Klasifikasi Biner
Mengelompokkan data menjadi dua kategori atau kelas, seperti "spam" dan "bukan spam."
- Klasifikasi Multikelas
Melibatkan lebih dari dua kelas. Misalnya, model harus memprediksi bahwa sebuah gambar termasuk kategori "anjing," "kucing," atau "burung."
Klasifikasi Multilabel
Sebuah data bisa dikategorikan ke lebih dari satu kelas sekaligus. Misalnya, sebuah artikel berita bisa diklasifikasikan sebagai "teknologi" dan "bisnis" sekaligus.

## Algorithm for Classification
- K-Nearest Neighbors (KNN)
KNN adalah algoritma yang mengklasifikasikan data berdasarkan kedekatannya dengan data lain yang sudah diberi label. Data baru diklasifikasikan ke dalam kelas yang paling umum di antara tetangga terdekatnya. KNN sangat sederhana, tetapi efektif, terutama ketika data memiliki pola yang jelas.

- Decision Tree
Decision Tree menggunakan struktur pohon untuk membuat keputusan klasifikasi. Setiap cabang pohon mewakili tes pada fitur tertentu dan setiap daun mewakili keputusan atau prediksi. Algoritma ini populer karena mudah diinterpretasikan dan dapat menangani data yang tidak terstruktur dengan baik.

- Random Forest
Random Forest adalah versi lanjutan dari Decision Tree yang menggunakan banyak pohon keputusan untuk meningkatkan akurasi prediksi. Algoritma ini menggabungkan hasil beberapa pohon keputusan yang dibangun dari sampel acak dataset sehingga mengurangi risiko overfitting dan memberikan hasil lebih stabil.

- Support Vector Machine (SVM)
SVM adalah algoritma yang mencoba menemukan garis atau bidang optimal yang memisahkan data ke dalam dua kelas dengan margin paling besar. Algoritma ini sangat efektif untuk data yang terpisah dengan jelas dan dapat digunakan untuk klasifikasi biner ataupun multikelas.

- Naive Bayes
Naive Bayes adalah algoritma probabilistik yang didasarkan pada Teorema Bayes. Algoritma ini mengasumsikan bahwa semua fitur dalam data independen satu sama lain meskipun pada kenyataannya hal ini jarang terjadi. Namun, asumsi sederhana ini sering kali cukup kuat untuk memberikan hasil yang baik, terutama dalam kasus klasifikasi teks.

- Logistic Regression
Meskipun namanya menyiratkan regresi, logistic regression sebenarnya adalah algoritma klasifikasi. Algoritma ini digunakan untuk memprediksi probabilitas sebuah sampel masuk pada kategori tertentu. Logistic regression sangat umum digunakan dalam kasus klasifikasi biner.

- Neural Networks
Neural networks, khususnya jaringan saraf dalam (deep neural networks), adalah algoritma yang meniru cara kerja otak manusia untuk mempelajari pola dalam data. Algoritma ini sangat kuat serta dapat digunakan untuk menangani masalah klasifikasi yang sangat kompleks, termasuk pengenalan gambar dan pengolahan bahasa alami.

## Ways to Evaluate Performance
### Confusion Matrix

Confusion matrix adalah tabel yang menunjukkan hasil prediksi model, ini memberikan pandangan rinci tentang kinerja model dalam berbagai kelas.

True Positives (TP): kasus positif yang benar-benar diprediksi sebagai positif.
True Negatives (TN): kasus negatif yang benar-benar diprediksi sebagai negatif.
False Positives (FP): kasus negatif yang diprediksi sebagai positif (kesalahan tipe I).
False Negatives (FN): kasus positif yang diprediksi sebagai negatif (kesalahan tipe II).

### Metrik Evaluasi Klasifikasi

- Akurasi
Definisi: Proporsi prediksi benar (positif dan negatif) terhadap total prediksi.
Contoh: Jika dari 100 prediksi, 90 benar, akurasi adalah 90%. Akurasi dapat menyesatkan pada data tidak seimbang.

- Precision
Definisi: Rasio prediksi positif yang benar terhadap semua prediksi positif
Contoh: Dalam deteksi penipuan, precision tinggi berarti sebagian besar transaksi yang diklasifikasikan sebagai penipuan benar-benar penipuan.

- Recall (Sensitivitas)
Definisi: Rasio prediksi positif benar terhadap semua kasus positif yang sebenarnya.
Contoh: Dalam skrining kanker, recall tinggi berarti model mendeteksi sebagian besar kasus kanker, ini mengurangi risiko terlewatnya diagnosis.

- F1-Score
Definisi: Rata-rata harmonis dari precision dan recall, ini memberikan gambaran tentang trade-off antara keduanya.
Contoh: F1-Score berguna untuk situasi dengan ketidakseimbangan kelas, ini memberikan penilaian yang lebih seimbang antara precision dan recall.



