
---

# 🧬 Automated Cervical Cancer Detection

## Transfer Learning with Domain Generalization for Cross-Dataset Robustness

---

## 📌 Overview

Cervical cancer screening relies heavily on Pap smear cytology, yet automated deep learning systems often fail when evaluated on unseen datasets due to **domain shift** (staining differences, scanner variations, and lab-specific imaging conditions).

This project develops a **robust cross-dataset cervical cancer detection framework** using:

* Transfer learning
* Stain normalization
* Selective fine-tuning
* Domain-robust augmentation

Unlike most prior work, this study explicitly evaluates **cross-dataset generalization**, moving closer to real-world clinical deployment.

---

## 🎯 Research Objective

* Build a binary classifier (Normal vs Abnormal cervical cells)
* Evaluate cross-dataset performance
* Reduce domain bias from staining variations
* Encourage morphology-driven feature learning
* Identify strategies that improve real-world robustness

---

## 📊 Datasets

* **SIPaKMeD**
* **Herlev Dataset**

### Why Cross-Dataset Testing?

Most medical AI models:

* Train and test on the same dataset
* Achieve high accuracy
* Fail in real clinical settings

This project trains on one dataset and evaluates on another to simulate real deployment conditions.

---

# 🔍 Exploratory Data Analysis

## t-SNE Feature Visualization

Using ImageNet-pretrained features:

* Strong separation between datasets
* Weak separation between Normal and Abnormal classes

📌 **Insight:**
Models initially learn dataset-specific color/stain characteristics rather than pathology-relevant morphology.

---

# 🏗 Model Architectures

Pretrained CNN backbones used:

* **ResNet-50**
* **EfficientNet-B0**
* **ConvNeXt-Tiny**
* **DenseNet-121**

### Training Configuration

* Input size: 224 × 224
* Loss: Binary Cross-Entropy
* Optimizer: AdamW
* Metrics: Accuracy, ROC-AUC

<p align="center">
  <img src="results/figures/model_architecture.png" width="600"/>
</p>

---

# 🔬 Visual Results

---

## 🧪 Original Images

<p align="center">
  <img src="results/figures/stain_original.png" width="600"/>
</p>

Different datasets show noticeable stain and illumination differences.

---

## 🎨 Reinhard Stain Normalization

<p align="center">
  <img src="results/figures/stain_rienhard.png" width="600"/>
</p>

* Aligns global color distribution
* Sometimes distorts structural details
* Inconsistent cross-dataset improvements

---

## 🧬 Macenko Stain Normalization

<p align="center">
  <img src="results/figures/stain_macenko.png" width="600"/>
</p>

* Aligns images in stain-space (optical density)
* Preserves morphology
* Reduces stain-induced fragmentation
* Consistently improves performance

---

# ⚙️ Training Pipeline

<p align="center">
  <img src="results/figures/pipeline_diagram.png" width="700"/>
</p>


# 🛠 Domain Generalization Strategies

---

## 1️⃣ Stain Normalization

### Methods Used

* Reinhard normalization
* Macenko normalization

### Key Finding

Macenko consistently improves cross-dataset accuracy (up to ~83%) across models.

---

## 2️⃣ Selective Freezing & Fine-Tuning

Strategy:

* Freeze early layers (generic features)
* Unfreeze deeper layers for domain adaptation

Architecture-specific tuning:

* ResNet-50 → Layer 4 + classifier
* EfficientNet-B0 → Final block + classifier
* ConvNeXt-Tiny → Classifier only
* DenseNet-121 → Dense Block 4 + classifier

### Insight

* Helps lightweight models (ConvNeXt-Tiny)
* Can restrict deep expressive models (DenseNet-121)
* Progressive fine-tuning balances stability and adaptation

---

## 3️⃣ Domain-Robust Data Augmentation

Augmentations:

* ColorJitter
* Random Grayscale
* Gaussian Blur

### Purpose

* Increase source-domain diversity
* Reduce over-reliance on color cues
* Encourage morphology-driven learning

### Result

Consistent accuracy improvement across models.

---

# 📈 Results

## 📊 Cross-Dataset Performance

| Model           | Baseline | + Macenko | + Fine-Tuning | + Domain Aug | Best |
| --------------- | -------- | --------- | ------------- | ------------ | ---- |
| ResNet-50       | 0.54     | 0.79      | 0.71          | 0.81         | 0.81 |
| EfficientNet-B0 | 0.56     | 0.66      | 0.64          | 0.72         | 0.72 |
| ConvNeXt-Tiny   | 0.47     | 0.81      | 0.80          | 0.76         | 0.81 |
| DenseNet-121    | 0.65     | 0.83      | 0.78          | 0.82         | 0.83 |


---

## 📊 Model Comparison Visualization

<p align="center">
  <img src="results/figures/model_comparison.png" width="650"/>
</p>

---

# 🔎 Key Findings

* CNNs strongly rely on dataset-specific color patterns.
* Stain normalization significantly reduces domain bias.
* Macenko outperforms Reinhard consistently.
* Deep backbones require careful fine-tuning strategies.
* Domain augmentation further improves generalization.
* Combining normalization + fine-tuning + augmentation yields strongest performance.

---

# 🏥 Clinical Relevance

For real-world AI deployment in pathology:

* Models must generalize across labs.
* Stain variability must be addressed.
* Cross-dataset validation is essential.

This work moves toward **clinically reliable cervical cancer detection systems.**

---

# 📁 Project Structure

```
cervical-cancer-domain-generalization/
│── data/
│   └── README_data.md
├── notebooks/
│   └── Cervical_Cancer_Domain_Generalization_Pipeline.ipynb
│
├── results/
│   └── figures/
│       ├── pipeline_diagram.png
│       ├── stain_original.png
│       ├── stain_macenko.png
│       ├── stain_rienhard.png
│       ├── model_architecture.png
│       └── model_comparison.png
│
├── reports/
│   └── final_report.
│   └── final_report_presentation.
│
├── requirements.txt
└── README.md

```

# 🚀 Future Work

* Multi-class cervical cell classification
* Domain-invariant feature learning
* Multi-center clinical validation
* Deployment as decision-support software

---

# 📜 Citation

If you use this repository, please cite or reference appropriately.

---

# 👩‍🔬 Author

Hunniyah Jahangir

Developed as part of research on domain generalization in medical imaging.

---

