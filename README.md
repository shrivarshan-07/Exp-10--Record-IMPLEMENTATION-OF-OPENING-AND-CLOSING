# OPENING-AND-CLOSING-USING-OPENCV

## Aim

To implement Opening and Closing morphological operations using Python and OpenCV.

---

## Software Required

1. Anaconda – Python 3.7
2. Jupyter Notebook / VS Code
3. OpenCV (`cv2`)
4. NumPy
5. Matplotlib

---

## Developed By

- **Name:** SHRIVARSHAN P G
- **Register No:** 212225240146

---

## ⚙️ Algorithm

### Step 1:
Import the necessary packages, including OpenCV, NumPy, and Matplotlib.

### Step 2:
Load the input image using `cv2.imread()`.

### Step 3:
Create a structuring element (kernel) of size 5 × 5 using `cv2.getStructuringElement()`.

### Step 4: Opening Operation

- Apply the Opening operation using `cv2.morphologyEx()`.
- Opening is performed by applying Erosion followed by Dilation.
- It helps remove small foreground noise and unwanted objects.

### Step 5: Closing Operation

- Apply the Closing operation using `cv2.morphologyEx()`.
- Closing is performed by applying Dilation followed by Erosion.
- It helps fill small holes and gaps in foreground objects.

### Step 6:
Convert the original, Opening, and Closing images from BGR to RGB format using `cv2.cvtColor()`.

### Step 7:
Display the original image, Opening result, and Closing result using Matplotlib.

---

## Program

```python
## EXP-10 - IMPLEMENTATION OF EROSION AND DILATION
## Designed By : Shrivarshan P G
## Register No : 212225240146

import cv2
import numpy as np
import matplotlib.pyplot as plt

# Create a blank image
image = np.zeros((500, 500, 3), dtype=np.uint8)

# Add text on the image using cv2.putText
font = cv2.FONT_HERSHEY_SIMPLEX
cv2.putText(image, 'Shrivarshan', (100, 250), font, 1, (255, 255, 255), 2, cv2.LINE_AA)

# Create a simple square kernel (3x3)
kernel = np.ones((3, 3), np.uint8)

# Display the input image
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB for displaying
plt.title("Input Image with Text")
plt.axis('off')


# Convert images from BGR to RGB for Matplotlib
image_rgb = cv2.cvtColor(image, cv2.COLOR_BGR2RGB)
opening_image_rgb = cv2.cvtColor(opening_image, cv2.COLOR_BGR2RGB)
closing_image_rgb = cv2.cvtColor(closing_image, cv2.COLOR_BGR2RGB)

# Opening is erosion followed by dilation
opened_image = cv2.morphologyEx(image, cv2.MORPH_OPEN, kernel)

# Display the result of Opening
plt.imshow(cv2.cvtColor(opened_image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB
plt.title("Opening Operation")
plt.axis('off')

# Closing is dilation followed by erosion
closed_image = cv2.morphologyEx(image, cv2.MORPH_CLOSE, kernel)

# Display the result of Opening
plt.imshow(cv2.cvtColor(opened_image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB
plt.title("Closing Operation")
plt.axis('off')
```

---

## Output

### 1. Original Input Image


<img width="506" height="502" alt="image" src="https://github.com/user-attachments/assets/0ccea4f9-67fa-4897-b393-c7b349bb05e5" />


### 2. Opening Operation



<img width="493" height="505" alt="image" src="https://github.com/user-attachments/assets/eee841cb-5b04-4d21-b466-231179142ab6" />

### 3. Closing Operation


<img width="502" height="506" alt="image" src="https://github.com/user-attachments/assets/369347d3-92a1-466a-b27d-f184c43c50be" />


---

## Result

Thus, the Opening and Closing morphological operations were successfully implemented using Python and OpenCV. Opening helps remove small foreground noise, whereas Closing helps fill small holes and gaps in objects.
