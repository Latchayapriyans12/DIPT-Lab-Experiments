# Experiment 09: Morphological Image Processing Using Erosion and Dilation

**Name:** Latchaya Priyan S  
**Register Number:** 212224230139

## Aim

To perform morphological image processing operations such as erosion and dilation on text, images, and selected regions using OpenCV.

## Software Requirements

- Python
- OpenCV (`cv2`)
- NumPy
- Matplotlib
- Jupyter Notebook

## Input

- A blank image containing the text `LATCHAYA PRIYAN S`
- `dro.png` – input image for morphological operations

## Theory

### 1. Erosion

Erosion is a morphological operation that shrinks the foreground objects in an image. It removes pixels from the boundaries of objects based on a structuring element (kernel).

### 2. Dilation

Dilation is a morphological operation that expands the foreground objects in an image. It adds pixels to the boundaries of objects based on a structuring element (kernel).

### 3. Kernel

A kernel is a small matrix used to perform morphological operations. In this experiment, 3×3 and 5×5 kernels are used.

---

## Part 1: Erosion and Dilation on Text Image

### Algorithm

1. Import OpenCV, NumPy, and Matplotlib.
2. Create a blank image of size 500×500.
3. Add the text `LATCHAYA PRIYAN S` using `cv2.putText()`.
4. Create a 3×3 kernel using `np.ones()`.
5. Apply erosion using `cv2.erode()`.
6. Apply dilation using `cv2.dilate()`.
7. Display the original, eroded, and dilated images.

### Python Program

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt

# Create a blank image
image = np.zeros((500, 500, 3), dtype=np.uint8)

# Add text on the image
font = cv2.FONT_HERSHEY_SIMPLEX
cv2.putText(image, 'LATCHAYA PRIYAN S', (100, 250),
            font, 1, (255, 255, 255), 2, cv2.LINE_AA)

# Display the input image
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))
plt.title("Input Image with Text")
plt.axis('off')

# Create a 3x3 kernel
kernel = np.ones((3, 3), np.uint8)

# Apply erosion
eroded_image = cv2.erode(image, kernel, iterations=1)

# Display eroded image
plt.imshow(cv2.cvtColor(eroded_image, cv2.COLOR_BGR2RGB))
plt.title("Eroded Image")
plt.axis('off')

# Apply dilation
dilated_image = cv2.dilate(image, kernel, iterations=1)

# Display dilated image
plt.imshow(cv2.cvtColor(dilated_image, cv2.COLOR_BGR2RGB))
plt.title("Dilated Image")
plt.axis('off')
```

---

## Part 2: Erosion and Dilation on Original Image

### Algorithm

1. Import the required libraries.
2. Read the input image `dro.png`.
3. Convert the image from BGR to RGB.
4. Convert the RGB image into grayscale.
5. Convert the grayscale image into a binary image using thresholding.
6. Create a 5×5 kernel.
7. Apply erosion using `cv2.erode()`.
8. Apply dilation using `cv2.dilate()`.
9. Display the original, binary, erosion, and dilation images.

### Python Program

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt

# Load original image
img = cv2.imread("dro.png")

# Convert image to RGB
img = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)

# Convert to grayscale
gray = cv2.cvtColor(img, cv2.COLOR_RGB2GRAY)

# Convert to binary image
ret, binary = cv2.threshold(
    gray, 127, 255, cv2.THRESH_BINARY
)

# Create kernel
kernel = np.ones((5, 5), np.uint8)

# Apply erosion
erosion = cv2.erode(binary, kernel, iterations=1)

# Apply dilation
dilation = cv2.dilate(binary, kernel, iterations=1)

# Display results
titles = ["Original Image", "Binary Image",
          "Erosion", "Dilation"]

images = [img, binary, erosion, dilation]

plt.figure(figsize=(12, 8))

for i in range(4):
    plt.subplot(2, 2, i + 1)

    if i == 0:
        plt.imshow(images[i])
    else:
        plt.imshow(images[i], cmap="gray")

    plt.title(titles[i])
    plt.axis("off")

plt.tight_layout()
plt.show()
```

