# Flower Classification Model

## Deskripsi

Proyek ini menggunakan **Transfer Learning** dengan arsitektur **MobileNetV2** untuk mengklasifikasikan gambar bunga pada sebuah dataset. Model dibangun menggunakan TensorFlow dan diekspor ke beberapa format, yaitu:

* **SavedModel**
* **TensorFlow Lite (TFLite)**
* **TensorFlow.js**

---

## Struktur Direktori

```text
submission/
├── tfjs_model/
│   ├── group1-shard1of1.bin
│   └── model.json
├── tflite/
│   ├── model.tflite
│   └── label.txt
├── saved_model/
│   ├── saved_model.pb
│   └── variables/
├── notebook.ipynb
├── README.md
└── requirements.txt
```

---

## Format Model

* **TensorFlow Lite (TFLite)**
  Berisi `model.tflite` dan `label.txt` untuk penggunaan di perangkat mobile atau embedded system.

* **TensorFlow.js**
  Berisi `model.json` dan file bobot `group1-shard1of1.bin` untuk digunakan di aplikasi web.

* **SavedModel**
  Format standar TensorFlow yang terdiri dari `saved_model.pb` dan folder `variables/`.

---

## Prasyarat

Pastikan menggunakan Python dengan dependensi berikut:

### Instalasi Dependencies

```bash
pip install tensorflow==2.18.0
pip install tensorflowjs==4.22.0
pip install matplotlib scikit-learn
```

---

## Cara Menjalankan

1. Clone repositori atau unduh file notebook.
2. Pastikan dataset bunga tersedia pada path yang sesuai.
3. Jalankan notebook untuk melatih model dan mengekspornya ke format yang diinginkan.
4. Model hasil training akan tersimpan di folder `submission/`.

---

## Output Model

Model akan disimpan dalam tiga format:

* SavedModel
* TensorFlow Lite
* TensorFlow.js

Setelah proses penyimpanan selesai, seluruh folder `submission/` dapat di-zip untuk keperluan deployment
