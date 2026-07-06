# 🚀 Quick Start Guide - AI Study Assistant

## Complete Setup & Run Instructions

### Backend Setup (FastAPI + Gemini AI)

#### Step 1: Get Google Gemini API Key

1. Visit [Google AI Studio](https://makersuite.google.com/app/apikey)
2. Sign in with your Google account
3. Click "Create API Key"
4. Copy the API key (keep it safe!)

#### Step 2: Backend Installation

**Option A: Automated Setup (Windows)**

```powershell
cd c:\ai-agent\backend
.\setup.bat
```

**Option B: Manual Setup**

```powershell
# Navigate to backend folder
cd c:\ai-agent\backend

# Create virtual environment
python -m venv venv

# Activate virtual environment
.\venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Create .env file
copy .env.example .env
```

#### Step 3: Configure Environment

Edit `c:\ai-agent\backend\.env`:

```env
# REQUIRED: Add your API key here
GOOGLE_API_KEY=your_actual_api_key_here

# Use SQLite for development (no setup needed)
DATABASE_URL=sqlite:///./ai_agent.db

# CORS - adjust if frontend runs on different port
CORS_ORIGINS=http://localhost:3000,http://localhost:3001

# Server settings
HOST=0.0.0.0
PORT=8000
DEBUG=True
```

#### Step 4: Initialize Database

```powershell
python database.py
```

You should see: `Database initialized successfully!`

#### Step 5: Start Backend Server

**Option A: Using the startup script**

```powershell
.\start_server.bat
```

**Option B: Manual start**

```powershell
python main.py
```

✅ Backend is now running at:
- **API**: http://localhost:8000
- **Docs**: http://localhost:8000/docs
- **Health**: http://localhost:8000/health

---

### Frontend Setup (React)

#### Step 1: Install Dependencies

```powershell
# Navigate to frontend folder
cd c:\ai-agent\frontend

# Install packages
npm install
```

#### Step 2: Configure Environment

Create `c:\ai-agent\frontend\.env`:

```env
REACT_APP_API_URL=http://localhost:8000
```

#### Step 3: Start Frontend

```powershell
npm start
```

✅ Frontend is now running at: http://localhost:3000

---

## 🧪 Testing the Setup

### 1. Check Backend Health

Open browser: http://localhost:8000/health

Expected response:
```json
{
  "status": "healthy",
  "timestamp": "2025-10-16T...",
  "api_version": "1.0.0"
}
```

### 2. Test API Docs

Visit: http://localhost:8000/docs

You should see interactive API documentation with all endpoints.

### 3. Test a Simple Endpoint

```powershell
# Using PowerShell
$body = @{
    message = "Hello, AI!"
} | ConvertTo-Json

Invoke-RestMethod -Method Post -Uri "http://localhost:8000/api/chat" -Body $body -ContentType "application/json"
```

### 4. Test Frontend

1. Open http://localhost:3000
2. You should see the AI Study Assistant interface
3. Try sending a chat message
4. Try opening different tools (Notes, Summary, Quiz, etc.)

---

## 📁 Complete Project Structure

```
c:\ai-agent\
├── backend/
│   ├── main.py                 # FastAPI application
│   ├── gemini_client.py        # Google Gemini AI client
│   ├── database.py             # Database models
│   ├── schemas.py              # Request/response schemas
│   ├── config.py               # Configuration
│   ├── requirements.txt        # Python dependencies
│   ├── .env                    # Environment variables (create this)
│   ├── .env.example            # Environment template
│   ├── .gitignore              # Git ignore rules
│   ├── setup.bat               # Setup script
│   ├── start_server.bat        # Server start script
│   └── README.md               # Backend documentation
│
└── frontend/
    ├── src/
    │   ├── components/
    │   │   ├── Dashboard.jsx   # Main interface
    │   │   ├── Analytics.jsx   # Analytics view
    │   │   ├── ChatBot.jsx     # Chat interface
    │   │   ├── NotesHighlighter.jsx
    │   │   ├── QuizGenerator.jsx
    │   │   ├── Summary.jsx
    │   │   ├── FlashcardsContainer.jsx
    │   │   └── services/
    │   │       └── aiService.js  # API client
    │   ├── App.js
    │   └── index.js
    ├── public/
    ├── package.json
    ├── .env                    # Environment (create this)
    └── .env.example            # Environment template
```

---

## 🔍 Common Issues & Solutions

### Backend Issues

**Issue: `ModuleNotFoundError: No module named 'google'`**

Solution:
```powershell
.\venv\Scripts\activate
pip install -r requirements.txt --force-reinstall
```

**Issue: `GOOGLE_API_KEY not set`**

Solution: Ensure you've added your API key to `.env` file

**Issue: Database errors**

Solution:
```powershell
# Delete and recreate database
del ai_agent.db
python database.py
```

**Issue: Port 8000 already in use**

Solution: Change port in `.env`:
```env
PORT=8001
```

### Frontend Issues

**Issue: Cannot connect to backend**

1. Verify backend is running: http://localhost:8000/health
2. Check `.env` has correct `REACT_APP_API_URL`
3. Restart frontend: `npm start`

**Issue: CORS errors in browser**

Solution: Check backend `.env` has correct `CORS_ORIGINS`

**Issue: `npm install` fails**

Solution:
```powershell
# Clear cache
npm cache clean --force
# Delete node_modules
Remove-Item -Recurse -Force node_modules
# Reinstall
npm install
```

---

## 🎯 Usage Examples

### Chat with AI

1. Open http://localhost:3000
2. Type a message in the bottom input
3. Press Enter or click Send
4. AI will respond

### Generate Summary

1. Click "Text Summarizer" tool
2. Paste your study material
3. Click "Generate Summary"
4. View and save the summary

### Create Quiz

1. Click "Quiz Generator" tool
2. Enter a topic (e.g., "Biology")
3. Set number of questions
4. Click "Generate Quiz"
5. Take the quiz and see results

### Generate Flashcards

1. Click "Flashcards" tool
2. Paste study material
3. Click "Generate from Text"
4. Review generated flashcards

### View Analytics

1. Click "Study Analytics" tool
2. View your productivity score
3. See study time trends
4. Track progress

---

## 🚀 Running in Production

### Backend

1. Set `DEBUG=False` in `.env`
2. Use PostgreSQL instead of SQLite
3. Set strong `SECRET_KEY`
4. Enable HTTPS
5. Add rate limiting
6. Implement user authentication

### Frontend

1. Build production bundle:
   ```powershell
   npm run build
   ```
2. Serve `build` folder with nginx or similar
3. Update `REACT_APP_API_URL` to production backend URL

### Deployment Options

- **Backend**: Railway, Render, Heroku, AWS, GCP
- **Frontend**: Vercel, Netlify, GitHub Pages
- **Database**: Supabase, Railway PostgreSQL, AWS RDS

---

## 📊 API Endpoints Summary

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/` | API root |
| GET | `/health` | Health check |
| POST | `/api/chat` | Send chat message |
| POST | `/api/summarize` | Generate summary |
| GET | `/api/summaries` | Get user summaries |
| POST | `/api/notes/highlight` | Highlight notes |
| POST | `/api/quiz/generate` | Generate quiz |
| GET | `/api/quizzes` | Get user quizzes |
| POST | `/api/flashcards` | Create flashcard |
| POST | `/api/flashcards/generate` | Generate flashcards |
| GET | `/api/flashcards` | Get flashcards |
| GET | `/api/analytics` | Get analytics |

Full documentation: http://localhost:8000/docs

---

## 🎓 Next Steps

1. ✅ Setup complete - start building!
2. 📚 Explore all the features
3. 🔧 Customize themes and UI
4. 🚀 Add new features:
   - User authentication
   - File uploads (PDFs)
   - Voice input
   - Collaborative features
5. 📱 Make it mobile-responsive
6. 🌐 Deploy to production

---

## 💡 Tips

- Use keyboard shortcuts (N, S, Q, F, A) to open tools quickly
- Press Escape to close active tool
- Check `/docs` for interactive API testing
- View browser console for debug logs
- Backend auto-reloads when you change code (if DEBUG=True)

---

**Happy coding! 🎉**

For questions or issues, check the README files in backend and frontend folders.