---

## Part 3: Erosion and Dilation on Selected Region

### Algorithm

1. Read the input image `dro.png`.
2. Convert the image into RGB and grayscale formats.
3. Convert the grayscale image into a binary image using thresholding.
4. Select a region of interest (ROI) using the coordinates `x=100`, `y=100`, `w=250`, and `h=200`.
5. Extract the selected region from the binary image.
6. Create a 5×5 kernel.
7. Apply erosion only to the selected region.
8. Apply dilation only to the selected region.
9. Draw a rectangle around the selected region.
10. Display the original image, selected region, erosion result, and dilation result.

### Python Program

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt

# Load image
img = cv2.imread("dro.png")
img = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)

# Convert to grayscale
gray = cv2.cvtColor(img, cv2.COLOR_RGB2GRAY)

# Convert to binary
ret, binary = cv2.threshold(
    gray, 127, 255, cv2.THRESH_BINARY
)

# Select a part of the image
x, y, w, h = 100, 100, 250, 200

# Extract selected region
roi = binary[y:y+h, x:x+w]

# Create kernel
kernel = np.ones((5, 5), np.uint8)

# Apply erosion only to selected region
erosion_part = binary.copy()
erosion_part[y:y+h, x:x+w] = cv2.erode(
    roi, kernel, iterations=1
)

# Apply dilation only to selected region
dilation_part = binary.copy()
dilation_part[y:y+h, x:x+w] = cv2.dilate(
    roi, kernel, iterations=1
)

# Mark selected region
marked = img.copy()
cv2.rectangle(marked, (x, y), (x+w, y+h),
              (255, 0, 0), 3)

# Display results
titles = [
    "Original Image",
    "Selected Region",
    "Erosion on Selected Part",
    "Dilation on Selected Part"
]

images = [
    marked,
    roi,
    erosion_part,
    dilation_part
]

plt.figure(figsize=(12, 8))

for i in range(4):
    plt.subplot(2, 2, i+1)

    if i == 0:
        plt.imshow(images[i])
    else:
        plt.imshow(images[i], cmap="gray")

    plt.title(titles[i])
    plt.axis("off")

plt.tight_layout()
plt.show()
```

---

## Important OpenCV Functions

| Function | Purpose |
|---|---|
| `cv2.putText()` | Adds text to an image |
| `np.zeros()` | Creates a blank image |
| `np.ones()` | Creates a kernel |
| `cv2.erode()` | Performs erosion |
| `cv2.dilate()` | Performs dilation |
| `cv2.cvtColor()` | Converts image color spaces |
| `cv2.threshold()` | Converts grayscale into a binary image |
| `cv2.rectangle()` | Draws a rectangle around a selected region |
| `plt.imshow()` | Displays an image |
| `plt.subplot()` | Displays multiple images in a grid |

## Output

<img width="497" height="792" alt="image" src="https://github.com/user-attachments/assets/f1192b6a-fd2e-40ad-94ca-ad42a19fd8d7" />
<img width="473" height="390" alt="image" src="https://github.com/user-attachments/assets/dea1fa31-2f40-48b1-b17f-a5f29dd447a3" />
<img width="413" height="392" alt="image" src="https://github.com/user-attachments/assets/bd1df908-e337-4cf9-8873-887e53674495" />
<img width="428" height="388" alt="image" src="https://github.com/user-attachments/assets/4249ae6b-4088-4c4b-940b-3f0410e0723e" />

<img width="745" height="615" alt="image" src="https://github.com/user-attachments/assets/e0335f95-d7a9-4dd8-9488-f9178d2da814" />
<img width="742" height="606" alt="image" src="https://github.com/user-attachments/assets/de807479-aebb-422a-98db-9cea4cdffabc" />

## Result

Thus, morphological image processing operations, namely erosion and dilation, were successfully performed on text, an original image, and a selected region using OpenCV.

---

