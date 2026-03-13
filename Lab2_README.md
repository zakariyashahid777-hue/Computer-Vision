# Lab 2 – Image Enhancement & Edge Detection

## 📌 Objective

Improve the visual quality of chest X-ray images and detect structural edges using:
- **Global Histogram Equalization**
- **CLAHE** (Contrast Limited Adaptive Histogram Equalization)
- **Canny Edge Detection**

---

## 📁 Files

| File | Description |
|------|-------------|
| `lab2_enhancement.py` | Main Python script |
| `Lab2_Report.pdf` | Lab report with results and analysis |

---

## 🧪 Techniques Used

### 1. Global Histogram Equalization
Redistributes pixel intensities across the full range to improve global contrast.
```python
eq_img = cv2.equalizeHist(img)
```
Works well for uniformly dark or bright images but can over-amplify noise.

### 2. CLAHE (Adaptive Histogram Equalization)
Applies histogram equalization locally in small tiles with a contrast limit to avoid noise amplification.
```python
clahe = cv2.createCLAHE(clipLimit=2.0, tileGridSize=(8, 8))
clahe_img = clahe.apply(img)
```
Preferred over global equalization for medical images due to better local contrast.

### 3. Canny Edge Detection
Detects edges by finding areas of rapid intensity change, using Gaussian blur to reduce noise first.
```python
blurred = cv2.GaussianBlur(img, (5, 5), 0)
edges = cv2.Canny(blurred, 50, 150)
```

---

## ▶️ How to Run

```bash
pip install opencv-python-headless matplotlib numpy
python lab2_enhancement.py
```

When prompted, enter the path to a grayscale X-ray image.

---

## 📊 Output

The script displays a 2×2 grid showing:

1. Original X-ray
2. Global Histogram Equalization
3. CLAHE (Adaptive Histogram)
4. Canny Edge Detection

---

## 📦 Dependencies

- `opencv-python-headless`
- `matplotlib`
- `numpy`
