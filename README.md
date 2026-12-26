# 🌕 Lunar Exploration: Generative AI & Image Manipulation

\<p align="center">
&#x20; \<img src="assets/lunar%20bg.jpeg" width="100%" alt="Lunar Exploration - Generative AI and Image Manipulation Banner">
\</p>

\<p align="center">
&#x20; \<strong>Exploring AI-powered image generation, segmentation, and manipulation.\</strong>
&#x20; \<br>
&#x20; Stable Diffusion · Segment Anything Model · Computer Vision
\</p>

---

## 📌 Project Overview

**Lunar Exploration: Generative AI & Image Manipulation** is a project demonstrating the implementation of **Stable Diffusion** and **Segment Anything Model (SAM)** for AI-powered image generation and image manipulation.

The project explores an end-to-end workflow, starting from text-to-image generation and image-to-image refinement to advanced image manipulation techniques, including inpainting and outpainting.

Using various model configurations and image processing techniques, this project investigates how generative AI can create, refine, modify, and extend visual compositions.

## 🚀 Key Features

- **Text-to-Image Generation** — Generate astronaut images on the lunar surface from text prompts.
- **Parameter Experimentation** — Compare the effects of Guidance Scale and Inference Steps on generated outputs.
- **Batch Image Generation** — Generate multiple image variations from a single prompt.
- **Scheduler Comparison** — Evaluate different schedulers, including Euler Ancestral, DPM++, and DDIM.
- **Image-to-Image Refinement** — Refine existing images using the image-to-image pipeline.
- **Manual Inpainting** — Replace selected image regions using manually created masks.
- **Automatic Segmentation & Inpainting** — Generate object masks automatically with SAM and use them for image inpainting.
- **Outpainting & Zoom Out** — Extend the original image canvas and generate new surrounding visual content.

## 🛠️ Technology Stack

| Technology                   | Purpose                                                |
| ---------------------------- | ------------------------------------------------------ |
| Python                       | Primary programming language                           |
| PyTorch                      | Deep learning framework and model execution            |
| Hugging Face Diffusers       | Stable Diffusion generation and manipulation pipelines |
| Stable Diffusion v1.5        | Base text-to-image and image-to-image model            |
| Stable Diffusion Inpainting  | Mask-based image reconstruction                        |
| Segment Anything Model (SAM) | Automatic image segmentation and mask generation       |
| PIL (Pillow)                 | Image processing                                       |
| NumPy                        | Numerical operations and array manipulation            |
| OpenCV                       | Image and mask processing                              |
| Matplotlib                   | Experiment visualization                               |

## 📊 Parameter Experiments

### 1. Guidance Scale (CFG)

This experiment compares three Guidance Scale values: **3.0, 7.5, and 12.0**.

The prompt, seed, and inference steps are kept consistent to observe how different guidance values influence prompt adherence and image generation results.



### 2. Inference Steps

This experiment compares image generation using **10 and 50 inference steps**, while maintaining the same seed and guidance scale.

The comparison demonstrates the effect of inference steps on the generated image results.



## 🖼️ Project Demonstrations

### 1. Text-to-Image Generation

Initial image generation of an astronaut standing on the lunar surface using a text prompt and Stable Diffusion v1.5.



### 2. Batch Image Generation

Four different image variations generated from a single prompt to demonstrate the diversity of generative AI outputs.



### 3. Scheduler Comparison

Comparison of generated images using three different schedulers to explore their respective output characteristics.

**Euler Ancestral (Euler A) vs. DPM++**

| Euler Ancestral | DPM++ |
| --------------- | ----- |
|                 |       |

**DDIM Scheduler**



### 4. Image-to-Image Refinement

Comparison between the original base image and the refined output generated using the image-to-image pipeline.



### 5. Manual Masking & Inpainting

A manually created mask defines the specific image region to be modified. The inpainting pipeline then reconstructs the selected area based on a text prompt.

**Manual Masking**



**Inpainting Result**



### 6. Automatic Segmentation with SAM

The Segment Anything Model (SAM) generates candidate segmentation masks from the input image.

The notebook selects the largest detected mask region and visualizes the resulting segmentation.



### 7. Automatic Inpainting

The automatically generated segmentation mask is passed to the inpainting pipeline to replace the selected object or image region based on a new text prompt.



### 8. Outpainting

The original image canvas is extended toward the left side. The newly created area is then filled using the inpainting pipeline to produce a visually consistent composition.



### 9. Zoom-Out Outpainting

The canvas is expanded in multiple directions, positioning the original image in the center.

The model generates additional surrounding visual content to create a wider scene composition.



## 📁 Repository Structure

```text
Lunar-Exploration-Generative-AI/
│
├── assets/
│   ├── lunar bg.jpeg
│   │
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
│
├── Pipeline_submission_BFGAI_Imammul_Arif_ipynb.ipynb
│
└── README.md
```

## 💻 Getting Started

This project can be executed using **Google Colab** or **Jupyter Notebook**.

A GPU-enabled environment with CUDA support is recommended because Stable Diffusion inference requires substantial computational resources.

### 1. Clone the Repository

```bash
git clone https://github.com/imammularif/Lunar-Exploration-Generative-AI.git
```

### 2. Open the Notebook

Open the following notebook using Google Colab or Jupyter Notebook:

`Pipeline_submission_BFGAI_Imammul_Arif_ipynb.ipynb`

### 3. Configure the Runtime

Set up a GPU runtime if available and ensure that the required dependencies are installed.

### 4. Run the Notebook

Execute the notebook cells sequentially, including dependency installation, model loading, image generation, and image manipulation experiments.

## 📝 Notes

- This repository documents the visual outputs and experiments conducted throughout the project.
- Generated results may vary depending on random seeds, library versions, scheduler configurations, and computational environments.
- GPU acceleration is recommended for more efficient model inference.
- This project was developed as part of the **Generative AI Certification Final Project at Dicoding Indonesia**.

---

\<p align="center">   \<strong>Lunar Exploration: Generative AI & Image Manipulation\</strong>   \<br>   \<sub>Exploring the possibilities of generative AI through image generation and manipulation.\</sub>   \<br>\<br>   Developed by \<strong>Imammul Arif\</strong> \</p>
