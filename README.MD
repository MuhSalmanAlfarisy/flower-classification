# Flower Classification Model

## Deskripsi
Proyek ini menggunakan **Transfer Learning** dengan model **MobileNetV2** untuk mengklasifikasikan gambar bunga dalam dataset. Model ini dilatih menggunakan TensorFlow dan diekspor ke dalam beberapa format yang berbeda: **SavedModel**, **TF-Lite**, dan **TensorFlow.js**.

## Struktur Direktori
submission
├───tfjs_model
| ├───group1-shard1of1.bin
| └───model.json
├───tflite
| ├───model.tflite
| └───label.txt
├───saved_model
| ├───saved_model.pb
| └───variables
├───notebook.ipynb
├───README.md
└───requirements.txt


### Format Model
- **TF-Lite**: Model `model.tflite` dan `label.txt` untuk penggunaan di perangkat mobile atau embedded.
- **TensorFlow.js**: Model dalam format yang dapat digunakan di web dengan file `model.json` dan `group1-shard1of1.bin`.
- **SavedModel**: Format standar untuk TensorFlow yang mencakup `saved_model.pb` dan folder `variables`.

## Prasyarat
Untuk menjalankan proyek ini, Anda memerlukan Python dengan beberapa library berikut:

### Install Dependencies
1. Install TensorFlow dan TensorFlowJS:
   ```bash
   pip install tensorflow==2.18.0
   pip install tensorflowjs==4.22.0
   pip install matplotlib scikit-learn

### Cara Menjalankan
huihuhhuihuihuhuihuihuihClone repositori atau unduh file notebook.

Pastikan dataset bunga tersedia di path yang sesuai.

Jalankan notebook untuk melatih model dan menyimpannya dalam format yang diinginkan.

Model yang sudah dilatih akan disimpan di dalam folder submission.

Menyimpan Model
Model disimpan dalam tiga format: SavedModel, TensorFlow Lite, dan TensorFlow.js.

File ZIP yang berisi seluruh model dapat diunduh setelah proses penyimpanan selesai.