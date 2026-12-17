# Lunar Exploration: Generative AI & Image Manipulation

Proyek ini mendemonstrasikan implementasi **Stable Diffusion** dan **Segment Anything Model (SAM)** untuk pembuatan dan penyuntingan gambar berbasis kecerdasan buatan. Proyek mencakup alur kerja dari *Text-to-Image* dan *Image-to-Image* hingga manipulasi gambar menggunakan *Inpainting* dan *Outpainting*.

## 🚀 Fitur Utama

- **Text-to-Image Generation** — menghasilkan gambar astronaut di permukaan Bulan dari prompt teks.
- **Parameter Experimentation** — membandingkan pengaruh *Guidance Scale* dan *Inference Steps* terhadap hasil generasi.
- **Batch Image Generation** — menghasilkan beberapa variasi gambar dari satu prompt.
- **Scheduler Comparison** — membandingkan hasil dari scheduler Euler Ancestral, DPM++, dan DDIM.
- **Image-to-Image Refinement** — menyempurnakan gambar awal menggunakan pipeline *image-to-image*.
- **Manual Inpainting** — mengganti area tertentu berdasarkan mask yang dibuat secara manual.
- **Automatic Segmentation & Inpainting** — menggunakan SAM untuk menghasilkan mask otomatis, kemudian melakukan *inpainting*.
- **Outpainting & Zoom Out** — memperluas kanvas dan menghasilkan area gambar baru di sekitar gambar asli.

## 🛠️ Teknologi yang Digunakan

- **Python** — bahasa pemrograman utama.
- **PyTorch** — framework untuk komputasi dan eksekusi model.
- **Hugging Face Diffusers** — pipeline Stable Diffusion untuk generasi dan manipulasi gambar.
- **Stable Diffusion v1.5** — model dasar untuk *text-to-image* dan *image-to-image*.
- **Stable Diffusion Inpainting** — pipeline untuk mengisi ulang area yang ditandai mask.
- **Segment Anything Model (SAM)** — menghasilkan segmentasi dan mask objek.
- **PIL (Pillow), NumPy, dan OpenCV** — pemrosesan gambar dan mask.
- **Matplotlib** — visualisasi hasil eksperimen.

## 📊 Eksperimen Parameter

### 1. Guidance Scale (CFG)

Membandingkan nilai *guidance scale* **3.0, 7.5, dan 12.0** dengan prompt, seed, dan jumlah inference steps yang sama. Eksperimen ini memperlihatkan pengaruh tingkat kepatuhan hasil gambar terhadap prompt.

**Screenshot yang perlu dipasang:** `02-guidance-scale-comparison.png`

![Guidance Scale Comparison](assets/screenshots/02-guidance-scale-comparison.png)

### 2. Inference Steps

Membandingkan hasil generasi dengan **10 dan 50 inference steps** menggunakan seed dan guidance scale yang sama.

**Screenshot yang perlu dipasang:** `03-inference-steps-comparison.png`

![Inference Steps Comparison](assets/screenshots/03-inference-steps-comparison.png)

## 🖼️ Hasil Demonstrasi

### 1. Text-to-Image Generation

Hasil awal generasi gambar astronaut di permukaan Bulan berdasarkan prompt teks.

**Screenshot yang perlu dipasang:** `01-text-to-image.png`

![Text-to-Image Result](assets/screenshots/01-text-to-image.png)

### 2. Batch Image Generation

Empat variasi gambar yang dihasilkan dari satu prompt untuk memperlihatkan variasi output model.

**Screenshot yang perlu dipasang:** `04-batch-generation.png`

![Batch Generation](assets/screenshots/04-batch-generation.png)

### 3. Scheduler Comparison

Perbandingan hasil generasi menggunakan tiga scheduler yang diuji di notebook.

**Screenshot yang perlu dipasang:**
- `05-scheduler-euler-a.png`
- `06-scheduler-dpmpp.png`
- `07-scheduler-ddim.png`

| Euler Ancestral (Euler A) | DPM++ |
|---|---|
| ![Euler A](assets/screenshots/05-scheduler-euler-a.png) | ![DPM++](assets/screenshots/06-scheduler-dpmpp.png) |

**DDIM**

![DDIM](assets/screenshots/07-scheduler-ddim.png)

### 4. Image-to-Image Refinement

