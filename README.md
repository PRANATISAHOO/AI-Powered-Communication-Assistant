# 🤖 AI-Powered Communication Assistant

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![React](https://img.shields.io/badge/react-19.1.1-61dafb.svg)](https://reactjs.org/)
[![Flask](https://img.shields.io/badge/flask-latest-black.svg)](https://flask.palletsprojects.com/)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

An intelligent assistant that automates the end-to-end handling of support emails—filtering, prioritizing, responding, and analyzing—all with empathy and speed.

![AI Communication Assistant](https://img.shields.io/badge/AI-Powered-brightgreen)
![Status](https://img.shields.io/badge/status-active-success.svg)

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Tech Stack](#️-tech-stack)
- [Prerequisites](#-prerequisites)
- [Installation](#-installation)
- [Configuration](#️-configuration)
- [Usage](#-usage)
- [Project Structure](#-project-structure)
- [API Endpoints](#-api-endpoints)
- [Contributing](#-contributing)
- [License](#-license)
- [Contact](#-contact)

---

## 🚀 Overview

Modern organizations receive hundreds of support-related emails daily. Manually managing these is time-consuming and error-prone. This assistant uses AI to:

- 📥 Automatically retrieve and filter support emails
- 🎯 Detect sentiment and urgency using advanced NLP
- 🤖 Generate context-aware responses using GPT-4
- 🔍 Extract key information for faster resolution
- 📊 Display everything on a clean, interactive dashboard
- 📈 Provide analytics and insights on email patterns

---

## 🧠 Features

### Core Capabilities

- 📥 **Email Retrieval**: Connects to Gmail/IMAP to fetch incoming emails
- 🧪 **Sentiment & Urgency Detection**: Classifies tone and priority using NLP models
- ✍️ **Auto-Responses**: Uses GPT-4 + RAG (Retrieval-Augmented Generation) to generate empathetic replies
- 🔍 **Information Extraction**: Pulls contact info, product names, and specific requests
- 📊 **Dashboard & Analytics**: View emails, responses, and performance statistics
- ✅ **Status Management**: Mark emails as resolved and track resolution progress
- 🔒 **Secure**: Environment-based configuration for API keys and credentials

---

## 🛠️ Tech Stack

| Layer        | Tools Used                                      |
|--------------|--------------------------------------------------|
| **Backend**      | Python 3.8+, Flask, OpenAI API, Hugging Face, FAISS  |
| **Frontend**     | React.js 19.1.1, Material UI, Chart.js                 |
| **Database**     | MongoDB (Atlas)                                       |
| **NLP Models**   | DistilBERT, SentenceTransformer, GPT-4          |
| **Email**        | IMAP, Gmail API                                 |

---

## 📦 Prerequisites

Before you begin, ensure you have the following installed:

- **Python 3.8+** - [Download](https://www.python.org/downloads/)
- **Node.js 16+** and npm - [Download](https://nodejs.org/)
- **MongoDB Account** - [Sign up for free](https://www.mongodb.com/cloud/atlas)
- **OpenAI API Key** - [Get your key](https://platform.openai.com/api-keys)
- **Gmail Account** (for email fetching) - [Gmail](https://gmail.com)

---

## 💻 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/PRANATISAHOO/AI-Powered-Communication-Assistant.git
cd AI-Powered-Communication-Assistant
```

### 2. Backend Setup

```bash
# Install Python dependencies
pip install -r requirements.txt
```

### 3. Frontend Setup

```bash
# Install Node.js dependencies
npm install
```

---

## ⚙️ Configuration

### Environment Variables

Create a `.env` file in the root directory with the following variables:

```env
# OpenAI Configuration
OPENAI_API_KEY=your_openai_api_key_here

# MongoDB Configuration
MONGODB_URI=mongodb+srv://<username>:<password>@cluster.mongodb.net/?retryWrites=true&w=majority

# Email Configuration (Gmail)
EMAIL_ADDRESS=your_email@gmail.com
EMAIL_PASSWORD=your_app_specific_password

# Flask Configuration
FLASK_ENV=development
FLASK_DEBUG=True
```

### Gmail App Password Setup

1. Enable 2-Step Verification in your Google Account
2. Go to [App Passwords](https://myaccount.google.com/apppasswords)
3. Generate a new app password for "Mail"
4. Use this password in your `.env` file

---

## 🚀 Usage

### Starting the Backend Server

```bash
python app.py
```

The Flask server will start on `http://localhost:5000`

### Starting the Frontend Development Server

```bash
npm start
```

The React app will start on `http://localhost:3000`

### API Usage Examples

#### Fetch and Process Emails

```bash
curl http://localhost:5000/emails
```

#### Get All Stored Emails

```bash
curl http://localhost:5000/stored-emails
```

#### Mark Email as Resolved

```bash
curl -X POST http://localhost:5000/resolve \
  -H "Content-Type: application/json" \
  -d '{"email_id": "12345"}'
```

#### Get Analytics

```bash
curl http://localhost:5000/analytics
```

---

## 📁 Project Structure

```
AI-Powered-Communication-Assistant/
├── app.py                      # Main Flask application
├── requirements.txt            # Python dependencies
├── package.json               # Node.js dependencies
├── .gitignore                 # Git ignore rules
├── .env.example              # Environment variables template
├── README.md                 # This file
├── LICENSE                   # MIT License
│
├── Python Modules
│   ├── email_fetcher.py          # Email retrieval logic
│   ├── nlp_utils.py              # NLP utilities (sentiment, urgency)
│   ├── response_generator.py    # GPT-4 response generation
│   ├── info_extractor.py         # Information extraction
│   ├── context_retriever.py     # RAG context retrieval
│   └── db_handler.py            # MongoDB operations
│
├── React Components
│   ├── App.js                   # Main React component
│   ├── App.css                  # Application styles
│   ├── index.js                 # React entry point
│   ├── emailbashboard.jsx      # Email dashboard component
│   ├── Analyticspanel.jsx      # Analytics component
│   └── app.jsx                  # Additional components
│
└── Assets
    ├── logo.svg                 # Application logo
    └── index.css               # Global styles
```

---

## 🔌 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/emails` | Fetch and process new emails |
| GET | `/stored-emails` | Retrieve all stored emails from database |
| POST | `/resolve` | Mark an email as resolved |
| GET | `/analytics` | Get email statistics and analytics |

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a new branch (`git checkout -b feature/amazing-feature`)
3. Make your changes
4. Commit your changes (`git commit -m 'Add some amazing feature'`)
5. Push to the branch (`git push origin feature/amazing-feature`)
6. Open a Pull Request

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details on our code of conduct and the process for submitting pull requests.

---

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🌟 Acknowledgments

- OpenAI for GPT-4 API
- Hugging Face for transformer models
- The open-source community for various libraries and tools

---

## 📧 Contact

**Pranati Sahoo** - [@PRANATISAHOO](https://github.com/PRANATISAHOO)

Project Link: [https://github.com/PRANATISAHOO/AI-Powered-Communication-Assistant](https://github.com/PRANATISAHOO/AI-Powered-Communication-Assistant)

---

## 🎯 Future Enhancements

- [ ] Multi-language support for international emails
- [ ] Integration with more email providers (Outlook, Yahoo)
- [ ] Advanced analytics with ML-powered insights
- [ ] Real-time email monitoring and notifications
- [ ] Custom response templates
- [ ] Team collaboration features
- [ ] Mobile app development

---

<div align="center">
  Made with ❤️ by <a href="https://github.com/PRANATISAHOO">Pranati Sahoo</a>
</div>
