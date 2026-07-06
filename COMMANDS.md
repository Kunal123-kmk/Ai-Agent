# 🎯 Command Reference - AI Study Assistant

## Quick Commands Cheatsheet

### Backend Commands

#### Initial Setup
```powershell
cd c:\ai-agent\backend
.\setup.bat                          # Automated setup
```

#### Manual Setup
```powershell
python -m venv venv                  # Create virtual environment
.\venv\Scripts\activate              # Activate venv
pip install -r requirements.txt      # Install dependencies
copy .env.example .env              # Create environment file
python database.py                   # Initialize database
```

#### Running Server
```powershell
.\start_server.bat                   # Automated start (recommended)
python main.py                       # Direct start
uvicorn main:app --reload           # With auto-reload
uvicorn main:app --host 0.0.0.0 --port 8000  # Custom host/port
```

#### Database Management
```powershell
python database.py                   # Initialize/reset database
python -c "from database import init_db; init_db()"  # Python one-liner
```

#### Testing
```powershell
# Health check
Invoke-RestMethod http://localhost:8000/health

# Test chat
$body = @{message = "Test"} | ConvertTo-Json
Invoke-RestMethod -Method Post -Uri "http://localhost:8000/api/chat" -Body $body -ContentType "application/json"

# Open API docs
Start-Process "http://localhost:8000/docs"
```

---

### Frontend Commands

#### Setup
```powershell
cd c:\ai-agent\frontend
npm install                          # Install dependencies
copy .env.example .env              # Create environment file
```

#### Development
```powershell
npm start                            # Start dev server (port 3000)
npm run build                        # Build for production
npm test                             # Run tests
```

#### Cleanup
```powershell
Remove-Item -Recurse -Force node_modules  # Delete node_modules
npm cache clean --force              # Clear npm cache
npm install                          # Reinstall
```

---

### Full Stack Commands

#### Start Everything (Two Terminals)

**Terminal 1 - Backend**
```powershell
cd c:\ai-agent\backend
.\venv\Scripts\activate
python main.py
```

**Terminal 2 - Frontend**
```powershell
cd c:\ai-agent\frontend
npm start
```

#### Quick Reset
```powershell
# Backend reset
cd c:\ai-agent\backend
del ai_agent.db
python database.py

# Frontend reset
cd c:\ai-agent\frontend
Remove-Item -Recurse -Force node_modules
npm install
```

---

### Git Commands

```powershell
cd c:\ai-agent

# Initialize repo
git init
git add .
git commit -m "Initial commit - AI Study Assistant"

# Add remote (replace with your repo URL)
git remote add origin https://github.com/yourusername/ai-agent.git
git push -u origin main

# Daily workflow
git add .
git commit -m "Description of changes"
git push
```

---

### Python Package Management

```powershell
# Activate venv first
.\venv\Scripts\activate

# Install specific package
pip install package-name

# Update requirements.txt
pip freeze > requirements.txt

# Install from requirements
pip install -r requirements.txt

# Upgrade package
pip install --upgrade package-name

# List installed packages
pip list

# Check outdated packages
pip list --outdated
```

---

### Environment Variables

#### Backend (.env)
```env
GOOGLE_API_KEY=your_key_here
DATABASE_URL=sqlite:///./ai_agent.db
CORS_ORIGINS=http://localhost:3000
HOST=0.0.0.0
PORT=8000
DEBUG=True
```

#### Frontend (.env)
```env
REACT_APP_API_URL=http://localhost:8000
```

---

### Useful URLs

| Service | URL |
|---------|-----|
| Frontend | http://localhost:3000 |
| Backend API | http://localhost:8000 |
| API Docs (Swagger) | http://localhost:8000/docs |
| API Docs (ReDoc) | http://localhost:8000/redoc |
| Health Check | http://localhost:8000/health |
| Get Gemini Key | https://makersuite.google.com/app/apikey |

---

### Troubleshooting Commands

