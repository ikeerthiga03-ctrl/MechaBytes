🛡️ ScamCheck – Opportunity Verification

📌 Project Overview

ScamCheck is an AI-assisted opportunity verification system designed to help students identify suspicious job and internship opportunities received through WhatsApp, email, social media, and websites.

The system analyzes submitted opportunity details and identifies potential risk indicators such as upfront payment requests, unrealistic salary claims, suspicious links, urgent language, sensitive information requests, and unofficial communication channels.

Instead of simply declaring an opportunity as "real" or "fake", ScamCheck provides an explainable risk score and clearly shows the warning indicators detected.

---

🎯 Problem Statement

Students frequently receive internship and job opportunities through online platforms. Some of these opportunities may contain suspicious or fraudulent patterns that are difficult for students to recognize.

ScamCheck addresses this problem by providing an easy-to-use platform that analyzes opportunity information and generates a risk assessment.

---

💡 Proposed Solution

ScamCheck collects information about an opportunity and processes it through a risk-analysis engine.

The system:

1. Accepts job/internship information.
2. Analyzes the submitted text and details.
3. Detects suspicious indicators.
4. Assigns weighted risk points.
5. Generates a risk score from 0–100.
6. Classifies the opportunity into a risk level.
7. Explains the reasons behind the result.
8. Provides basic safety recommendations.

---

✨ Key Features

- 🔍 Opportunity verification
- 📊 Explainable risk score
- 🚦 Low / Medium / High risk classification
- ⚠️ Warning indicator detection
- 💰 Unrealistic salary detection
- 💳 Upfront payment detection
- 🔐 Sensitive information request detection
- 🔗 Suspicious link detection
- 📱 Unofficial communication detection
- 🤖 AI/NLP-ready architecture
- 🌐 Browser extension support
- 📋 Analysis history
- 🛡️ Safety recommendations

---

👥 Target Users

ScamCheck is primarily designed for:

- College students
- Internship seekers
- Fresh graduates
- Job seekers
- Career guidance teams
- Educational institutions

---

🔄 How ScamCheck Works

User
  ↓
Enter Opportunity Details
  ↓
Frontend
  ↓
Backend API
  ↓
Text & Data Processing
  ↓
Risk Detection Engine
  ↓
Risk Indicators
  ↓
Weighted Risk Score
  ↓
Risk Classification
  ↓
Explainable Result
  ↓
Safety Recommendations

---

📊 Risk Scoring

ScamCheck uses an explainable scoring system.

Score| Risk Level
0–30| 🟢 Low Risk
31–60| 🟡 Medium Risk
61–100| 🔴 High Risk

The score is calculated based on detected indicators and their severity.

Example Indicators

Indicator| Example Weight
Upfront payment request| +25
Sensitive information request| +30
Guaranteed selection| +20
Urgent language| +10
Unrealistic earnings| +15
Unofficial communication| +10
Suspicious link pattern| +15
Missing company information| +5

The final score is capped at 100.

«Important: ScamCheck provides a risk assessment based on detected indicators. It does not guarantee that an opportunity is fraudulent or genuine.»

---

🧠 AI / NLP Approach

The initial prototype uses an explainable rule-based text analysis approach.

The architecture can later be extended with machine learning and NLP techniques.

Current Approach

Opportunity Text
      ↓
Text Preprocessing
      ↓
Keyword / Pattern Detection
      ↓
Risk Indicators
      ↓
Weighted Scoring
      ↓
Risk Classification

Future ML Approach

Training Dataset
      ↓
Text Preprocessing
      ↓
TF-IDF / NLP Features
      ↓
ML Classifier
      ↓
Prediction
      ↓
Explainable Risk Score

Possible future models include:

- Logistic Regression
- Naive Bayes
- Random Forest
- Other suitable NLP classification models

---

🛠️ Technology Stack

Frontend

- React
- Vite
- HTML
- CSS
- JavaScript

Backend

- Node.js
- Express.js

Database

- MongoDB

AI / NLP

- JavaScript-based text analysis
- NLP / Machine Learning integration planned

Browser Extension

