# Experiment 11 – Implementation of Huffman Coding Algorithm for Text and Image Compression

**Name:** Latchaya Priyan S  
**Register Number:** 212224230139  
**Department:** Artificial Intelligence and Data Science  
**College:** Saveetha Engineering College

## Aim

To implement the Huffman Coding algorithm for text and grayscale image compression by assigning variable-length binary codes based on the frequency of characters and pixel values.

## Software Requirements

- Python 3
- Jupyter Notebook
- OpenCV
- NumPy
- Matplotlib

## Theory

Huffman Coding is a lossless data compression technique that reduces the number of bits required to represent data.

It assigns:
- Shorter binary codes to frequently occurring characters or pixel values.
- Longer binary codes to less frequently occurring characters or pixel values.

A Huffman Tree is constructed using the frequency of each symbol. The tree is traversed to generate unique binary codes.

### Huffman Coding Steps

1. Calculate the frequency of each character or pixel value.
2. Create nodes based on their frequencies.
3. Select the two nodes with the lowest frequencies.
4. Combine them into a new node.
5. Repeat until a single Huffman Tree is formed.
6. Traverse the tree to generate binary codes.
7. Encode the input data using the generated codes.

## Part 1 – Huffman Coding for Text

### Algorithm

1. Initialize the input string as `"huffman coding"`.
2. Calculate the frequency of each character.
3. Create tree nodes for each character.
4. Sort nodes according to frequency.
5. Combine the two nodes with the lowest frequencies.
6. Repeat until the Huffman Tree is created.
7. Generate binary codes by traversing the tree.
8. Display the characters and their corresponding Huffman codes.

### Python Code

```python
# Step 1: Get the input string
input_string = "huffman coding"

# Step 2: Calculate character frequencies
frequency = {}

for char in input_string:
    if char in frequency:
        frequency[char] += 1
    else:
        frequency[char] = 1

# Step 3: Create tree nodes
nodes = [[char, freq] for char, freq in frequency.items()]

# Step 4: Build Huffman Tree
while len(nodes) > 1:

    nodes = sorted(nodes, key=lambda x: x[1])

    left = nodes.pop(0)
    right = nodes.pop(0)

    new_node = [[left, right], left[1] + right[1]]
    nodes.append(new_node)

huffman_tree = nodes[0]

# Step 5: Generate Huffman Codes
huffman_codes = {}

def generate_codes(tree, code=""):

    if isinstance(tree[0], str):
        huffman_codes[tree[0]] = code
    else:
        generate_codes(tree[0][0], code + "0")
        generate_codes(tree[0][1], code + "1")

generate_codes(huffman_tree)

# Step 6: Display Huffman Codes
print("Character | Huffman Code")
print("-------------------------")

for char, code in huffman_codes.items():
    print(f"    {char}    |    {code}")
```

## Part 2 – Huffman Coding for Image Compression

### Algorithm

1. Import the required libraries.
2. Read the input image in grayscale using OpenCV.
3. Convert the image into a one-dimensional pixel array.
4. Calculate the frequency of each pixel intensity.
5. Create Huffman Tree nodes using pixel frequencies.
6. Combine the two nodes with the lowest frequencies repeatedly.
7. Generate binary codes for each pixel value.
8. Encode the image using the generated Huffman codes.
9. Calculate the original image size and encoded data size.
10. Calculate the compression ratio and space-saving percentage.
11. Display the original image and encoding results.

### Python Code

```python
import cv2
import numpy as np
import heapq
from collections import Counter
import matplotlib.pyplot as plt

# STEP 1: READ INPUT IMAGE

img = cv2.imread('mono.png', cv2.IMREAD_GRAYSCALE)

if img is None:
    raise FileNotFoundError("Image not found. Check mono.png filename.")

print("Original Image Dimensions:", img.shape)

pixels = img.flatten()

# STEP 2: CALCULATE PIXEL FREQUENCIES

frequency = Counter(int(pixel) for pixel in pixels)

print("\nPIXEL FREQUENCIES")
print("-----------------")

for pixel, freq in sorted(frequency.items()):
    print("Pixel:", pixel, "Frequency:", freq)

# STEP 3: BUILD HUFFMAN TREE

heap = []
counter = 0

for pixel, freq in frequency.items():
    heapq.heappush(heap, (freq, counter, pixel))
    counter += 1

while len(heap) > 1:

    freq1, _, left = heapq.heappop(heap)
    freq2, _, right = heapq.heappop(heap)

    new_node = (left, right)

    heapq.heappush(
        heap,
        (freq1 + freq2, counter, new_node)
    )

    counter += 1

root = heap[0][2]

# STEP 4: GENERATE HUFFMAN CODES

huffman_codes = {}

def generate_codes(node, code=""):

    if isinstance(node, (int, np.integer)):
        huffman_codes[int(node)] = code if code else "0"

    else:
        left, right = node
        generate_codes(left, code + "0")
        generate_codes(right, code + "1")

generate_codes(root)

print("\nHUFFMAN CODES")
print("-------------")

for pixel, code in sorted(huffman_codes.items()):
    print("Pixel:", pixel, "Code:", code)

# STEP 5: ENCODE IMAGE

encoded_data = ''.join(
    huffman_codes[int(pixel)] for pixel in pixels
)

print("\nIMAGE ENCODING COMPLETED")

# STEP 6: CALCULATE COMPRESSION DETAILS

original_bits = img.size * 8
compressed_bits = len(encoded_data)

compression_ratio = original_bits / compressed_bits

space_saving = (
    (original_bits - compressed_bits) / original_bits
) * 100

print("\nIMAGE COMPRESSION RESULTS")
print("-------------------------")

print("Image Dimensions:", img.shape)
print("Total Pixels:", img.size)
print("Unique Pixel Values:", len(frequency))

print("Original Image Size:", original_bits, "bits")
print("Compressed Data Size:", compressed_bits, "bits")

print("Compression Ratio: {:.2f}:1".format(compression_ratio))
print("Space Saving: {:.2f}%".format(space_saving))

# STEP 7: DISPLAY ORIGINAL IMAGE

plt.figure(figsize=(12, 5))

plt.subplot(1, 2, 1)
plt.imshow(img, cmap='gray')
plt.title("Original Image")
plt.axis('off')

plt.subplot(1, 2, 2)
plt.imshow(img, cmap='gray')
plt.title("Image Used for Huffman Encoding")
plt.axis('off')

plt.tight_layout()
plt.show()

# STEP 8: DISPLAY ENCODED DATA

print("\nFIRST 200 BITS OF ENCODED DATA:")
print(encoded_data[:200])

print("\nTotal Encoded Bits:", len(encoded_data))
```

## Output
<img width="205" height="235" alt="image" src="https://github.com/user-attachments/assets/d6f92c74-1c64-428a-830f-ed20d3e2ad41" />

<img width="393" height="307" alt="image" src="https://github.com/user-attachments/assets/76d5bc80-6103-408c-8972-b8a9c90377d5" />

<img width="917" height="537" alt="image" src="https://github.com/user-attachments/assets/38b2bee8-7522-46a5-9cd0-0a1225d5b7b9" />

## Result

Thus, the Huffman Coding algorithm was implemented successfully for text and grayscale image data. Frequency-based binary codes were generated, and the image compression ratio and space-saving percentage were calculated.

