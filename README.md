# 🔐 Phishing URL Detection System

A hybrid machine learning + deep learning web application that detects whether a URL is **phishing** or **legitimate**.

This project combines:
- 🧠 CNN (LSTM-based deep learning model)
- 🌲 Random Forest
- ⚡ XGBoost  
to improve prediction accuracy using a hybrid approach.

---

##  Features

- Detect phishing URLs in real-time
- Hybrid prediction (CNN + RF + XGB)
- SSL certificate inspection
- REST API support
- Simple web interface (Flask)

---

##  Project Structure
project/
│── app.py
│── requirements.txt
│
├── data/
│ └── dataset2phishing.csv
│
├── models/
│ ├── cnn_url_model.h5
│ ├── cnn_tokenizer.joblib
│ └── rf_xgb_model.joblib
│
├── templates/
│ └── index.html


## ⚙️ Installation (Mac/Linux)

### 1. Clone the repository
```bash
git clone <your-repo-url>
cd project

python3 -m venv phishing-env
source phishing-env/bin/activate

pip install -r requirements.txt

python app.py

Open your browser:

http://127.0.0.1:5000

Model Training

On first run:
CNN model is trained
Random Forest + XGBoost models are trained
Models are saved in the models/ directory
Subsequent runs will load saved models

API Usage

Endpoint

POST /

Request

{
  "url": "https://example.com"
}

Response
{
  "result": "LEGITIMATE",
  "accuracy": 97.25,
  "ssl_info": {
    "Issued To": "...",
    "Issued By": "...",
    "Valid From": "...",
    "Valid To": "..."
  }
}
How It Works

1. Feature Extraction

URL length
Special character count
Digits count
Suspicious TLDs
HTTPS usage

2. Models Used

CNN (BiLSTM) → learns character-level patterns
TF-IDF + RF → captures statistical patterns
TF-IDF + XGB → improves classification performance
3. Final Prediction
Final Score = (CNN + RF + XGB) / 3

Notes

First run may take time due to model training
Ensure dataset format:
url,label
Label:
0 → Legitimate
1 → Phishing
🛠️ Tech Stack
Python
Flask
TensorFlow / Keras
Scikit-learn
XGBoost
Pandas / NumPy
📌 Future Improvements
Add frontend UI enhancements
Deploy on cloud (AWS / GCP)
Convert to browser extension
Use larger dataset for better accuracy
Add real-time threat intelligence APIs
👨‍💻 Author

Your Name

📄 License

This project is open-source and available under the MIT License.


---