# 🎙️ Voice Query System

## 🚀 Overview
The Voice Query System enables users to interact with databases using natural language through voice input. By combining speech-to-text conversion with large language models, the system translates spoken queries into executable database queries, allowing users to retrieve information without writing SQL manually.

This creates an intuitive, conversational interface for real-time database interaction.

---

## 🧠 How It Works
1. User speaks a query.
2. Speech input is converted to text using Google Speech-to-Text.
3. The query is processed using GPT-based language understanding.
4. Structured database queries are generated and executed.
5. Results are returned to the user through a responsive frontend interface.

---

## 🛠️ Tech Stack

### Backend
- Python
- FastAPI
- Uvicorn server
- LangChain
- GPT-3.5 LLM
- Google Speech-to-Text

### Frontend
- React (Vite)
- TypeScript
- Tailwind CSS

---

## ⚙️ Setup Instructions

### Backend Setup

The backend is built using FastAPI and handles speech processing, LLM integration, and database interactions.

#### 1. Environment Configuration
Create a `config.env` file in the backend directory and add:


#### 2. Google Speech-to-Text Credentials
Download your Google Cloud service credentials file (`service_account.json`) and place it inside the backend directory.

#### 3. Running the Backend
- Navigate to the backend directory
- Activate the virtual environment
- Start the server

---

### Frontend Setup

The frontend provides a responsive interface for voice input and displaying query results.

- Navigate to the frontend directory
- Start the development server


The application will then be available locally in your browser.

---

## ⚠️ Important Notes
- Ensure your OpenAI API key is correctly configured.
- The Google Cloud `service_account.json` file is required for speech recognition.
- Backend services must be running before launching the frontend.

---

## 📌 Future Improvements
- Support for additional databases
- Query history and session management
- Improved query correction and suggestions
- Multi-language voice support

---

## 📬 Support
For questions or issues, please contact:

**rgmkalyan@gmail.com**
# voicequery
