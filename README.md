# Histogram-of-an-images
## Aim
To obtain a histogram for finding the frequency of pixels in an Image with pixel values ranging from 0 to 255. Also write the code using OpenCV to perform histogram equalization.

## Software Required:
Anaconda - Python 3.7

## Algorithm:
### Step1:
Read the gray and color image using imread()

### Step2:
Print the image using imshow().



### Step3:
Use calcHist() function to mark the image in graph frequency for gray and color image.

### step4:
Use calcHist() function to mark the image in graph frequency for gray and color image.

### Step5:
The Histogram of gray scale image and color image is shown.


## Program:
```
# Developed By: YUVARAJ V
# Register Number: 212223230252
```
```python
import cv2
import numpy as np
import matplotlib.pyplot as plt

## Find the histogram of gray scale image and color image channels

clr_img = cv2.imread('tiger.png')
clr_img = cv2.cvtColor(clr_img, cv2.COLOR_BGR2RGB)

gray_img = cv2.imread('tiger.png', cv2.IMREAD_GRAYSCALE)

plt.figure(figsize = (16,8))
plt.subplot(221); plt.imshow(gray_img, cmap = 'gray'); plt.title('Gray Image')
plt.subplot(222); plt.imshow(clr_img,); plt.title('Color Image')

# histogram of 'r' channel of color image
color_hist = cv2.calcHist([clr_img], [0], None, [256], [0, 256]) # rgb_img -- r(0) g(1) b(2)

# histogram of gray image
gray_hist = cv2.calcHist([gray_img], [0], None, [256], [0, 256])


## Display the histogram of gray scale image and any one channel histogram from color image

# gray image
plt.figure(figsize=(6, 4))
plt.title("Gray Image Histogram")
plt.xlabel("Intensity (0-255)")
plt.ylabel("Frequency")
plt.plot(gray_hist, color='black')
plt.xlim([0, 256])
plt.show()

# color image
plt.figure(figsize=(6, 4))
plt.title("Color Image Histogram")
plt.xlabel("Intensity (0-255)")
plt.ylabel("Frequency")
plt.plot(gray_hist, color='r')
plt.xlim([0, 256])
plt.show()



## Perform histogram equalization of the image. 

# Display the images.
img_eq = cv2.equalizeHist(gray_img)

hist_equalized = cv2.calcHist([img_eq], [0], None, [256], [0, 256])

plt.figure(figsize = (16,8))
plt.subplot(221); plt.imshow(gray_img, cmap = 'gray'); plt.title('Original Gray Image')
plt.subplot(222); plt.imshow(img_eq, cmap = 'gray'); plt.title('Equalized Image')

plt.figure(figsize=(6, 4))
plt.title("Equalized Image Histogram")
plt.xlabel("Intensity (0-255)")
plt.ylabel("Frequency")
plt.plot(hist_equalized, color='black')
plt.xlim([0, 256])
plt.show()

```
# Output:

## 1) Input Grayscale Image and Color Image
<img width="1394" height="494" alt="image" src="https://github.com/user-attachments/assets/445bd8a6-dd7d-4742-bdef-d1fb4d4d41ce" />



## 2) Histogram of Grayscale Image and any channel of Color Image

### i) Gray Image Histogram
<img width="862" height="507" alt="image" src="https://github.com/user-attachments/assets/502066b2-a4df-4fcf-b019-d73a79a96add" />


### ii) Color Image Histogram (Red Channel)
<img width="898" height="517" alt="image" src="https://github.com/user-attachments/assets/15fff9b7-d960-4199-a395-92a7af139e7b" />



## 3) Histogram Equalization of Grayscale Image.
   
### i) Equalized Image

<img width="1386" height="492" alt="image" src="https://github.com/user-attachments/assets/e3fd5ec5-3486-47fb-9c01-87458418f359" />


### ii) Equalization Histogram
<img width="834" height="527" alt="image" src="https://github.com/user-attachments/assets/3708ec73-2ef4-4508-b20a-96d4e9650dcd" />


## Result: 
Thus the histogram for finding the frequency of pixels in an image with pixel values ranging from 0 to 255 is obtained. Also,histogram equalization is done for the gray scale image using OpenCV.
