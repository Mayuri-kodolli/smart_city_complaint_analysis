# 🏙️ Smart City Complaint Analysis & Prioritization System

AI-powered web app that automatically classifies, prioritizes, and alerts on citizen complaints using ML + NLP.

---

## 📁 Project Structure

```
smart_city/
├── app.py                  # Flask backend (all routes + DB logic)
├── nlp_utils.py            # NLP: cleaning, classification, priority, duplicate detection
├── train_model.py          # Train the ML classifier (run ONCE)
├── requirements.txt        # Python dependencies
├── complaints.db           # SQLite database (auto-created)
├── data/
│   └── training_data.csv   # 70 labeled complaint samples
├── models/
│   ├── complaint_classifier.pkl  # Trained model (auto-generated)
│   └── tfidf_duplicate.pkl       # TF-IDF for duplicate detection
├── static/
│   ├── css/style.css       # All custom CSS
│   ├── js/main.js          # GPS capture + emergency alerts
│   └── uploads/            # Uploaded images
└── templates/
    ├── base.html           # Base layout (navbar, footer)
    ├── home.html           # Landing page with stats
    ├── complaint_form.html # Citizen submission form
    ├── admin_login.html    # Admin login
    ├── dashboard.html      # Admin complaint management + map
    └── analytics.html      # Charts and insights
```

---

## ⚡ Setup & Run (Windows / VS Code)

### Step 1: Install Python 3.10+
Download from https://python.org and check "Add to PATH"

### Step 2: Open terminal in VS Code
`Ctrl + ~` or Terminal → New Terminal

### Step 3: Create virtual environment
```bash
python -m venv venv
venv\Scripts\activate        # Windows
# source venv/bin/activate   # Mac/Linux
```

### Step 4: Install dependencies
```bash
pip install -r requirements.txt
```

### Step 5: Train the ML model (ONCE only)
```bash
python train_model.py
```
You'll see accuracy scores printed. Models saved in `models/` folder.

### Step 6: Run the app
```bash
python app.py
```

### Step 7: Open in browser
- **Home:** http://127.0.0.1:5000
- **Submit Complaint:** http://127.0.0.1:5000/submit
- **Admin Login:** http://127.0.0.1:5000/admin/login
  - Username: `admin`
  - Password: `admin123`

---

## 🤖 How the AI Works

1. **Text Cleaning:** Lowercase → remove punctuation → remove stopwords
2. **TF-IDF Vectorization:** Converts text to numerical feature vectors
3. **Logistic Regression Classifier:** Predicts category (7 classes)
4. **Duplicate Detection:** Cosine similarity > 0.75 = duplicate
5. **Priority Scoring:** Combines severity keywords + sentiment + duplicate status + emergency flags
6. **Emergency Detection:** Keyword matching for fire, gas leak, electric shock, etc.

---

## 🔑 Admin Credentials
- **Username:** admin  
- **Password:** admin123

---

## 🎯 Hackathon Demo Script (3 minutes)

**[0:00-0:30] Problem Statement**
"Every city has thousands of citizen complaints daily — potholes, power outages, garbage. But they're handled manually, slowly, and without prioritization. Our AI system changes that."

**[0:30-1:00] Live Demo - Submit a Complaint**
- Open the Submit form → allow GPS permission
- Type: "Gas leak near central market, people evacuating, very dangerous"
- Submit → show the EMERGENCY RED ALERT on dashboard

**[1:00-1:30] Dashboard Walkthrough**
- Show the complaint appeared with EMERGENCY badge
- Show priority = HIGH, category auto-detected
- Show GPS pin on Leaflet map

**[1:30-2:00] Duplicate Detection Demo**
- Submit another similar complaint about same gas leak
- Show it gets flagged as "Duplicate of #X" with similarity score

**[2:00-2:30] Analytics Page**
- Show bar charts by category
- Show priority distribution pie chart
- Explain hotspot detection

**[2:30-3:00] Technical Highlights**
- "TF-IDF + Logistic Regression for classification"
- "Cosine similarity for duplicate detection"  
- "Real-time GPS via browser Geolocation API"
- "Leaflet.js + OpenStreetMap for mapping"
- "Web Audio API for emergency beep alerts"
- "All running on pure Python Flask + SQLite — deployable anywhere"

---

## 📊 Technologies Used
| Layer | Technology |
|-------|-----------|
| Backend | Python + Flask |
| Database | SQLite |
| ML Model | TF-IDF + Logistic Regression (scikit-learn) |
| NLP | NLTK (stopwords, tokenization) |
| Frontend | Bootstrap 5 + Chart.js + Leaflet.js |
| Maps | OpenStreetMap (free, no API key) |
| GPS | Browser Geolocation API |
| Alerts | Web Audio API |
