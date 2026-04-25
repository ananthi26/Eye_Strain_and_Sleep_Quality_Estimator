# Eye Strain and Sleep Quality Estimator

## Overview
Eye Strain and Sleep Quality Estimator is a hybrid health monitoring system that combines computer vision and machine learning to analyze eye strain and sleep-related risk factors in real time.

The system uses webcam-based monitoring (blink detection, yawn detection, face distance tracking) along with user medical profile analysis to generate health risk predictions and reports.

---

## Features
- User Authentication (Login/Signup)
- Medical Profile Collection
- Medical Document Upload
- Real-Time Live Monitoring
- Blink Detection
- Yawn Detection
- Face Distance Validation
- Multi-Face Detection
- Background Monitoring
- Machine Learning Based Risk Prediction
- Eye Strain and Sleep Quality Reports
- Dashboard for User Analysis

---

## Technologies Used
- Python  
- Flask  
- OpenCV  
- MediaPipe  
- Scikit-learn / CatBoost  
- HTML, CSS, JavaScript  
- MySQL  

---

## Project Structure

```bash
Eye_Strain_and_Sleep_Quality_Estimator/
│
├── app.py
├── db.py
├── data/
├── models/
├── uploads/
├── screenshots/
│
├── src/
│   ├── augment_data.py
│   ├── background_monitor.py
│   ├── collect_data.py
│   ├── predict_live.py
│   ├── train_hybrid_model.py
│   ├── utils.py
│   ├── webcam_blink_yawn.py
│   └── webcam_ml_sleep_prediction.py
│
├── static/
│   └── css/
│       └── style.css
│
└── templates/
    ├── login.html
    ├── signup.html
    ├── medical_profile.html
    ├── upload_documents.html
    ├── dashboard.html
    ├── monitor.html
    ├── auto_live.html
    ├── report.html
    ├── live_report.html
    └── result.html
```

---

## Installation

Clone the repository:

```bash
git clone https://github.com/ananthi26/Eye_Strain_and_Sleep_Quality_Estimator.git
cd Eye_Strain_and_Sleep_Quality_Estimator
```

Create virtual environment:

```bash
python -m venv myenv
```

Activate environment:

```bash
myenv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the Flask application:

```bash
python app.py
```

---

## Machine Learning Modules
This project includes:

- Hybrid model training (`train_hybrid_model.py`)
- Live prediction (`predict_live.py`)
- Blink and yawn detection
- Sleep quality estimation
- Background monitoring model

---

# Results

## Login Page
![Login](screenshots/login.jpeg)

## Medical Profile Input
![Medical Profile](screenshots/medical_profile.jpeg)

## Live Monitoring
![Live Monitoring](screenshots/live_monitoring.jpeg)

## Dashboard
![Dashboard](screenshots/dashboard.jpeg)

## Medical Report
![Medical Report](screenshots/medical_report.jpeg)

## Prediction Result
![Result](screenshots/result.jpeg)

## Summary Page
![Summary](screenshots/summary_page.jpeg)

---

## Future Improvements
- Posture correction integration  
- Enhanced deep learning models  
- Cloud deployment  
- Mobile health support  

---

## Author
**Ananthi G**

GitHub Repository:  
https://github.com/ananthi26/Eye_Strain_and_Sleep_Quality_Estimator