# MoodMentor – Employee Wellness Management Analytics

## 📌 Project Overview

MoodMentor is an AI-powered Employee Wellness Management System designed to monitor, analyze, and improve employee mental well-being through intelligent mood tracking, sentiment analysis, and personalized wellness recommendations.

The platform uses Natural Language Processing (NLP), emotion detection, and AI-based analysis to understand employees' emotional patterns and provide meaningful wellness insights. It also offers management-level analytics to help organizations understand overall employee well-being.

## 🎯 Objectives

- Monitor employee moods and emotional well-being.
- Analyze journal entries using NLP and sentiment analysis.
- Detect emotions and identify potential wellness concerns.
- Provide personalized wellness recommendations.
- Generate employee wellness reports and analytics.
- Support managers with aggregated employee wellness insights.

## ✨ Key Features

**1. User Authentication**
- Employee registration and login.
- Secure password hashing using bcrypt.
- JWT-based authentication.
- Email OTP verification.
- Forgot password and password reset functionality.

**2. AI-Based Mood Tracking**
- Record daily mood check-ins.
- Track emotional patterns.
- Visualize mood history and trends.

**3. NLP-Based Sentiment and Emotion Analysis**
- Analyze employee journal entries and uploaded CSV/TXT files.
- Multilingual text processing with Telugu and Kannada language awareness.
- Text cleaning, tokenization, translation, and lemmatization.
- Sentiment analysis using VADER.
- Emotion classification using transformer-based models.

**4. AI Wellness Recommendations**
- Personalized wellness suggestions based on emotional analysis.
- Questionnaire-based wellness assessment.
- Rule-based recommendations according to assessment results.

**5. Wellness Chat Assistant**
- Interactive wellness chatbot.
- Context-aware responses.
- Supportive wellness conversations.

**6. Analytics Dashboard**
- Visualize employee mood trends.
- Monitor aggregate emotional patterns.
- Identify employees who may require additional wellness support.
- Generate CSV and PDF reports.

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend | Streamlit |
| Backend | FastAPI, Python |
| Database | PostgreSQL (Neon) |
| Authentication | JWT, bcrypt |
| NLP | spaCy, VADER, Transformers |
| AI Models | BERT-based emotion classification, Qwen |
| Data Analysis | Pandas, Scikit-learn |
| Visualization | Matplotlib |
| Email Verification | Gmail SMTP |
| Deployment / Tunneling | Google Colab, ngrok |
| Containerization | Docker, Docker Compose |

## ⚙️ System Architecture

The application follows a frontend-backend architecture:

- **Streamlit:** Provides the interactive employee wellness interface.
- **FastAPI:** Handles authentication-protected API requests, file uploads, NLP analysis, and chatbot interactions.
- **PostgreSQL:** Stores user information, mood records, and questionnaire responses.
- **NLP Pipeline:** Processes text, identifies sentiment and emotions, and generates analysis results.
- **Analytics Module:** Displays wellness trends and generates reports.

## 🚀 Installation and Execution

1. Clone the repository:

```bash
git clone https://github.com/saiharshini7/Employee-Wellness-Management-Analytics1.git
```

2. Navigate to the project directory:

```bash
cd Employee-Wellness-Management-Analytics1
```

3. Install the required dependencies:

```bash
pip install -r requirements.txt
```

4. Configure the required environment variables, including database credentials, JWT secret, SMTP credentials, and optional AI API credentials.

5. Start the FastAPI backend:

```bash
uvicorn backend:app --host 0.0.0.0 --port 8000
```

6. Start the Streamlit frontend:

```bash
streamlit run app.py
```

**Note:** The notebook also includes a Google Colab and ngrok-based execution workflow and an optional Docker Compose deployment configuration.

## 🔐 Security

- Passwords are stored using bcrypt hashing.
- API endpoints use JWT authentication.
- User inputs are sanitized to reduce unsafe input handling.
- Sensitive credentials are configured through environment variables.

## 🔮 Future Enhancements

- Advanced employee wellness prediction using machine learning.
- Improved multilingual emotion detection.
- More personalized AI-driven wellness recommendations.
- Integration with organizational HR platforms.
- Enhanced analytics and reporting capabilities.

## 👩‍💻 Project Information

**Project Name:** MoodMentor – Employee Wellness Management Analytics

**Domain:** Artificial Intelligence and Machine Learning

**Project Type:** AI-Based Employee Wellness Application

**Developer:** Sai Harshini

---

*MoodMentor aims to create a healthier workplace by combining Artificial Intelligence, Natural Language Processing, and data-driven employee wellness insights.*
