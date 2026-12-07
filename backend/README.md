# DevHub AI backend

1. Install Node.js 20 or newer.
2. In this folder run: npm install
3. Copy .env.example to .env and add a newly created OpenAI API key to OPENAI_API_KEY.
4. Run npm start.
5. Deploy this backend to a server with HTTPS. In DevHub, open a repository → AI tab and enter the backend URL.

Never put the API key in index.html, Android code, GitHub, or the app's local storage. Keep .env private. The key previously pasted into chat should be revoked and replaced before use.

Endpoints:
- GET /health
- POST /api/ai with JSON { "prompt": "...", "projectName": "..." }

This starter backend returns AI text. It does not yet write generated code directly into repository files.