# Sleep Disorder Classification Using Entity Embedding and 3-Layer MLP

Repositori ini berisi kode, bobot model, dan artefak penelitian untuk **UAS Deep Learning** dengan judul:
- **Indonesia:** Klasifikasi Gangguan Tidur Berbasis Pola Gaya Hidup dan Data Fisiologis Menggunakan Arsitektur Multi-Layer Perceptron dan Embedding Fitur
- **English:** Sleep Disorder Classification Based on Lifestyle Patterns and Physiological Data Using a Multi-Layer Perceptron and Feature Embedding Architecture

## Sumber Dataset
- **Dataset:** Sleep Health and Lifestyle Dataset (Kaggle)
- **Tautan:** https://www.kaggle.com/datasets/uom190346a/sleep-health-and-lifestyle-dataset
- **Ukuran:** 374 baris, 13 kolom (Target: `None` = 219, `Sleep Apnea` = 78, `Insomnia` = 77)

## Lingkungan & Versi Library
Eksperimen dijalankan di **Google Colab** menggunakan random seed global **`SEED = 42`**.
- `tensorflow==2.22.0`
- `numpy==2.4.6`
- `pandas==2.2.3`
- `scikit-learn==1.6.1`

## Cara Menjalankan Ulang (Reproducibility)
1. Buka Google Colab (`https://colab.research.google.com`) dan unggah file `Sleep_Health_and_Lifestyle_.ipynb`.
2. Jalankan Sel 1 dan unggah dataset `archive (1).zip` (atau `Sleep_health_and_lifestyle_dataset.csv`).
3. Jalankan Sel 2 hingga Sel 7 secara berurutan.
4. Seluruh grafik (`loss_curves.png`, `confusion_matrix_proposed.png`), bobot model (`best_model_proposed.keras`), dan tabel metrik (`experiment_results.csv`) akan dihasilkan otomatis.

## Ringkasan Hasil Eksperimen (Data Uji: 57 Sampel)
| Model | Params | Train Time (s) | Epochs | Accuracy | Macro-F1 | Precision (Macro) | Recall (Macro) |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Baseline (OneHot + 1 Dense) | 931 | 15.07 | 52 | 0.9474 | 0.9275 | 0.9333 | 0.9343 |
| **Proposed (Embedding + 3 Dense)** | **4,413** | **16.57** | **41** | **0.9649** | **0.9441** | **0.9524** | **0.9444** |
| Var 1 (Embedding + 1 Dense) | 893 | 13.45 | 53 | 0.9298 | 0.9117 | 0.9167 | 0.9242 |
| Var 2 (OneHot + 3 Dense) | 4,579 | 15.77 | 51 | 0.9474 | 0.9275 | 0.9333 | 0.9343 |

## Catatan Lanjutan
- **Hal yang berhasil:** Kombinasi *Entity Embedding* dan 3 *Dense layer* berhasil mengungguli seluruh model pembanding dan mengurangi kesalahan *false positive* pada kelas `Sleep Apnea` (berhasil memprediksi benar sampel indeks 106 yang gagal diprediksi model lain).
- **Hal yang gagal / Keterbatasan:** Seluruh model masih salah mengklasifikasikan sampel `Insomnia` yang memiliki tekanan darah tinggi/obesitas (indeks 6 dan 18) sebagai `Sleep Apnea`. Ukuran dataset relatif kecil (374 sampel) dan belum menggunakan *k-fold cross-validation*.

### 3 Ide Pengembangan Skripsi
1. **Perluasan Data & K-Fold Cross-Validation:** Menggunakan dataset gangguan tidur klinis yang lebih besar dan menerapkan *stratified k-fold cross-validation* serta penyeimbangan kelas (SMOTE/class weight) untuk menguji ketahanan model.
2. **Integrasi Explainable AI (XAI):** Menerapkan SHAP atau Integrated Gradients untuk memvisualisasikan kontribusi fitur (seperti tekanan darah dan pekerjaan) terhadap prediksi model bagi tenaga medis.
3. **Prototipe Aplikasi Skrining Dini Berbasis Web/Mobile:** Mengemas model terbaik ke dalam antarmuka web ringan sebagai alat bantu skrining awal risiko gangguan tidur mandiri bagi masyarakat.

## Lisensi
Kode dalam repositori ini dirilis di bawah **MIT License**.