#### Backend Issues
```powershell
# Check Python version
python --version

# Check pip version
pip --version

# Reinstall dependencies
pip install -r requirements.txt --force-reinstall

# Check if port is in use
netstat -ano | findstr :8000

# Kill process on port 8000
# Get PID from above command, then:
taskkill /PID <pid> /F
```

#### Frontend Issues
```powershell
# Check Node version
node --version

# Check npm version
npm --version

# Clear npm cache
npm cache clean --force

# Delete and reinstall
Remove-Item -Recurse -Force node_modules
Remove-Item package-lock.json
npm install

# Check for port conflicts
netstat -ano | findstr :3000
```

#### Database Issues
```powershell
# SQLite - View database
# Install: https://sqlitebrowser.org/
# Open: ai_agent.db

# Reset database
del ai_agent.db
python database.py
```

---

### Production Deployment

#### Backend Build
```powershell
# Update dependencies
pip freeze > requirements.txt

# Set production settings in .env
DEBUG=False
DATABASE_URL=postgresql://...

# Run with gunicorn (install first)
pip install gunicorn
gunicorn main:app --workers 4 --worker-class uvicorn.workers.UvicornWorker --bind 0.0.0.0:8000
```

#### Frontend Build
```powershell
# Build production bundle
npm run build

# Serve build folder
npx serve -s build -l 3000

# Or upload build/ to hosting service
```

---

### Keyboard Shortcuts (Frontend)

| Key | Action |
|-----|--------|
| N | Open Notes Highlighter |
| S | Open Summary Tool |
| Q | Open Quiz Generator |
| F | Open Flashcards |
| A | Open Analytics |
| Esc | Close active tool |
| Enter | Send chat message |

---

### API Testing (PowerShell)

```powershell
# Chat
$chat = @{message = "Explain AI"} | ConvertTo-Json
Invoke-RestMethod -Method Post -Uri "http://localhost:8000/api/chat" -Body $chat -ContentType "application/json"

# Summary
$summary = @{text = "Long text here..."} | ConvertTo-Json
Invoke-RestMethod -Method Post -Uri "http://localhost:8000/api/summarize" -Body $summary -ContentType "application/json"

# Quiz
$quiz = @{topic = "Physics"; num_questions = 5} | ConvertTo-Json
Invoke-RestMethod -Method Post -Uri "http://localhost:8000/api/quiz/generate" -Body $quiz -ContentType "application/json"

# Analytics
Invoke-RestMethod http://localhost:8000/api/analytics
```

---

### Log Monitoring

```powershell
# Backend logs (if running with uvicorn)
# Logs appear in terminal

# Frontend logs
# Open browser DevTools (F12) -> Console

# Check for errors
# Backend: Look for red errors in terminal
# Frontend: Check browser console for errors
```

---

### Performance Monitoring

```powershell
# Backend response time
Measure-Command {Invoke-RestMethod http://localhost:8000/health}

# Database size
Get-ChildItem ai_agent.db | Select-Object Name, Length

# Check active connections
netstat -ano | findstr :8000
```

---

### Maintenance Commands

```powershell
# Update Python packages
pip list --outdated
pip install --upgrade package-name

# Update npm packages
npm outdated
npm update

# Backup database
copy ai_agent.db ai_agent.backup.db

# View disk space
Get-PSDrive
```

---

## 📋 Pre-flight Checklist

Before starting:
- [ ] Python 3.8+ installed
- [ ] Node.js 14+ installed
- [ ] Google Gemini API key obtained
- [ ] `.env` files created and configured
- [ ] Dependencies installed (pip & npm)
- [ ] Database initialized
- [ ] Ports 3000 and 8000 available

---

## 🆘 Emergency Commands

```powershell
# Nuclear reset - Backend
cd c:\ai-agent\backend
Remove-Item -Recurse -Force venv
Remove-Item ai_agent.db
python -m venv venv
.\venv\Scripts\activate
pip install -r requirements.txt
python database.py

# Nuclear reset - Frontend
cd c:\ai-agent\frontend
Remove-Item -Recurse -Force node_modules
Remove-Item package-lock.json
npm install
```

---

**Save this file for quick reference! 📌**
