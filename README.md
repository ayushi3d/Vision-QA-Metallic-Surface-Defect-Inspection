# Vision-QA-Metallic-Surface-Defect-Inspection
Deep learning-based metallic surface defect detection and quality grading using ResNet18, OpenCV and ONNX.
# Vision_QA — Automated Metallic Surface Defect Inspection & Quality Grading

## Overview

Vision_QA is a deep learning-based visual inspection project designed to identify surface defects in metallic components and assist in automated quality grading.

The project integrates image preprocessing, ResNet18-based defect classification, Grad-CAM visualization, and defect-region estimation to generate an inspection report.

It explores the application of computer vision and explainable AI in smart manufacturing and automated quality inspection.

## Key Features

- **Defect Classification:** Uses a ResNet18-based deep learning model to classify metallic surface images.
- **Image Enhancement:** Applies CLAHE (Contrast Limited Adaptive Histogram Equalization) using OpenCV.
- **Explainable AI:** Uses Grad-CAM to visualize image regions influencing model predictions.
- **Defect Localization:** Applies thresholding and contour detection to estimate defect regions.
- **Quality Grading:** Generates PASS, HOLD (REWORK), or REJECT (SCRAP) decisions using programmed inspection rules.
- **Interactive Interface:** Uses Gradio for image-based inspection and result visualization.
- **ONNX Export:** Exports the trained classification model for portable inference.

## System Workflow

```text
Metallic Surface Image
          |
          v
Image Preprocessing
     (OpenCV + CLAHE)
          |
          v
ResNet18 Classification
          |
          v
Predicted Defect Class
          |
          v
Grad-CAM Visualization
          |
          v
Defect Region Estimation
  (Thresholding + Contours)
          |
          v
Quality Grading
          |
          v
Inspection Report
(PASS / HOLD / REJECT)
```

## Sample Inspection Output

The following screenshot demonstrates the inspection interface processing a metallic surface image containing a visible crack.

![Vision_QA Inspection Demo](Images/inspection_demo.png)

The interface provides:
- Original metallic surface image.
- Defect localization visualization.
- Grad-CAM heatmap.
- Inspection results through the interactive interface.

## Technology Stack

| Technology | Application |
|---|---|
| Python | Main programming language |
| PyTorch | Deep learning framework |
| ResNet18 | Image classification |
| OpenCV | Image processing |
| CLAHE | Contrast enhancement |
| Grad-CAM | Explainable AI |
| NumPy | Numerical computation |
| Gradio | Interactive interface |
| ONNX | Model export and inference |

## Quality Grading Logic

The implemented inspection logic produces three possible decisions:

| Decision | Interpretation |
|---|---|
| PASS | Component approved by the implemented inspection rules |
| HOLD → REWORK | Component requires further inspection or rework |
| REJECT → SCRAP | Component meets the programmed rejection conditions |

These are prototype decision rules and should not be interpreted as certified industrial quality standards.

## Model Export

The trained PyTorch classification model is exported to ONNX format.

The ONNX model represents the classification network. Image preprocessing, Grad-CAM generation, defect-area estimation, and quality grading are handled separately by the Python application.

## Repository Structure

```text
Vision-QA-Metallic-Surface-Defect-Inspection/
│
├── README.md
├── requirements.txt
│
├── Models/
│   └── VISION_QA.onnx
│
├── Notebooks/
│   └── VISIO_QA.ipynb
│
└── Images/
    └── inspection_demo.png
```

## Applications

- Automated visual inspection of metallic components.
- Surface defect screening.
- Manufacturing quality control.
- Explainable AI-assisted inspection.
- Computer vision applications in smart manufacturing.

## Limitations

- Model predictions depend on training data and image quality.
- Grad-CAM provides approximate visual explanations rather than precise physical defect boundaries.
- Defect-area estimation depends on image calibration and threshold selection.
- Quality grading thresholds require validation against real industrial inspection standards.
- ONNX export alone does not establish real-world model accuracy.

## Future Scope

- Validation using additional industrial surface images.
- Performance evaluation using classification metrics.
- Improved defect localization and area estimation.
- Real-time camera-based inspection.
- Deployment on edge computing devices.

## Project Focus

**Deep Learning | Computer Vision | Explainable AI | Quality Inspection | Smart Manufacturing**
