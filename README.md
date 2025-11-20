# Implementation_of_Filters_and_Edge_detection
## Aim

To implement and compare different Image Filters (Smoothing and Sharpening) along with major Edge Detection Algorithms (Sobel, Canny) using Python and OpenCV.

## Software Required

1. Anaconda - Python 3.x
2. OpenCV
3. Matplotlib
4. NumPy

## Features

- **Smoothing Filters**: Implements Gaussian and Median filters to effectively reduce image noise.

- **Sharpening Filters**: Demonstrates the use of the Laplacian filter for enhancing image edges and details.

- **Sobel Edge Detector**: Calculates image gradients to detect edges, emphasizing horizontal ($G_x$) and vertical ($G_y$) changes.

- **Canny Edge Detector**: A multi-stage optimal edge detection algorithm that produces clean, single-pixel-wide edges.

## Algorithm:

### Step 1: Load and Preprocess Image

Load the input image in grayscale mode. Grayscale simplifies processing for filtering and gradients.

### Step 2: Apply Gaussian Smoothing

Apply the Gaussian Filter to the image using a defined kernel to reduce overall noise and blur.

### Step 3: Apply Median Filtering

Apply the Median Filter to effectively remove impulse or "salt-and-pepper" noise from the image.

### Step 4: Implement Edge Detection (Canny)

Apply the Canny Edge Detector using thresholds for accurate and robust edge identification. [Image showing the steps of the Canny Edge Detection algorithm]

### Step 5: Implement Sobel and Laplacian

Apply the Sobel and Laplacian operators to the image to calculate gradient magnitude and second-order derivatives.

### Step 6: Display and Compare Results

Display all resulting filtered and edge-detected images for a thorough visual comparison and analysis.
