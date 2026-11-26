# DIPT-Ex-9
# Implementation of Erosion and Dilation Using OpenCV
# Aim
To write a Python program using OpenCV to perform morphological operations such as Erosion and Dilation on an image.

The program performs the following operations:

Image Erosion

Image Dilation

# Software Used
Anaconda – Python 3.7

Jupyter Notebook / VS Code

OpenCV (cv2)

NumPy

Matplotlib

# Algorithm

# Step 1:
Import the required libraries: OpenCV, NumPy, and Matplotlib.

# Step 2:
Create a blank image using NumPy.

# Step 3:
Insert text onto the image using OpenCV's text drawing function.

# Step 4:
Display the original image.

# Step 5:
Create a structuring element (kernel) of suitable size.

# Step 6: Image Erosion
Apply the erosion operation using the created kernel.
Remove pixels from the boundaries of foreground objects.
Display the eroded image.

# Step 7: Image Dilation
Apply the dilation operation using the same kernel.
Add pixels to the boundaries of foreground objects.
Display the dilated image.
# Step 8:
Compare the original, eroded, and dilated images.

Developed By
Name: Kanishka V

Register No: 212224100030

# PROGRAMM
# Original Image
```
import cv2
import numpy as np
import matplotlib.pyplot as plt

image = np.zeros((300, 600), dtype=np.uint8)

cv2.putText(
    image,
    "Nishma Sherin.K",
    (50, 160),
    cv2.FONT_HERSHEY_SIMPLEX,
    1.2,
    255,
    3
)

kernel = np.ones((5, 5), np.uint8)

eroded = cv2.erode(image, kernel, iterations=1)

dilated = cv2.dilate(image, kernel, iterations=1)

plt.figure(figsize=(8, 4))
plt.imshow(image, cmap="gray")
plt.title("Input Image")
plt.axis("off")
plt.show()
```
# Erosion
```
plt.figure(figsize=(8, 4))
plt.imshow(eroded, cmap="gray")
plt.title("Eroded Image")
plt.axis("off")
plt.show()
```
# Dilation
```
plt.figure(figsize=(8, 4))
plt.imshow(dilated, cmap="gray")
plt.title("Dilated Image")
plt.axis("off")
plt.show()
```
# Comparison of all three
```
plt.figure(figsize=(12, 4))

plt.subplot(1, 3, 1)
plt.imshow(image, cmap="gray")
plt.title("Input image")
plt.axis("off")

plt.subplot(1, 3, 2)
plt.imshow(eroded, cmap="gray")
plt.title("Eroded image")
plt.axis("off")

plt.subplot(1, 3, 3)
plt.imshow(dilated, cmap="gray")
plt.title("Dilated image")
plt.axis("off")

plt.show()
```
# output:

# Input image:

<img width="765" height="394" alt="image" src="https://github.com/user-attachments/assets/e7f62e2a-6ad8-441f-9758-75c952917938" />


# erosion:

<img width="780" height="390" alt="image" src="https://github.com/user-attachments/assets/2fbb2c6f-1961-4bef-a723-f6f408596c72" />


# Dilation:

<img width="736" height="390" alt="image" src="https://github.com/user-attachments/assets/a1ef7bc4-da63-427f-99c7-e04731661d18" />


# comparison of all three:

<img width="542" height="97" alt="image" src="https://github.com/user-attachments/assets/acad3a31-9ac4-446d-9766-64942f0e8237" />


# Result:
Thus, the morphological operations Erosion and Dilation are successfully implemented using OpenCV.
