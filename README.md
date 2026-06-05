# Image Classification Project

## Deskripsi
Proyek ini bertujuan untuk melakukan klasifikasi gambar menggunakan **Convolutional Neural Network (CNN)**. Dataset yang digunakan adalah **Animals-10** dari Kaggle, yang berisi 10 kelas hewan. Model dilatih dan diuji dengan menggunakan dataset ini untuk mengklasifikasikan gambar berdasarkan kelas yang diberikan.

## Struktur Proyek
Proyek ini memiliki struktur direktori sebagai berikut:

```
submission/
├───tfjs_model/
│   ├───group1-shard1of1.bin
│   └───model.json
├───tflite/
│   ├───model.tflite
│   └───label.txt
├───saved_model/
│   ├───saved_model.pb
│   └───variables/
├───notebook.ipynb
├───README.md
└───requirements.txt
```

-  - Model yang disimpan dalam format TensorFlow SavedModel.
-  - Model yang dikonversi ke format TFLite, siap digunakan di perangkat mobile.
-  - Model yang dikonversi ke format TensorFlow.js, siap digunakan di aplikasi berbasis web.
-  - Jupyter notebook yang berisi langkah-langkah untuk pelatihan, evaluasi, dan konversi model.
-  - Dokumentasi proyek ini.
-  - Daftar dependensi Python yang diperlukan untuk menjalankan proyek ini.

## Langkah-langkah Penggunaan

### 1. Persyaratan
Untuk menjalankan proyek ini, pastikan Anda memiliki lingkungan Python dengan dependensi berikut:

- TensorFlow
- TensorFlow.js (jika menggunakan untuk web)
- Matplotlib, Seaborn, Pandas, NumPy (untuk analisis dan visualisasi data)

Install dependensi dengan menjalankan perintah berikut:

```bash
pip install -r requirements.txt
```

### 2. Menjalankan Notebook
Buka dan jalankan **notebook.ipynb** untuk melatih model, melakukan evaluasi, dan konversi ke format yang berbeda (TFLite, TFJS).

### 3. Menyimpan dan Mengonversi Model
Setelah melatih model, model akan disimpan dalam beberapa format yang berbeda:

- **SavedModel**: Format standar TensorFlow.
- **TFLite**: Format yang dioptimalkan untuk perangkat mobile.
- **TensorFlow.js**: Format yang dapat digunakan di aplikasi berbasis web.

### 4. Menggunakan Model di Web atau Mobile
Setelah mengonversi model ke format TFLite dan TensorFlow.js, Anda dapat menggunakannya di aplikasi berbasis **mobile** (untuk TFLite) atau **web** (untuk TensorFlow.js).

## Struktur Dataset

Dataset yang digunakan dalam proyek ini adalah **Animals-10** yang terdiri dari 10 kategori hewan. Setiap gambar telah diberi label sesuai dengan kategori hewan yang ada. Dataset telah dibagi menjadi tiga set:

- **Training Set**: Digunakan untuk melatih model.
- **Validation Set**: Digunakan untuk mengevaluasi model selama pelatihan.
- **Test Set**: Digunakan untuk menguji model setelah pelatihan selesai.

## Format yang Tersedia

Model yang telah dilatih tersedia dalam beberapa format:

- **SavedModel**: Digunakan untuk deployment TensorFlow standar.
- **TFLite**: Digunakan untuk aplikasi berbasis mobile (misalnya Android, iOS).
- **TensorFlow.js**: Digunakan untuk aplikasi berbasis web.

## Penggunaan Model

Untuk menggunakan model TFLite di perangkat mobile, Anda dapat mengonversi dan mengimpor model  ke dalam aplikasi Android atau iOS.
Untuk menggunakan model TensorFlow.js, cukup impor  dan gunakan API TensorFlow.js di aplikasi berbasis web.


