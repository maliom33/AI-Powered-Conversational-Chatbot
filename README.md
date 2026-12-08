# AI-Powered Conversational Chatbot

A Flask chatbot interface powered by Google Gemini.

## Setup

1. Create a virtual environment and install dependencies:

   ```powershell
   py -m venv venv
   .\venv\Scripts\Activate.ps1
   pip install -r requirements.txt
   ```

2. Copy `.env.example` to `.env` and add a Gemini API key:

   ```text
   GEMINI_API_KEY=your_gemini_api_key_here
   ```

3. Start the application:

   ```powershell
   python app.py
   ```

4. Open `http://localhost:5000`.
