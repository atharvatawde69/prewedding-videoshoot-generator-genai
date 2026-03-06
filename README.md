# 🎬 AI-Based Pre-Wedding Video Generator

> **Generative AI Pipeline for Personalized Pre-Wedding Video Creation using Diffusion Models**

![Status](https://img.shields.io/badge/Status-Research%20%26%20Prototype-yellow?style=for-the-badge)
![Stack](https://img.shields.io/badge/Stack-ComfyUI%20%7C%20Flux.1%20%7C%20WAN%202.2-purple?style=for-the-badge)
![Infra](https://img.shields.io/badge/Infrastructure-NVIDIA%20DGX%20v100%20%7C%2032GB%20VRAM-black?style=for-the-badge)
![Identity](https://img.shields.io/badge/Identity%20Preservation-99.94%25-success?style=for-the-badge)

---

## 🚩 The Problem

Traditional pre-wedding video production is expensive, time-consuming, and requires professional crews and equipment. Many couples lack access to cinematic shoot locations or high-quality production services. Existing AI tools offer limited personalization and fail to capture cultural and emotional nuances.

---

## 💡 What This System Does

An end-to-end AI pipeline that transforms user-provided couple photographs and text prompts into personalized, cinematic pre-wedding video sequences. The system uses LoRA fine-tuning on diffusion models to preserve subject identity, generates stylized images per scene, and assembles them into a continuous video.

---

## 🏗️ System Architecture

```
User Input
├── 15–30 couple photographs
└── Text prompts (scene, attire, emotion, background)
        │
        ▼
LoRA Training (Flux.1 Dev)
├── Trigger word configuration
├── Fine-tune on couple's images
└── Export: .safetensors model file
        │
        ▼
Prompt-Conditioned Image Generation
├── CLIP Text Encoder → prompt embeddings
├── Power LoRA Loader → subject + style LoRA
├── KSampler → iterative denoising
└── VAE Decoder → high-fidelity images
        │
        ▼
Image-to-Video Generation (WAN 2.2)
├── Per-image animation via diffusion
├── KSampler blocks for temporal coherence
└── VAE decode → video frames
        │
        ▼
Video Stitching
├── Frame alignment + color correction
├── Audio integration (optional)
└── Final rendered video output
```

---

## ⚙️ Tech Stack & Models

| Component | Technology |
|---|---|
| Image Generation | Flux.1 Dev, RealVisXL, Stable Diffusion XL |
| Video Generation | WAN 2.2 (image-to-video diffusion) |
| LoRA Training | FluxGym, Hugging Face Accelerate (bf16) |
| Pipeline Orchestration | ComfyUI |
| Evaluation | ArcFace (identity), CLIP ViT-B/32 (prompt adherence), OpenCV Farneback (frame consistency) |
| Infrastructure | NVIDIA DGX v100 — 32GB VRAM, Ubuntu Server LTS |
| Core Libraries | PyTorch 2.1, CUDA 11, OpenCV, FFmpeg, HuggingFace Transformers |

---

## 📊 Evaluation Results

| Metric | Result | Interpretation |
|---|---|---|
| Identity Preservation | **99.94%** | Near-perfect facial likeness retained across scenes |
| Prompt Adherence (CLIP Score) | **0.83 / 1.0** | Strong semantic match between prompts and visuals |
| Frame Consistency (Optical Flow) | **0.029** | Smooth, cinematic transitions between frames |
| Rendering Speed | **1.78 s/frame** | Efficient generation on DGX infrastructure |
| GPU Utilisation | **88% avg** | Optimal hardware usage |
| User Satisfaction | **4.7 / 5** | Based on 10-participant evaluation |

---

## 🔬 Key Technical Details

**LoRA Fine-Tuning:** Low-Rank Adaptation trains Flux.1 Dev on 15–30 couple images without retraining the full model, producing a portable `.safetensors` file that preserves couple identity across any generated scene.

**Identity Evaluation:** ArcFace embeddings used — cosine similarity of 0.9994 between real and generated faces confirms near-perfect identity preservation.

**Why DGX Infrastructure:** The pipeline requires substantial VRAM for simultaneous LoRA loading, diffusion sampling, and video frame generation. Ran on NVIDIA DGX v100 (32GB VRAM) via college GPU access.

**Constraint:** GPU access via college DGX server license expired mid-project. Pipeline architecture is fully documented for future deployment when GPU resources are available.

---

## 🚧 Current Status & Future Work

- [x] LoRA training pipeline — complete
- [x] Image generation pipeline — complete
- [x] Image-to-video pipeline (WAN 2.2) — complete
- [x] Evaluation framework — complete
- [ ] Unified end-to-end web application — in progress 
- [ ] Advanced image captioning integration
- [ ] Template-based UI for non-technical users
- [ ] Domain-specific fine-tuning on diverse wedding imagery
> ⚠️ **Note:** Development paused due to expiry of college NVIDIA DGX server license.
> The entire pipeline — ComfyUI workflows, trained LoRA models, generated outputs, 
> and project directory — resided exclusively on the DGX server and is not available 
> on local machines. Continuation depends on whether the project directory is still 
> preserved on the DGX server. If accessible, we plan to resume and deploy the 
> complete application using cloud GPU rental (RunPod / Lambda Labs) when resources permit.

---

## 📄 Research Paper

A research paper documenting this system has been submitted as part of the B.E. project requirements at A.P. Shah Institute of Technology (2025–26). Key areas covered: text-to-video generation survey, pose and motion transfer, LoRA personalization, and quantitative evaluation framework.

---

## 👥 Team

| Name | Role |
|---|---|
| **Atharva Tawde** | ComfyUI workflow design, image generation pipeline |
| **Atharva Samant** | Dataset preparation, LoRA training orchestration, video generation pipeline |
| **Soham Shelke** | Data preprocessing, pipeline testing |
| **Raunak Panigrahi** | Research paper, documentation, literature survey |

**Guided by:** Dr. Jaya Gupta  
**Institution:** A.P. Shah Institute of Technology, Thane — University of Mumbai (2025–26)

---

> *This project was developed on NVIDIA DGX infrastructure provided by A.P. Shah Institute of Technology. GPU access has since concluded; the pipeline architecture and research documentation are preserved here.*