Perbandingan gambar dasar dan hasil penyempurnaan menggunakan pipeline *image-to-image*.

**Screenshot yang perlu dipasang:** `08-base-vs-refiner.png`

![Image-to-Image Refinement](assets/screenshots/08-base-vs-refiner.png)

### 5. Manual Masking & Inpainting

Mask dibuat secara manual untuk menentukan area yang akan diganti. Pipeline *inpainting* kemudian mengisi area tersebut berdasarkan prompt.

**Screenshot yang perlu dipasang:**
- `09-manual-masking.png` — tampilan gambar dan area mask.
- `10-inpainting-result.png` — hasil akhir setelah area mask diisi ulang.

![Manual Masking](assets/screenshots/09-manual-masking.png)

![Manual Inpainting Result](assets/screenshots/10-inpainting-result.png)

### 6. Automatic Segmentation with SAM

SAM digunakan untuk menghasilkan kandidat mask. Notebook memilih mask berdasarkan area terbesar yang terdeteksi, lalu menampilkan mask tersebut.

**Screenshot yang perlu dipasang:** `11-automatic-segmentation-mask.png`

![SAM Segmentation Mask](assets/screenshots/11-automatic-segmentation-mask.png)

### 7. Automatic Inpainting

Mask hasil segmentasi otomatis digunakan pada pipeline *inpainting* untuk menghasilkan objek/area baru sesuai prompt.

**Screenshot yang perlu dipasang:** `12-automatic-inpainting.png`

![Automatic Inpainting Result](assets/screenshots/12-automatic-inpainting.png)

### 8. Outpainting

Kanvas diperluas ke sisi kiri, kemudian area tambahan diisi menggunakan pipeline *inpainting* agar menyatu dengan gambar awal.

**Screenshot yang perlu dipasang:** `13-outpainting.png`

![Outpainting Result](assets/screenshots/13-outpainting.png)

### 9. Zoom-out Outpainting

Kanvas diperluas ke beberapa sisi dengan gambar awal ditempatkan di bagian tengah, sehingga model menghasilkan komposisi pemandangan yang lebih luas.

**Screenshot yang perlu dipasang:** `14-zoom-out-outpainting.png`

![Zoom-out Outpainting Result](assets/screenshots/14-zoom-out-outpainting.png)

## 📁 Struktur Repository

```text
Lunar-Exploration-Generative-AI/
├── assets/
│   └── screenshots/
│       ├── 01-text-to-image.png
│       ├── 02-guidance-scale-comparison.png
│       ├── 03-inference-steps-comparison.png
│       ├── 04-batch-generation.png
│       ├── 05-scheduler-euler-a.png
│       ├── 06-scheduler-dpmpp.png
│       ├── 07-scheduler-ddim.png
│       ├── 08-base-vs-refiner.png
│       ├── 09-manual-masking.png
│       ├── 10-inpainting-result.png
│       ├── 11-automatic-segmentation-mask.png
│       ├── 12-automatic-inpainting.png
│       ├── 13-outpainting.png
│       └── 14-zoom-out-outpainting.png
├── Pipeline_submission_BFGAI_Imammul_Arif_ipynb.ipynb
└── README.md
```

## 📝 Panduan Menjalankan Notebook

Notebook dapat dijalankan menggunakan Google Colab atau Jupyter Notebook. Lingkungan dengan GPU yang mendukung CUDA direkomendasikan karena proses inferensi Stable Diffusion membutuhkan komputasi yang cukup besar.

1. Clone repository:

   ```bash
   git clone https://github.com/imammularif/Lunar-Exploration-Generative-AI.git
   ```

2. Buka file notebook di Google Colab atau Jupyter.
3. Siapkan runtime GPU jika tersedia.
4. Jalankan cell secara berurutan, termasuk instalasi dependency dan pemuatan model.

## ℹ️ Catatan

- Screenshot pada bagian dokumentasi sebaiknya diambil dari output notebook setelah cell terkait berhasil dijalankan.
- Hasil generasi dapat berbeda ketika notebook dijalankan ulang, bergantung pada seed, versi library, konfigurasi scheduler, dan lingkungan komputasi.
- Proyek ini dikembangkan sebagai bagian dari tugas akhir sertifikasi Generative AI di Dicoding Indonesia.
