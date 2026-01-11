# 🏥 MedLlama: Fine-Tuned Medical Consultant AI

**MedLlama** is a specialized Large Language Model (LLM) fine-tuned to assist with clinical diagnosis and treatment planning. Built on **Llama-3-8B** and trained on a **curated dataset of synthetic medical instructions** using **Unsloth** for efficient LoRA adaptation.

### 🎥 Project Demo
https://github.com/user-attachments/assets/49f42ff7-baef-4278-8eec-cf399ff6a3c7





### 🚀 Key Features
* **Clinical Reasoning:** Diagnoses complex cases (e.g., Tension Pneumothorax, Tuberculosis) based on patient history and vitals.
* **Structured Output:** Generates reports in a standard `Diagnosis -> Reasoning -> Plan` format.
* **Efficient Training:** Fine-tuned on a T4 GPU using 4-bit quantization (QLoRA) via the Unsloth library.

### 🛠️ Tech Stack
* **Base Model:** Meta Llama-3-8B-Instruct
* **Fine-Tuning:** Unsloth (LoRA/QLoRA)
* **Interface:** Gradio (Web UI)

### 🧠 Example Case (Tension Pneumothorax)
**Input:**
> *Complaint:* Sudden sharp chest pain, shortness of breath.
> *Exam:* Trachea deviated to left, absent breath sounds on right.

**MedLlama Diagnosis:**
> **Diagnosis:** Tension Pneumothorax
> **Plan:** Immediate Needle Decompression / Chest Tube Thoracostomy.