- HTML
- CSS
- JavaScript
- Chrome Extension Manifest V3

Development Tools

- Visual Studio Code
- Git
- GitHub
- npm

---

📁 Project Structure

ScamCheck/
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── App.jsx
│   │   ├── App.css
│   │   └── main.jsx
│   └── package.json
│
├── backend/
│   ├── routes/
│   ├── services/
│   │   └── riskEngine.js
│   ├── models/
│   ├── server.js
│   └── package.json
│
├── extension/
│   ├── manifest.json
│   ├── popup.html
│   ├── popup.js
│   ├── popup.css
│   └── content.js
│
├── docs/
│   ├── architecture.md
│   └── testing.md
│
├── assets/
│
├── .gitignore
└── README.md

---

⚙️ Installation

Prerequisites

Install the following:

- Node.js
- npm
- Git
- Visual Studio Code

Verify Node.js:

node --version

Verify npm:

npm --version

Verify Git:

git --version

---

🚀 Frontend Setup

Open a terminal:

cd ScamCheck/frontend

Install dependencies:

npm install

Start the development server:

npm run dev

The frontend will normally be available at:

http://localhost:5173

---

🚀 Backend Setup

Open another terminal:

cd ScamCheck/backend

Install dependencies:

npm install

Start the backend:

node server.js

The API will normally run at:

http://localhost:5000

---

🔌 API

Analyze Opportunity

Endpoint

POST /api/analyze

Example Request

{
  "company": "Example Company",
  "recruiter": "John",
  "email": "recruiter@example.com",
  "website": "https://example.com",
  "salary": "₹20,000",
  "applicationLink": "https://example.com/apply",
  "opportunity": "Internship opportunity..."
}

Example Response

{
  "success": true,
  "result": {
    "score": 65,
    "riskLevel": "High Risk",
    "indicators": [
      "An urgent request was detected.",
      "The opportunity appears to request an upfront payment."
    ]
  }
}

---

🧪 Example Analysis

Input

Congratulations! You have been selected for a work-from-home
internship. Earn ₹1 lakh per month. Pay ₹2,000 registration fee
immediately. Contact us only through WhatsApp.

Possible Result

Risk Score: 70/100
Risk Level: High Risk

Indicators

- Upfront payment request
- Unrealistic earning claim
- Urgent language
- Unofficial communication channel

---

🔐 Privacy and Security

ScamCheck should avoid collecting unnecessary sensitive information.

The system should:

- Avoid storing passwords, OTPs, PINs, or banking credentials.
- Avoid exposing personal information in analysis results.
- Store only information necessary for the application.
- Use secure API communication in production.
- Protect database credentials using environment variables.

---

🌐 Browser Extension

ScamCheck can be extended into a browser extension that allows users to analyze opportunity content directly from webpages.

Workflow

Job / Internship Webpage
        ↓
ScamCheck Extension
        ↓
Extract Opportunity Text
        ↓
ScamCheck API
        ↓
Risk Analysis
        ↓
Risk Score + Indicators

---

📈 Future Enhancements

- Advanced NLP model
- Machine learning classification
- Real-time URL reputation checking
- Company verification
- Email domain analysis
- Multilingual scam detection
- Mobile application
- Larger verified dataset
- Institution-level dashboard
- Continuous model improvement

---

🏆 Hackathon Innovation

ScamCheck focuses on explainable opportunity verification.

Instead of only providing:

«"Scam" or "Not Scam"»

the system provides:

«Risk Score + Risk Level + Reasons + Safety Guidance»

This makes the result easier for students to understand and act upon.

---

⚠️ Limitations

The prototype is an assistive risk-analysis system.

A high-risk result does not prove that an opportunity is fraudulent, and a low-risk result does not guarantee that an opportunity is completely safe.

Users should independently verify important opportunities through trusted sources.

---

👨‍💻 Team

Project: ScamCheck – Opportunity Verification

Hackathon: Hackspora 2.0

Team Members:
keerthiga I
Madhumitha S
Naveen S
Manisha S
Kesika S

---

📄 License

This project is developed for educational and hackathon purposes.
