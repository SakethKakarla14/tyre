# Wheelyze Tyre Health Detection: Backend & AI Pipeline

## ⚠️ Project Context & Authorship
This repository highlights my specific engineering contributions to the **Wheelyze Tyre Health Detection** academic team project. 

* **My Role:** Backend & AI Integration (Multi-stage data routing and model cross-verification).
* **Repository Note:** The original team repository's commit history was consolidated and pushed by a single team member during the final submission. I created this standalone repository to accurately document, isolate, and showcase the specific backend AI architecture I developed.
* **Full Project:** The complete, integrated team application can be found at the [AAC-Open-Source-Pool Repository](https://github.com/AAC-Open-Source-Pool/Wheelyze-Tyre-Health-Detection).

---

## 🛠️ My Engineering Contributions
For this system, I was responsible for architecting the backend logic that processes incoming image data and manages the inference pipeline. My specific deliverables included:

1. **Multi-Stage Data Routing Pipeline:** * Engineered a dynamic routing system in Python that classifies and sorts incoming image data.
   * Implemented logic to route data to specialized downstream sub-processes based on initial quality thresholds.
2. **Ensemble Cross-Verification System:** * Built a custom verification engine running concurrent inferences from two separate models (EfficientNet and ResNet).
   * Implemented conditional logic to automatically flag prediction disagreements, significantly improving the reliability of the final output.
3. **Data Pre-processing & Error Handling:** * Designed robust error-handling logic to manage noisy, non-standardized image inputs from real-world sources before they reach the inference stage.

## 💻 Tech Stack (Backend)
* **Language:** Python
* **Frameworks/Libraries:** PyTorch, Torchvision, Scikit-Learn, PIL, NumPy
* **Model Architectures:** EfficientNet, ResNet

## ⚙️ Pipeline Architecture Overview
1. **Ingestion:** Raw image data is received and passed through the pre-processing normalization scripts.
2. **Stage 1 (Binary Routing):** A preliminary classification checks for baseline image validity and gross defects.
3. **Stage 2 (Concurrent Inference):** Validated images are passed simultaneously to the EfficientNet and ResNet models.
4. **Stage 3 (Reconciliation):** The cross-verification script compares outputs. Matching predictions are passed to the frontend; discrepancies are flagged for manual review or secondary processing.
