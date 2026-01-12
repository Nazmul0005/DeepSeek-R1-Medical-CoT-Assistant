<div align="center">

# 🩺 AI Doctor 3: DeepSeek-R1 Medical Fine-Tuning

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1uX6cjANPaW1kTRzXSoBAvKHx7EsNsUQH)
[![Powered by Unsloth](https://img.shields.io/badge/Powered%20by-Unsloth-9cf)](https://github.com/unslothai/unsloth)
[![Hugging Face](https://img.shields.io/badge/🤗%20Hugging%20Face-DeepSeek--R1-yellow)](https://huggingface.co/dee/DeepSeek-R1-Distill-Llama-8B)
[![Weights & Biases](https://img.shields.io/badge/Experiment%20Tracking-WandB-gold)](https://wandb.ai/site)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-blue)](https://www.python.org/)

**A specialized medical reasoning model fine-tuned on Chain-of-Thought (CoT) data using the DeepSeek-R1 architecture.**

[Overview](#overview) • [Features](#features) • [Tech Stack](#tech-stack) • [Installation](#installation) • [Usage](#usage) • [Methodology](#methodology)

</div>

---

## 📖 Overview

**AI Doctor 3** is a research and development project focused on enhancing the clinical reasoning capabilities of Large Language Models (LLMs). By fine-tuning the **DeepSeek-R1-Distill-Llama-8B** model on the **FreedomIntelligence/medical-o1-reasoning-SFT** dataset, this project enables the model to "think" before it answers—producing structured, step-by-step clinical evaluations before delivering a diagnosis or treatment plan.

The project leverages **Unsloth** for highly efficient 4-bit LoRA fine-tuning, making it possible to train advanced reasoning models on consumer-grade hardware (like Google Colab T4 GPUs).

## ✨ Features

*   **🧠 Deep Clinical Reasoning**: Incorporates a `<think>` tag mechanism where the model articulates its internal logic, mimicking a doctor's differential diagnosis process.
*   **⚡ Efficient Training**: Uses **Unsloth 2x faster** training optimizations with 4-bit quantization to minimize VRAM usage.
*   **🔧 LoRA Fine-Tuning**: Implements Low-Rank Adaptation (LoRA) to adapt the 8B parameter model without full-weight retraining.
*   **📊 Experiment Tracking**: Integrated with **Weights & Biases** for real-time logging of loss, learning rate, and training metrics.
*   **🏥 Medical Chain-of-Thought**: Trained on high-quality medical questions requiring multi-step logical deductions.

## 🛠 Tech Stack

*   **Base Model**: [DeepSeek-R1-Distill-Llama-8B](https://huggingface.co/dee/DeepSeek-R1-Distill-Llama-8B)
*   **Library**: [Unsloth](https://github.com/unslothai/unsloth) (Optimized Llama/Mistral finetuning)
*   **Dataset**: [Medical O1 Reasoning SFT](https://huggingface.co/datasets/FreedomIntelligence/medical-o1-reasoning-SFT)
*   **Frameworks**: PyTorch, Hugging Face Transformers, TRL (Transformer Reinforcement Learning)

## 🚀 Installation & Setup

### Option 1: Google Colab (Recommended)

The easiest way to run this project is directly in the cloud.

1.  Click the **Open in Colab** badge at the top of this README.
2.  **Runtime Setup**: Go to `Runtime` > `Change runtime type` and select **T4 GPU** (or A100 if available).
3.  **Secrets Configuration**:
    *   Navigate to the "Secrets" (key icon) in the left sidebar.
    *   Add `HF_TOKEN`: Your Hugging Face Read Token.
    *   Add `WANDB_API_TOKEN`: Your Weights & Biases API Key.

### Option 2: Local Development

To run this locally, ensure you have a GPU with CUDA support.

1.  **Clone the repository**
    ```bash
    git clone https://github.com/Nazmul0005/DeepSeek-R1-Medical-CoT-Assistant.git
    cd DeepSeek-R1-Medical-CoT-Assistant
    ```

2.  **Install Dependencies**
    ```bash
    pip install "unsloth[colab-new] @ git+https://github.com/unslothai/unsloth.git"
    pip install --no-deps "xformers<0.0.27" "trl<0.9.0" peft accelerate bitsandbytes
    ```

3.  **Run the script**
    ```bash
    python ai_doctor_3.py
    ```

## 💻 Usage

### Fine-Tuning Workflow

The scripts follow a linear pipeline:

1.  **Model Loading**: The 4-bit quantized model is loaded to fit into memory.
2.  **Inference (Pre-training)**: Baseline performance is tested on complex medical queries.
3.  **Data Preparation**: The medical dataset is formatted with a special prompt structure:
    ```
    ### Question: {Input}
    ### Response: <think>{Reasoning}</think> {Answer}
    ```
4.  **Training**: The model is fine-tuned for 1 epoch (demonstration) using the SFTTrainer.
5.  **Inference (Post-training)**: The model is tested again to demonstrate improved reasoning capabilities.

### Sample Output

**Question**:
> *A 61-year-old woman with a long history of involuntary urine loss during activities like coughing... what would cystometry most likely reveal?*

**AI Doctor Response**:
> **<think>**
> The patient presents with stress urinary incontinence (SUI), characterized by leakage with increased abdominal pressure (coughing, sneezing). The Q-tip test assesses urethral hypermobility...
> **</think>**
>
> **Answer**: Cystometry would most likely reveal normal residual volume and no detrusor contractions (stable bladder).

## 📂 Project Structure

```
├── ai_doctor_3.py       # Standalone Python script for the full training pipeline
├── AI_Doctor_3.ipynb    # Interactive Jupyter Notebook (Source of Truth)
├── README.md            # Project documentation
├── .gitignore           # Git ignore file
└── .git/                # Git configuration
```

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1.  Fork the project
2.  Create your feature branch (`git checkout -b feature/AmazingFeature`)
3.  Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4.  Push to the branch (`git push origin feature/AmazingFeature`)
5.  Open a Pull Request

## 📜 License

This project relies on models and datasets subject to their own licenses.
- **DeepSeek-R1**: [MIT License](https://huggingface.co/dee/DeepSeek-R1-Distill-Llama-8B)
- **Unsloth**: [Apache 2.0](https://github.com/unslothai/unsloth)

---
*Created by Nazmul Islam*
