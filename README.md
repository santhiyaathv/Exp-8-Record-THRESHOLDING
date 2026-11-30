# EXP-8-THRESHOLDING
# Name : SANTHIYA B
# Reg NO: 212224230247
## Aim
To segment the image using global thresholding, adaptive thresholding and Otsu's thresholding using python and OpenCV.

## Software Required
1. Anaconda - Python 3.7
2. OpenCV

## Algorithm

### Step1:
Load the necessary packages

### Step2:
Read the Image and convert to grayscale
### Step3:
Use Global thresholding to segment the image.

### Step4:
Use Adaptive thresholding to segment the image.

### Step5:
Use Otsu's method to segment the image and display the results.
## Program
## NAME : SANTHIYA B
## REG NO : 212224230247
``` python
import cv2
import matplotlib.pyplot as plt

# Read the Image and convert to grayscale

image=cv2.imread('Q.no.1.jpg')
gray_img=cv2.cvtColor(image,cv2.COLOR_BGR2GRAY)

# Original image

plt.subplot(2,2,1)
plt.imshow(cv2.cvtColor(image,cv2.COLOR_BGR2RGB))
plt.title('Original Image')
plt.axis('off')

# Use Global thresholding to segment the image

_,global_thresholded = cv2.threshold(gray_img, 127, 255, cv2.THRESH_BINARY)

# Use Adaptive thresholding to segment the image

adaptive_thresholded = cv2.adaptiveThreshold(gray_img, 255, cv2.ADAPTIVE_THRESH_GAUSSIAN_C, cv2.THRESH_BINARY, 11, 2)

# Use Otsu's method to segment the image 

_,otsu_thresholded = cv2.threshold(gray_img, 0, 255, cv2.THRESH_BINARY + cv2.THRESH_OTSU)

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
## Original Image

<img width="181" height="247" alt="Screenshot 2026-11-26 140058" src="https://github.com/user-attachments/assets/1701c063-1680-4e3d-aeef-039b8f734623" />



## Global Thresholding
<img width="240" height="296" alt="image" src="https://github.com/user-attachments/assets/6bfebe29-3f08-43bd-93eb-f87327f8c10e" />





## Adaptive Thresholding

<img width="252" height="297" alt="Screenshot 2026-11-26 140138" src="https://github.com/user-attachments/assets/0eebd9ad-7fed-44e2-b045-725c16adce09" />



## Otsu's Method

<img width="210" height="296" alt="Screenshot 2026-11-26 140203" src="https://github.com/user-attachments/assets/eaf5f7be-34c6-4a87-b7ab-74ba2ccd452f" />





## Result
Thus the images are segmented using global thresholding, adaptive thresholding and optimum global thresholding using python and OpenCV.
