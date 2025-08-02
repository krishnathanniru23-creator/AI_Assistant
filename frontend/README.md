# Voice AI Assistant - Frontend

This is a mobile-friendly frontend that uses the Web Speech API to capture voice, send it to an OpenAI-powered backend, and speak the result aloud.

## 📱 Features

- Speech recognition (mic input)
- AI response from OpenAI
- Voice playback using TTS

## 🛠️ Setup

1. Open `index.html` in your browser (desktop or mobile).
2. Make sure to **update the backend URL** in the JS:
   ```javascript
   fetch("https://your-backend-url.onrender.com/chat", {
   ```
3. Grant microphone permissions.

## 🌐 Hosting

You can deploy this static site using:

- [Netlify](https://netlify.com)
- [Vercel](https://vercel.com)
- [GitHub Pages](https://pages.github.com)
