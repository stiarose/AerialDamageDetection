# 🛰 Aerial Damage Detection (CIA 2 Project)

## 📌 Project Overview
This project applies **image processing techniques** using Python, OpenCV, and NumPy to detect cracks/damages in aerial road images.

### 🔍 Steps Performed
1. Convert the aerial image to grayscale  
2. Apply Gaussian blur for noise reduction  
3. Detect edges using Canny edge detection  
4. Find and draw contours to highlight cracks/damage  

---

## ⚙️ Requirements
Before running the project, install the required dependencies:

```bash
pip install -r requirements.txt
opencv-python
numpy
matplotlib
How to Run

Clone this repository

git clone https://github.com/stiarose/AerialDamageDetection.git
cd AerialDamageDetection
python main.pyOutput

Original vs. Detected Damage:


Project Structure
│-- main.py              # Main Python script
│-- requirements.txt     # Required dependencies
│-- road.jpg             # Sample input image
│-- output.png           # Output screenshot (Original vs Detected Damage)
│-- README.md            # Project documentation
AerialDamageDetection**

Run the scriptpython main.py
