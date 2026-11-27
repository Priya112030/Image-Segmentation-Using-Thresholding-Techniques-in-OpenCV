# EXP-08 : Image-Segmentation-Using-Thresholding-Techniques-in-OpenCV
### Name : Priya B
### Reg no : 212224230208

## Aim

To segment an image using Global Thresholding, Adaptive Thresholding, and Otsu's Thresholding techniques using Python and OpenCV.

The program performs the following operations:

Global Thresholding

Adaptive Thresholding

Otsu's Thresholding

## Software Used

Anaconda – Python 3.7

Jupyter Notebook / VS Code

OpenCV (cv2)

NumPy

Matplotlib

## Algorithm

Step 1:

Import the required libraries: OpenCV, NumPy, and Matplotlib.

Step 2:

Load the input image using OpenCV.

Step 3:

Convert the input image into grayscale format.

Step 4: Global Thresholding

Select a fixed threshold value.

Apply thresholding to separate foreground and background pixels.

Display the thresholded image.

Step 5: Adaptive Thresholding

Compute threshold values for small regions of the image.

Apply Adaptive Mean Thresholding.

Apply Adaptive Gaussian Thresholding.

Display the segmented images.

Step 6: Otsu's Thresholding

Automatically determine the optimal threshold value.

Apply Otsu's thresholding technique.

Display the segmented image.

Step 7:

Compare the results obtained from Global, Adaptive, and Otsu's thresholding methods.

## Program
```
import cv2
import numpy as np
import matplotlib.pyplot as plt

# Step 2: Read the image and convert to grayscale
image = cv2.imread('pic2.jpeg')  # Replace with your image file path
gray_image = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)  # Convert to grayscale

# Original Image
plt.subplot(2, 2, 1)
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  # Convert from BGR to RGB for display
plt.title("Original Image")
plt.axis('off')

# Step 3: Use Global Thresholding to segment the image
# Apply global thresholding with a threshold value of 127
_, global_thresholded = cv2.threshold(gray_image, 127, 255, cv2.THRESH_BINARY)

# Step 4: Use Adaptive Thresholding to segment the image
# Apply adaptive thresholding using Gaussian method
adaptive_thresholded = cv2.adaptiveThreshold(gray_image, 255, cv2.ADAPTIVE_THRESH_GAUSSIAN_C, cv2.THRESH_BINARY, 11, 2)

# Step 5: Use Otsu's method to segment the image
# Apply Otsu's method for optimal thresholding
_, otsu_thresholded = cv2.threshold(gray_image, 0, 255, cv2.THRESH_BINARY + cv2.THRESH_OTSU)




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
## Output


<img width="172" height="227" alt="image" src="https://github.com/user-attachments/assets/ef151125-0b8a-44b9-b23e-45b3ed03c153" />


<img width="222" height="262" alt="image" src="https://github.com/user-attachments/assets/71510b1c-194b-434d-8977-9e2d8ea674fc" />


<img width="225" height="265" alt="image" src="https://github.com/user-attachments/assets/12b48085-82c3-49f0-b7ec-3710fce7f4f3" />


<img width="196" height="265" alt="image" src="https://github.com/user-attachments/assets/5054e149-6341-42ad-b4ee-24ca126c0acc" />


## Result
Thus, image segmentation is successfully performed using Global Thresholding, Adaptive Thresholding, and Otsu's Thresholding techniques in OpenCV.
