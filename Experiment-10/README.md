# Experiment 10 – Morphological Image Processing (Opening and Closing)

**Name:** Latchaya Priyan S  
**Register Number:** 212224230139  
**Department:** Artificial Intelligence and Data Science  
**College:** Saveetha Engineering College

## Aim

To perform morphological image processing using Opening and Closing operations on images with OpenCV.

## Software Requirements

- Python 3
- Jupyter Notebook
- OpenCV (`cv2`)
- NumPy
- Matplotlib

## Theory

Morphological operations are image processing techniques used to process the shape and structure of objects in an image. They are commonly applied to binary images.

### 1. Opening Operation

- Opening is performed by applying **erosion followed by dilation**.
- It helps remove small noise and unwanted objects from an image.
- It preserves the overall shape of larger objects.

### 2. Closing Operation

- Closing is performed by applying **dilation followed by erosion**.
- It helps fill small holes and gaps in objects.
- It connects nearby objects and closes small breaks.

### Structuring Element (Kernel)

A structuring element is a small matrix used to perform morphological operations.

In this experiment:
- A 3 × 3 kernel is used for the text image.
- A 5 × 5 kernel is used for the tree image.

## Algorithm

1. Import OpenCV, NumPy, and Matplotlib libraries.
2. Create a blank image of size 500 × 500.
3. Add text to the image using `cv2.putText()`.
4. Create a 3 × 3 structuring element.
5. Apply the Opening operation using `cv2.MORPH_OPEN`.
6. Apply the Closing operation using `cv2.MORPH_CLOSE`.
7. Read the tree image in grayscale.
8. Convert the image into a binary image using thresholding.
9. Create a 5 × 5 structuring element.
10. Apply Opening and Closing operations.
11. Display the original, binary, opening, and closing images.

## Python Code

### Part 1 – Create an Image with Text and Apply Opening and Closing

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt

# Create a blank image
image = np.zeros((500, 500, 3), dtype=np.uint8)

# Add text on the image
font = cv2.FONT_HERSHEY_SIMPLEX
cv2.putText(image, 'LATCHAYA PRIYAN S',
            (100, 250), font, 1,
            (255, 255, 255), 2, cv2.LINE_AA)

# Create a 3x3 kernel
kernel = np.ones((3, 3), np.uint8)

# Display input image
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))
plt.title("Input Image with Text")
plt.axis('off')

# Opening: Erosion followed by Dilation
opened_image = cv2.morphologyEx(
    image, cv2.MORPH_OPEN, kernel
)

# Display Opening result
plt.imshow(cv2.cvtColor(opened_image, cv2.COLOR_BGR2RGB))
plt.title("Opening Operation")
plt.axis('off')

# Closing: Dilation followed by Erosion
closed_image = cv2.morphologyEx(
    image, cv2.MORPH_CLOSE, kernel
)
```

### Part 2 – Apply Opening and Closing on Tree Image

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt

# Read the image in grayscale
img = cv2.imread('tree.jpg', 0)

# Convert to binary image
_, binary = cv2.threshold(
    img, 127, 255, cv2.THRESH_BINARY
)

# Define structuring element
kernel = np.ones((5, 5), np.uint8)

# Opening: Erosion followed by Dilation
opening = cv2.morphologyEx(
    binary, cv2.MORPH_OPEN, kernel
)

# Closing: Dilation followed by Erosion
closing = cv2.morphologyEx(
    binary, cv2.MORPH_CLOSE, kernel
)

# Display results
titles = ['Original', 'Binary Image', 'Opening', 'Closing']
images = [img, binary, opening, closing]

plt.figure(figsize=(12, 6))

for i in range(4):
    plt.subplot(1, 4, i + 1)
    plt.imshow(images[i], cmap='gray')
    plt.title(titles[i])
    plt.axis('off')

plt.tight_layout()
plt.show()
```

## Expected Output

<img width="465" height="800" alt="image" src="https://github.com/user-attachments/assets/077ac851-8180-4354-9e42-a970892b0675" />
<img width="430" height="370" alt="image" src="https://github.com/user-attachments/assets/b4171c87-a897-4a90-bd72-4a266286ec2b" />
<img width="392" height="377" alt="image" src="https://github.com/user-attachments/assets/1f7e6bd9-12cd-4a7f-bc25-b59001012127" />

<img width="942" height="420" alt="image" src="https://github.com/user-attachments/assets/011ddd2a-6c19-4544-8acb-a64002928e06" />

## Result

Thus, morphological image processing operations, namely Opening and Closing, were performed successfully using OpenCV. Opening removes small unwanted objects, while Closing fills small holes and gaps in images.

