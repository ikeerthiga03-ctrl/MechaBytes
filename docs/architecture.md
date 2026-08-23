🏗️ ScamCheck – System Architecture

1. Overview

ScamCheck is an opportunity verification platform that analyzes job and internship information and produces an explainable risk assessment.

The system follows a client-server architecture consisting of:

- Frontend
- Backend API
- Risk Analysis Engine
- Database
- AI/NLP layer
- Browser Extension

---

2. High-Level Architecture

                    ┌──────────────────────┐
                    │        User          │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │   React Frontend     │
                    │   ScamCheck UI       │
                    └──────────┬───────────┘
                               │
                         REST API Request
                               │
                               ▼
                    ┌──────────────────────┐
                    │   Node.js / Express  │
                    │      Backend API      │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │   Risk Analysis      │
                    │       Engine         │
                    └──────────┬───────────┘
                               │
                 ┌─────────────┴─────────────┐
                 ▼                           ▼
        ┌─────────────────┐         ┌─────────────────┐
        │ Rule / NLP      │         │ Future ML       │
        │ Analysis        │         │ Model           │
        └────────┬────────┘         └────────┬────────┘
                 │                           │
                 └─────────────┬─────────────┘
                               ▼
                    ┌──────────────────────┐
                    │   Risk Score &       │
                    │   Warning Indicators │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │      MongoDB         │
                    │   Analysis History   │
                    └──────────────────────┘

---

3. Main Components

3.1 Frontend

The frontend is responsible for user interaction.

It allows users to:

- Enter company information.
- Enter recruiter information.
- Enter salary or stipend.
- Enter website and application links.
- Paste opportunity messages.
- Submit the information for analysis.
- View the risk score.
- View warning indicators.
- View safety recommendations.

Technology

React + Vite + CSS

---

4. Backend API

The backend receives requests from the frontend and controls the analysis workflow.

Responsibilities

- Receive opportunity data.
- Validate input.
- Call the risk engine.
- Generate the analysis result.
- Store analysis information.
- Return the result to the frontend.

Technology

Node.js + Express.js

---

5. Risk Analysis Engine

The risk engine is the main decision-support component.

It checks the submitted information for suspicious patterns.

Example indicators

- Upfront payment requests
- Unrealistic salary claims
- Guaranteed selection
- Urgent language
- Requests for sensitive information
- Suspicious URLs
- Unofficial communication channels
- Missing company information

---

6. Risk Calculation

Each detected indicator contributes a weighted number of points.

Example:

Upfront Payment              +25
Sensitive Information       +30
Guaranteed Selection        +20
Urgent Language             +10
Unrealistic Earnings        +15
Suspicious Link             +15

The total is limited to a maximum of 100.

Classification

0–30       → Low Risk

31–60      → Medium Risk

61–100     → High Risk

---

7. Explainable Analysis

ScamCheck should not return only a numerical score.

For example:

Risk Score: 75/100

Risk Level: High Risk

Detected Indicators:

1. Upfront payment requested.
2. Unrealistic earning claim detected.
3. Urgent language detected.
4. Communication restricted to an unofficial channel.

This makes the analysis understandable to users.

---

8. AI / NLP Layer

The initial system can use rule-based text analysis.

Initial architecture

Input Text
    ↓
Normalize Text
    ↓
Keyword Detection
    ↓
Pattern Detection
    ↓
Risk Indicators
    ↓
Weighted Score

Future architecture

Input Text
    ↓
Text Preprocessing
    ↓
NLP Feature Extraction
    ↓
ML Classification
    ↓
Probability / Risk Score
    ↓
Explainable Result

Potential future techniques include:

- TF-IDF
- Logistic Regression
- Naive Bayes
- Random Forest
- Other suitable NLP classification methods

---

9. Database Architecture

MongoDB can store analysis history.

Example document

{
  "company": "Example Company",
  "recruiter": "John",
  "opportunity": "Internship details",
  "riskScore": 65,
  "riskLevel": "High Risk",
  "indicators": [
    "Upfront payment requested",
    "Urgent language detected"
  ],
  "createdAt": "2026-08-23T10:00:00Z"
}

Database responsibilities

- Store opportunity analysis.
- Store calculated risk score.
- Store detected indicators.
- Store analysis timestamp.
- Support future analysis history.

---

10. API Architecture

Analyze Opportunity

POST /api/analyze

Request

{
  "company": "Example Company",
  "recruiter": "John",
  "email": "john@example.com",
  "website": "https://example.com",
  "salary": "₹20,000",
  "applicationLink": "https://example.com/apply",
  "opportunity": "Internship opportunity..."
}

Response

{
  "success": true,
  "result": {
    "score": 45,
    "riskLevel": "Medium Risk",
    "indicators": [
      "Urgent language detected."
    ]
  }
}

---

11. Browser Extension Architecture

The browser extension acts as another client for the ScamCheck backend.

Webpage
   ↓
Browser Extension
   ↓
Extract Page Text
   ↓
ScamCheck API
   ↓
Risk Analysis Engine
   ↓
Risk Result
   ↓
Extension Popup

The extension can help users analyze opportunity content without manually copying all webpage information.

---

12. Complete Data Flow

1. User enters opportunity
          ↓
2. Frontend validates input
          ↓
3. Frontend sends POST request
          ↓
4. Backend receives data
          ↓
5. Risk engine processes text
          ↓
6. Suspicious indicators detected
          ↓
7. Weighted score calculated
          ↓
8. Risk level determined
          ↓
9. Result stored in database
          ↓
10. Result returned through API
          ↓
11. Frontend displays score
          ↓
12. User receives warning indicators

---

13. Security Considerations

ScamCheck should be designed with privacy in mind.

The system should:

- Avoid storing passwords.
- Avoid storing OTPs.
- Avoid storing banking credentials.
- Validate user input.
- Keep database credentials in environment variables.
- Use HTTPS in production.
- Restrict unnecessary API access.
- Avoid exposing sensitive information in logs.

---

14. Scalability

The architecture can later be expanded.

Current

React
  ↓
Express
  ↓
Risk Engine
  ↓
MongoDB

Future

React / Mobile / Extension
          ↓
       API Gateway
          ↓
     Analysis Service
       ↙         ↘
    NLP/ML      URL Intelligence
       ↘         ↙
      Risk Engine
          ↓
       Database

This allows additional detection services to be added without redesigning the entire application.

---

15. Future Architecture

Future versions can include:

- Machine learning classification
- Real-time URL reputation APIs
- Company verification services
- Email-domain analysis
- Multilingual NLP
- Fraud pattern databases
- Mobile application
- Institution dashboards
- Continuous model updates

---

16. Conclusion

ScamCheck uses a modular architecture so that a simple hackathon prototype can later evolve into a larger opportunity verification platform.

The core architecture separates:

User Interface
      ↓
Backend API
      ↓
Risk Analysis
      ↓
AI/NLP
      ↓
Database

This separation makes the system easier to develop, test, maintain, and extend.