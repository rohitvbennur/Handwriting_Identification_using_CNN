# ✍️ Handwriting Identification System

This project implements a **Handwriting Identification System** using **Machine Learning (CNN)**, **OpenCV**, and **Flask**.  
The system identifies the writer of a handwritten document by analyzing handwriting patterns from uploaded images.

---

## 📌 Project Objective

To design and implement a system that can:
- Analyze handwritten text images
- Segment handwritten lines automatically
- Identify the writer based on trained handwriting samples
- Provide confidence-based predictions

---

## 🛠️ Technologies Used

- Python
- Flask
- TensorFlow / Keras
- OpenCV
- NumPy
- Matplotlib
- Scikit-learn

---

## 📂 Project Structure
Handwriting/
│
├── handwriting_data/ # Training data (writer-wise folders)
├── static/ # Frontend files
├── uploads/ # Uploaded images (auto-created)
│
├── app.py # Flask application
├── handModel.py # CNN model training code
├── handtest.py # Handwriting prediction logic
│
├── handwriting_model.keras # Trained CNN model
├── README.md # Project documentation
│
├── test.jpg # Sample test images
├── test2.jpg
├── TestN.jpg


---

## 📊 Dataset Description

- **Custom Handwriting Dataset**
  - Stored in `handwriting_data/`
  - Each writer has a separate folder
  - Contains handwritten paragraph images

- **IAM Dataset**
  - Used to improve generalization and accuracy

---

## ⚙️ Installation Steps

1. Clone the repository:
```bash
git clone https://github.com/your-username/Handwriting_Identification.git
Navigate to the project folder
cd Handwriting_Identification
Install required libraries:
pip install -r requirements.txt
If requirement.txt don't work install every thing manually from requirement.txt
How to Run the Project
1.Run python app.py
http://127.0.0.1:5000/
````
🧠 Working Methodology
User uploads a handwritten image
Image is preprocessed using OpenCV
Handwritten lines are segmented
CNN model predicts the writer for each line
Final decision is made using confidence thresholding

📈 Model Description
Convolutional Neural Network (CNN)
Convolution + MaxPooling layers
Fully connected dense layers
Softmax activation for classification

📌 Output
Predicted writer name
Average confidence score
Handles unidentified writers gracefully

🚀 Future Scope
Improve accuracy using larger datasets
Add graphical user interface
Support writer verification
Deploy as a web or mobile application

👨‍💻 Author
Handwriting Identification System
Academic Mini Project

📄 License
This project is developed for educational purposes only.
