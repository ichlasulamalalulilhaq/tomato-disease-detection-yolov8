<div align="center">

# Deteksi Penyakit Tomat dengan YOLOv8

Mengenali gangguan pada tanaman tomat (*Solanum lycopersicum*) dari gambar

**Alfaiz Arifin Setia Budi · Ichlasul Amal Al Ulil Haq · Rizqi Akbar Makarim**

Program Studi Sains Data, Universitas Sebelas Maret

![Python](https://img.shields.io/badge/Python-3.8+-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![YOLOv8](https://img.shields.io/badge/Ultralytics-YOLOv8-111F68)
[![License](https://img.shields.io/badge/License-Apache_2.0-blue)](LICENSE)

[**Baca artikel (PDF)**](Artikel%20Tomato%20Disease%20Detection%20YoloV8.pdf) · [Dataset](https://universe.roboflow.com/letspro-uvmvg/tomato-w4fvj/dataset/3)

</div>

## Hasil

Model mencapai **mAP50 0,790** untuk lima kelas, seperti dilaporkan dalam artikel.

| Kelas | AP50 |
|---|:---:|
| Anthracnose | 0,994 |
| Tomato Cracking | 0,850 |
| Fruitworm Bore | 0,814 |
| Botrytis | 0,673 |
| Bacterial Spot | 0,619 |

Model paling andal mengenali Anthracnose dan paling lemah pada Bacterial Spot.

## Dataset

[Tomato dari Roboflow Universe](https://universe.roboflow.com/letspro-uvmvg/tomato-w4fvj/dataset/3): 1.840 gambar latih dan 177 gambar validasi. Unduh dalam format YOLOv8, lalu simpan seperti ini:

```
DatasetTomat/
├── data.yaml
├── train/  (images, labels)
├── valid/  (images, labels)
└── test/   (images, labels)
```

## Menjalankan

```bash
git clone https://github.com/ichlasulamalalulilhaq/tomato-disease-detection-yolov8.git
cd tomato-disease-detection-yolov8
pip install -r requirements.txt
```

```bash
# 1. Periksa sebaran kelas
python balance_analysis.py --dataset DatasetTomat

# 2. Tambah sampel kelas minoritas (menyalin file di dalam folder dataset)
python oversampling.py --dataset DatasetTomat

# 3. Latih model
python train.py --data DatasetTomat/data.yaml
```

Simpan cadangan dataset sebelum langkah 2, dan jalankan langkah itu satu kali saja.

## Isi repositori

| File | Fungsi |
|---|---|
| `balance_analysis.py` | Menghitung dan menggambar sebaran kelas |
| `oversampling.py` | Menyeimbangkan kelas dengan menduplikasi sampel |
| `train.py` | Melatih YOLOv8n dengan early stopping |
| `requirements.txt` | Daftar dependensi |

## Lisensi

[Apache License 2.0](LICENSE)
