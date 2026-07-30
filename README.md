# 🌿 Mangrove Forest Segmentation under Varying Cloud Cover using SWIN-UMAMBA

## 📌 Project Overview

Mangrove forests are one of the most valuable coastal ecosystems in the world. They protect shorelines from erosion, act as natural carbon sinks, preserve biodiversity, and help mitigate climate change. However, monitoring mangrove forests through satellite imagery is challenging because cloud cover frequently obscures the Earth's surface.

This project presents a deep learning framework for automatic mangrove forest segmentation from Sentinel-2 satellite imagery under different cloud cover conditions. The objective is to evaluate how increasing cloud density affects segmentation performance and model robustness.

We implemented and trained a SWIN-UMAMBA based semantic segmentation model on multiple cloud scenarios (20%, 80%, and 100%) and compared its performance using standard segmentation metrics.

---

# 🎯 Problem Statement

Satellite-based environmental monitoring suffers from cloud obstruction, which reduces image quality and makes vegetation mapping difficult.

This project aims to:

- Segment mangrove regions from satellite imagery.
- Analyze model performance under different cloud percentages.
- Study the degradation in segmentation quality as cloud density increases.
- Build a robust pipeline that can be extended for real-world environmental monitoring.

---

# 🚀 Objectives

- Build an end-to-end semantic segmentation pipeline.
- Train SWIN-UMAMBA on Sentinel-2 satellite images.
- Generate proxy segmentation masks.
- Perform experiments using:
  - 20% Cloud Cover
  - 80% Cloud Cover
  - 100% Cloud Cover
- Compare segmentation performance.
- Evaluate the impact of clouds on prediction accuracy.

---

# 🛰 Dataset

The project uses Sentinel-2 multispectral satellite imagery.

The dataset consists of satellite image tiles representing mangrove regions under different cloud conditions.

Experiments were performed using three datasets:

- 20% Cloud Cover
- 80% Cloud Cover
- 100% Cloud Cover

Each dataset contains satellite image patches used for semantic segmentation.

---

# 🧠 Model Architecture

The primary model used in this project is:

## SWIN-UMAMBA

The architecture combines:

- Swin Transformer Encoder
- UMAMBA segmentation backbone
- Multi-scale feature extraction
- Skip connections
- Decoder for pixel-wise segmentation

The model captures both:

- Local spatial information
- Global contextual information

making it suitable for remote sensing applications.

---

# ⚙️ Project Pipeline

The complete workflow is shown below.

```
Satellite Images
        │
        ▼
Data Loading
        │
        ▼
Image Preprocessing
        │
        ▼
Patch Generation
        │
        ▼
Proxy Mask Creation
        │
        ▼
Train / Validation Split
        │
        ▼
SWIN-UMAMBA Training
        │
        ▼
Prediction
        │
        ▼
Performance Evaluation
```

---

# 🔄 Data Preprocessing

The preprocessing pipeline includes:

- Reading Sentinel-2 images using Rasterio
- Image normalization
- Image resizing
- Patch extraction
- Generation of proxy segmentation masks
- Data balancing
- Train-validation split

---

# 🧩 Segmentation Strategy

Instead of simple image classification, this project performs semantic segmentation where each pixel is classified as:

- Mangrove
- Non-Mangrove

The model predicts dense pixel-wise masks representing mangrove regions.

---

# 📊 Training Strategy

Different experiments were performed for each cloud condition while maintaining a similar training pipeline for fair comparison.

Training includes:

- Adam Optimizer
- Binary Cross Entropy Loss
- Dice Loss
- Early Stopping
- Learning Rate Optimization
- Balanced Accuracy Optimization

---

# 📈 Evaluation Metrics

The model is evaluated using:

- Accuracy
- Precision
- Recall
- F1 Score
- Dice Score
- Intersection over Union (IoU)

These metrics provide a comprehensive evaluation of segmentation performance.

---

# ☁️ Cloud Cover Experiments

## Experiment 1

### 20% Cloud Cover

Purpose:

Evaluate segmentation performance with minimal cloud interference.

Expected Outcome:

Highest segmentation accuracy due to maximum visible land information.

---

## Experiment 2

### 80% Cloud Cover

Purpose:

Evaluate robustness under heavy cloud presence.

Expected Outcome:

Moderate reduction in segmentation accuracy while maintaining reasonable prediction capability.

---

## Experiment 3

### 100% Cloud Cover

Purpose:

Evaluate the extreme case where satellite imagery is almost entirely obscured.

Expected Outcome:

Significant degradation in segmentation performance due to limited visible information.

---

# 🔬 Comparative Analysis

The project compares model performance across all cloud scenarios to understand:

- Performance degradation
- Cloud sensitivity
- Generalization ability
- Robustness of SWIN-UMAMBA

This comparative study provides insights into the practical limitations of satellite-based mangrove monitoring.

---

# 💻 Technologies Used

Programming Language

- Python

Deep Learning

- TensorFlow
- Keras

Remote Sensing

- Rasterio

Machine Learning

- Scikit-learn

Visualization

- Matplotlib

Utilities

- NumPy
- Pandas
- tqdm

---

# 📂 Repository Structure

```
├── 20_Cloudy.ipynb
├── 80_Cloudy.ipynb
├── 100_Cloudy_.ipynb
├── base_line_model_for_nndl.ipynb
├── 1st_image_results.ipynb
├── 2nd_image_80_cloudy.ipynb
├── testing_notebook.ipynb
├── README.md
```

---

# ▶️ How to Run

## Clone Repository

```bash
git clone https://github.com/yourusername/repository-name.git
```

---

## Install Dependencies

```bash
pip install rasterio tensorflow scikit-learn matplotlib pandas tqdm
```

---

## Run Notebook

Open any notebook depending on the experiment:

- 20_Cloudy.ipynb
- 80_Cloudy.ipynb
- 100_Cloudy_.ipynb

Run all cells sequentially.

---

# 📌 Key Features

- End-to-end semantic segmentation pipeline
- SWIN-UMAMBA implementation
- Remote sensing image preprocessing
- Multi-cloud experimental analysis
- Automatic proxy mask generation
- Pixel-wise prediction
- Comparative performance evaluation
- Environmental monitoring application

---

# 🌍 Applications

This project can be extended for:

- Coastal monitoring
- Forest conservation
- Climate change studies
- Environmental surveillance
- Land cover mapping
- Wetland monitoring
- Disaster assessment
- Ecological research

---

# 🔮 Future Improvements

Potential future enhancements include:

- Training using manually annotated ground truth masks.
- Incorporating additional Sentinel-2 spectral bands.
- Cloud removal using image restoration techniques.
- Testing on larger geographic regions.
- Comparing SWIN-UMAMBA with U-Net, DeepLabV3+, SegFormer, and Mask2Former.
- Deploying the model as a web application for real-time satellite image analysis.

---

# 📚 Learning Outcomes

Through this project, we gained practical experience in:

- Remote sensing image processing
- Semantic segmentation
- Deep learning model development
- Satellite data preprocessing
- Transformer-based architectures
- Performance evaluation
- Experimental analysis
- Environmental AI applications

---

# 👥 Contributors

Developed as part of an academic deep learning and remote sensing research project.

---

# ⭐ Conclusion

This project demonstrates the effectiveness of the SWIN-UMAMBA architecture for mangrove forest segmentation under varying cloud cover conditions. By evaluating performance across 20%, 80%, and 100% cloud scenarios, the study highlights the challenges posed by cloud interference in satellite imagery while providing a scalable deep learning pipeline for future environmental monitoring and conservation applications.
