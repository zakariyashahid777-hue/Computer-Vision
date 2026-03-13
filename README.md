# 🖼️ Computer Vision

A collection of hands-on computer vision labs using Python, OpenCV, and NumPy, applied to medical imaging (NIH Chest X-Ray dataset).

---

## 📚 Contents

| Lab | Topic | Key Techniques |
|-----|-------|---------------|
| [Lab 1](./Lab1/README.md) | Image Transformations | Negative image, Log transformation |
| [Lab 2](./Lab2/README.md) | Image Enhancement & Edge Detection | Histogram Equalization, CLAHE, Canny Edge Detection |

---

## 🗂️ Repository Structure

```
Computer Vision/
│
├── README.md               ← You are here
│
├── Lab1/
│   ├── README.md
│   ├── lab1_transformations.py
│   └── Lab1_Report.pdf
│
└── Lab2/
    ├── README.md
    ├── lab2_enhancement.py
    └── Lab2_Report.pdf
```

---

## 🛠️ Requirements

All labs require the following Python packages:

```bash
pip install opencv-python-headless matplotlib numpy
```

For dataset download (Lab 1):
```bash
pip install kagglehub
```

---

## 📦 Dataset

Labs use the **NIH Chest X-Ray Dataset**, a large collection of frontal-view chest X-rays.

- Source: [Kaggle – NIH Chest X-rays](https://www.kaggle.com/datasets/nih-chest-xrays/data)
- Images are 8-bit grayscale PNG files

---

## 👤 Author

> Add your name, course, and institution here.
