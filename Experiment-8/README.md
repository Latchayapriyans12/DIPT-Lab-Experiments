# EXPERIMENT-08: IMAGE SEGMENTATION USING THRESHOLDING AND K-MEANS CLUSTERING

## AIM

To perform image segmentation using different thresholding techniques and K-Means clustering using Python and OpenCV.

## SOFTWARE REQUIREMENTS

- Python 3
- Jupyter Notebook
- OpenCV
- NumPy
- Matplotlib

## INSTALLATION

Install the required libraries using the following command:

```bash
pip install opencv-python numpy matplotlib
```

---

# PROGRAM 1: IMAGE SEGMENTATION USING THRESHOLDING TECHNIQUES

## AIM

To segment an image using Global Thresholding, Adaptive Gaussian Thresholding and Otsu's Thresholding.

## ALGORITHM

1. Import OpenCV, NumPy and Matplotlib libraries.
2. Read the input image using OpenCV.
3. Convert the original image into grayscale.
4. Apply Global Thresholding with a threshold value of 127.
5. Apply Adaptive Gaussian Thresholding.
6. Apply Otsu's Thresholding to calculate the optimal threshold automatically.
7. Display the original image and the three segmented images.
8. Compare the segmentation results.

## PROGRAM

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt

# Step 2: Read the image and convert to grayscale
image = cv2.imread('tree.jpg')
gray_image = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)

# Original Image
plt.subplot(2, 2, 1)
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))
plt.title("Original Image")
plt.axis('off')

# Step 3: Global Thresholding
_, global_thresholded = cv2.threshold(
    gray_image, 127, 255, cv2.THRESH_BINARY
)

# Step 4: Adaptive Thresholding
adaptive_thresholded = cv2.adaptiveThreshold(
    gray_image, 255,
    cv2.ADAPTIVE_THRESH_GAUSSIAN_C,
    cv2.THRESH_BINARY, 11, 2
)

# Step 5: Otsu's Thresholding
_, otsu_thresholded = cv2.threshold(
    gray_image, 0, 255,
    cv2.THRESH_BINARY + cv2.THRESH_OTSU
)

# Global Thresholding
plt.subplot(2, 2, 2)
plt.imshow(global_thresholded, cmap='gray')
plt.title("Global Thresholding")
plt.axis('off')

# Adaptive Thresholding
plt.subplot(2, 2, 3)
plt.imshow(adaptive_thresholded, cmap='gray')
plt.title("Adaptive Thresholding")
plt.axis('off')

# Otsu's Method
plt.subplot(2, 2, 4)
plt.imshow(otsu_thresholded, cmap='gray')
plt.title("Otsu's Method")
plt.axis('off')

# Show the plot
plt.tight_layout()
plt.show()
```

## OUTPUT

<img width="571" height="462" alt="image" src="https://github.com/user-attachments/assets/63261e9b-b3d8-4c19-bbe3-484da4f1a3ff" />

---

# PROGRAM 2: COLOR IMAGE SEGMENTATION USING K-MEANS CLUSTERING

## AIM

To perform color image segmentation using K-Means clustering in Lab color space with different cluster values and color palettes.

## ALGORITHM

1. Import the required libraries.
2. Read the input image using OpenCV.
3. Convert the image from BGR to RGB color space.
4. Resize the image to 400 × 400 pixels.
5. Convert the RGB image into Lab color space.
6. Reshape the image pixels into a two-dimensional array.
7. Apply K-Means clustering with K values of 5, 6 and 7.
8. Assign different RGB color palettes to the clusters.
9. Generate four different color segmentation results.
10. Display the segmented images and original image.

## PROGRAM

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt

# Load original image
img = cv2.imread("tree.jpg")

if img is None:
    print("Image not found!")
    exit()

# Convert BGR to RGB
img = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)

# Resize image
img = cv2.resize(img, (400, 400))

# Convert image to Lab color space
lab = cv2.cvtColor(img, cv2.COLOR_RGB2LAB)

# Prepare pixel data
pixels = lab.reshape((-1, 3)).astype(np.float32)

# Four different color palettes (RGB)
palettes = [
    [[255, 0, 0], [255, 255, 0], [0, 255, 255],
     [0, 0, 255], [255, 0, 255]],

    [[255, 0, 0], [0, 255, 0], [0, 0, 255],
     [255, 255, 0], [255, 0, 255], [0, 255, 255]],

    [[255, 0, 0], [255, 255, 0], [0, 255, 255],
     [0, 255, 0], [0, 0, 255], [255, 0, 255],
     [255, 255, 255]],

    [[255, 0, 0], [0, 255, 0], [0, 0, 255],
     [255, 255, 0], [255, 0, 255]]
]

cluster_values = [5, 6, 7, 5]

titles = [
    "Color Segmentation 1",
    "Color Segmentation 2",
    "Color Segmentation 3",
    "Color Segmentation 4"
]

results = []

for i, k in enumerate(cluster_values):

    # Apply K-Means clustering
    criteria = (
        cv2.TERM_CRITERIA_EPS + cv2.TERM_CRITERIA_MAX_ITER,
        100, 0.2
    )

    _, labels, centers = cv2.kmeans(
        pixels, k, None, criteria,
        10, cv2.KMEANS_PP_CENTERS
    )

    # Assign different colors to clusters
    palette = np.array(palettes[i], dtype=np.uint8)

    segmented = palette[labels.flatten()]

    segmented = segmented.reshape(img.shape)

    results.append(segmented)

# Display four colorful results
plt.figure(figsize=(12, 9))

for i in range(4):
    plt.subplot(2, 2, i + 1)
    plt.imshow(results[i])
    plt.title(titles[i])
    plt.axis("off")

plt.tight_layout()
plt.show()

# Display original image
plt.figure(figsize=(5, 5))
plt.imshow(img)
plt.title("Original Flower Image")
plt.axis("off")
plt.show()
```

## OUTPUT 

<img width="630" height="828" alt="image" src="https://github.com/user-attachments/assets/37ae950d-0422-4b1a-b09d-9be3bbbf49bb" />



---

# RESULT

Thus, image segmentation was successfully performed using Global Thresholding, Adaptive Gaussian Thresholding, Otsu's Thresholding and K-Means Clustering. Different segmentation results were obtained using multiple thresholding techniques and color palettes.

---

