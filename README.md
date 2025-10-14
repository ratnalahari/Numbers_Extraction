# 🧾 Numbers Extraction
This project focuses on extracting and recognizing numbers from scanned handwritten or printed documents using **computer vision** and **machine learning** techniques.

---

## 🔍 Project Overview

The main process of the project is as follows:

1. **Input Image (Scanned Paper)**  
   - A scanned image containing handwritten or printed numbers is provided as input.

2. **Preprocessing**  
   - The image is converted to **grayscale**.  
   - **Thresholding**, **erosion**, and **dilation** operations are applied using OpenCV to remove noise and enhance the clarity of digits.

3. **Contour Detection**  
   - Contours are detected in the processed image to identify the regions that contain digits.  
   - Bounding boxes are drawn around each detected digit.

4. **Digit Extraction and Resizing**  
   - Each detected digit is cropped and resized to a fixed size (28×28 pixels) to maintain consistency for model input.

5. **Feature Extraction (HOG)**  
   - **Histogram of Oriented Gradients (HOG)** is used to extract important visual features from each digit.  
   - These features help the model identify the shape and structure of digits more accurately.

6. **Model Training**  
   - Different models such as **KNN**, **SVM**, and **CNN** are trained on a **custom handwritten digit dataset**.  
   - Each model learns to recognize digits based on extracted features.

7. **Digit Recognition**  
   - The trained model predicts the digit in each detected bounding box.  
   - The recognized digits are displayed on the original image with labels.

8. **Output Generation**  
   - The final results include:
     - An image with recognized digits and bounding boxes.  
     - A clean image containing only the extracted digits.  
     - An Excel file listing each recognized digit with its **(X, Y)** coordinates.

---

## 🎯 Summary

In short, this project takes a **scanned paper**, processes it to **detect and extract digits**, uses **machine learning or deep learning models** to **recognize each number**, and finally **saves the recognized results visually and in an Excel file**.
