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
