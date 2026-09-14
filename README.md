# 🌾 KrishiMitra (कृषि मित्र) — Smart Farming & Crop Advisory Platform

> **An intelligent, region-aware web platform delivering weather-driven crop recommendations, soil nutrient analysis, and real-time farming advisory for Indian farmers.**

---

## 📌 Overview

**KrishiMitra** combines real-time weather metrics with historical agricultural data to empower farmers with actionable insights. By leveraging localized climate parameters, crop suitability models, and disease diagnostics, KrishiMitra minimizes resource waste and optimizes crop yield.

---

## ✨ Key Features

- 🌤️ **Real-Time Weather Advisory**: Integrates live OpenWeatherMap API data (temperature, humidity, rainfall) to guide irrigation schedules.
- 🌾 **Crop Recommendation System**: Suggests optimal crops based on soil composition (N, P, K levels) and climate parameters.
- 🧪 **Fertilizer & Soil Health Guidance**: Analyzes soil nutrient deficiencies and suggests targeted fertilizer treatments.
- 🍃 **Plant Disease Diagnostics**: Visual and symptom-based plant health checking to detect crop diseases early.
- 📜 **Government Schemes & Subsidy Info**: Easy access to agricultural subsidies, schemes, and market updates for Indian farmers.
- 📊 **Interactive Dashboard**: Clean, responsive, and easy-to-navigate dashboard built for mobile and desktop screens.

---

## 🛠️ Tech Stack

- **Backend**: Python 3, Flask, Flask-SQLAlchemy, Werkzeug
- **Frontend**: HTML5, CSS3 (Vanilla / Custom Styling), JavaScript (ES6+), Jinja2 Templates
- **Database**: SQLite / MySQL
- **APIs & ML Libraries**: OpenWeatherMap API, NumPy, Pandas, Scikit-learn, PyTorch

---

## 🚀 Quick Start & Local Setup

### 1. Clone the Repository
```bash
git clone https://github.com/YOUR_USERNAME/KrishiMitra.git
cd KrishiMitra
```

### 2. Set Up Virtual Environment
```bash
python -m venv venv
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Run the Application
```bash
python app.py
```
Open your browser and navigate to `http://127.0.0.1:5000`.

---

## 📄 License

Distributed under the MIT License.
