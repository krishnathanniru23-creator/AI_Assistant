# Voice AI Assistant - Backend

This is the Flask backend API that receives messages and sends them to OpenAI's API for response generation.

## 📦 Installation

```bash
pip install -r requirements.txt
```

## 🚀 Running the Server

Before running, set your OpenAI API key:

```bash
export OPENAI_API_KEY=your_openai_api_key
```

Then run:

```bash
python app.py
```

## 🔗 Endpoint

POST `/chat`

**Request JSON:**
```json
{ "message": "What's the weather?" }
```

**Response JSON:**
```json
{ "reply": "The weather today is sunny..." }
```
