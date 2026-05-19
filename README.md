# AI-Powered Crop Disease Detection System

An AI-powered system designed to help farmers, agronomists, and researchers detect diseases in crop images using deep learning. The application is built using Streamlit and TensorFlow, supporting multiple crops and disease classes with high accuracy.

---

## 🚀 Features
- **Multi-Model Diagnosis**: Supports disease detection using state-of-the-art Deep Learning models:
  - **ResNet101**
  - **ConvNeXtBase**
  - **DenseNet121**
- **Camera Capture Integration**: Snap photos directly via your device camera for instant prediction.
- **AI Crop Doctor**: Fetches expert advice, treatment (organic & chemical options), and prevention tips via OpenRouter API.
- **Interactive Metrics Dashboard**: View training/validation accuracy, loss, and confusion matrices for all models.

---

## 📦 Dataset & Models Download
To keep the repository lightweight, the large model files and dataset are not stored in this repository.

You can download the **complete ZIP containing the trained models and dataset** from the link below:
👉 **[Download Dataset and Models (Google Drive Link)](https://drive.google.com/file/d/17oGfto8luhS2Ls2LuxfnG-ZfRBCBksK9/view?usp=sharing)**

### How to set up files:
1. Download the ZIP file from the link above.
2. Extract the trained models (`.keras` files) into the `CODE/FRONTEND/models/` folder.
3. (Optional) Extract the `DATASET` folder in the root directory (parent directory of `CODE`).

---

## 🛠️ Installation & Setup

1. **Clone the repository**:
   ```bash
   git clone https://github.com/Saranya1092/AI-Powered-Crop-Disease-Detection.git
   cd AI-Powered-Crop-Disease-Detection/FRONTEND
   ```

2. **Install Dependencies**:
   Ensure you have Python 3.8+ installed. Run:
   ```bash
   pip install -r requirements.txt
   ```
   *(Create a `requirements.txt` file if not already present with libraries like `streamlit`, `tensorflow`, `numpy`, `opencv-python`, `pillow`, `requests`, `python-dotenv`)*

3. **Configure Environment Variables**:
   - Rename `.env.example` to `.env`.
   - Add your OpenRouter API Key:
     ```env
     OPENROUTER_API_KEY=your_openrouter_api_key_here
     ```

4. **Place the Models**:
   Ensure the following model files are placed under `CODE/FRONTEND/models/` after downloading:
   - `ConvNeXtBase.keras`
   - `DenseNet_121.keras`
   - `ResNet_101.keras`
   - `label_encoder.pkl` (Already included in repository)

5. **Run the Application**:
   ```bash
   streamlit run app.py
   ```

---

## 📊 Supported Crops & Diseases
- **Corn**: Healthy, Common Rust, Gray Leaf Spot
- **Potato**: Healthy, Bacterial Wilt, Leafroll Virus
- **Sugarcane**: Healthy, Red Rot, Yellow Leaf
- **Tomato**: Healthy, Leaf Curl, Septoria Leaf Spot
