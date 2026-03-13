# Lab 1 – Image Transformations

## 📌 Objective

Apply fundamental grayscale image transformations to chest X-ray images:
- **Negative Transformation** – invert pixel intensities
- **Log Transformation** – enhance low-intensity details

---

## 📁 Files

| File | Description |
|------|-------------|
| `lab1_transformations.py` | Main Python script |
| `Lab1_Report.pdf` | Lab report with results and analysis |

---

## 🧪 Techniques Used

### 1. Negative Image
Inverts each pixel value using:
```
negative = 255 - pixel_value
```
Useful for revealing fine structures that are hard to see in the original dark image.

### 2. Log Transformation
Compresses the dynamic range of bright pixels and expands dark regions:
```
output = c * log(1 + pixel_value)
```
Implemented using `numpy.log1p` and normalized to [0, 255] with `cv2.normalize`.

---

## ▶️ How to Run

```bash
pip install opencv-python-headless matplotlib numpy kagglehub
python lab1_transformations.py
```

When prompted, enter the path to a grayscale X-ray image (`.png` or `.jpg`).

---

## 📊 Output

The script displays a side-by-side comparison of:

1. Original Image
2. Negative Image
3. Log Transformed Image

---

## 📦 Dependencies

- `opencv-python-headless`
- `matplotlib`
- `numpy`
- `kagglehub` *(optional – for dataset download)*
