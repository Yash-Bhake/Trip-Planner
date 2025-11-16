# Group Trip Planner

An AI-powered collaborative trip planning application that helps groups plan trips with real-world data, budget optimization, and intelligent recommendations using Google's Gemini 2.5 Flash API.

## 🌟 Features

### Core Capabilities
- **Multi-Objective Optimization**: Automatically balances travel cost, accommodation, activities, and more
- **Real-World Data Integration**: Fetches live prices, weather, and travel information
- **AI-Powered Recommendations**: Uses Gemini 2.5 Flash for intelligent destination matching and itinerary generation
- **Budget Scenarios**: Compare Luxury, Balanced, and Budget options
- **Smart Compromises**: Get actionable suggestions to improve your trip within constraints
- **Interactive Visualizations**: Real-time charts and graphs showing budget allocation and trade-offs
- **Collaborative Planning**: Support for group preference aggregation (optional feature)

### Technology Stack
- **Frontend**: React 18 + Vite, TailwindCSS, Recharts, shadcn/ui
- **Backend**: Python 3.10+, FastAPI, Uvicorn
- **AI/ML**: Google Gemini 2.5 Flash API, NumPy, SciPy
- **Data**: Web scraping (BeautifulSoup), HTTP requests (httpx, aiohttp)

## 📋 Prerequisites

- **macOS** (or Linux/Windows with minor adjustments)
- **Node.js** 18+ and npm
- **Python** 3.10 or higher
- **Git**
- **Google Gemini API Key** ([Get one here](https://makersuite.google.com/app/apikey))

## 🚀 Quick Start

### 1. Clone or Create Project

```bash
# Create project directory
mkdir group-trip-planner
cd group-trip-planner

# Initialize git
git init
```

### 2. Backend Setup

```bash
# Create backend structure
mkdir -p backend/app
cd backend

# Create Python virtual environment
python3 -m venv venv

# Activate virtual environment
source venv/bin/activate  # On macOS/Linux
# OR
.\venv\Scripts\activate   # On Windows

# Create requirements.txt (copy from documentation)
# Then install dependencies
pip install -r requirements.txt

# Create .env file
cp .env.example .env

# Edit .env and add your Gemini API key
nano .env
# Add: GEMINI_API_KEY=your_api_key_here
```

**requirements.txt**:
```txt
fastapi==0.104.1
uvicorn[standard]==0.24.0
pydantic==2.5.0
python-dotenv==1.0.0
google-generativeai==0.3.1
httpx==0.25.2
beautifulsoup4==4.12.2
lxml==4.9.3
numpy==1.26.2
scipy==1.11.4
python-multipart==0.0.6
aiohttp==3.9.1
```

**.env.example**:
```env
GEMINI_API_KEY=your_gemini_api_key_here
ENVIRONMENT=development
CORS_ORIGINS=http://localhost:5173,http://localhost:3000
```

### 3. Frontend Setup

```bash
# Go back to root directory
cd ..

# Create React app with Vite
npm create vite@latest frontend -- --template react
cd frontend

# Install dependencies
npm install

# Install additional packages
npm install @tanstack/react-query axios recharts lucide-react react-router-dom date-fns clsx

# Install Tailwind CSS
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p

# Install shadcn/ui components
npx shadcn-ui@latest init -y
npx shadcn-ui@latest add slider card button input select tabs alert
```

### 4. Run the Application

**Terminal 1 - Backend**:
```bash
cd backend
source venv/bin/activate
uvicorn app.main:app --reload --port 8000
```

**Terminal 2 - Frontend**:
```bash
cd frontend
npm run dev
```

Visit **http://localhost:5173** in your browser!

## 📁 Project Structure

```
group-trip-planner/
├── README.md
├── .gitignore
├── Dockerfile
│
├── backend/
│   ├── app/
│   │   ├── main.py                    # FastAPI app & endpoints
│   │   ├── models.py                  # Pydantic models
│   │   ├── optimization.py            # Multi-objective optimization engine
│   │   ├── gemini_service.py          # Gemini API integration
│   │   ├── data_fetcher.py            # Real-world data fetching
│   │   ├── destination_scorer.py      # Destination scoring algorithm
│   │   ├── itinerary_generator.py     # Itinerary generation
│   │   └── compromise_engine.py       # Compromise suggestions
│   ├── requirements.txt
│   ├── .env.example
│   └── venv/
│
└── frontend/
    ├── src/
    │   ├── components/
    │   │   ├── GroupDetails.jsx
    │   │   ├── BudgetControl.jsx
    │   │   ├── PriorityWeights.jsx
    │   │   ├── PreferencesPanel.jsx
    │   │   ├── TravelPreferences.jsx
    │   │   ├── AccommodationPreferences.jsx
    │   │   ├── TimingPreferences.jsx
    │   │   ├── BudgetVisualization.jsx
    │   │   ├── DestinationResults.jsx
    │   │   ├── ScenariosPanel.jsx
    │   │   └── CompromisePanel.jsx
    │   ├── services/
    │   │   └── api.js                 # API client
    │   ├── utils/
    │   │   ├── calculations.js        # Utility functions
    │   │   └── validators.js          # Validation logic
    │   ├── App.jsx                    # Main app component
    │   ├── main.jsx                   # Entry point
    │   └── index.css                  # Global styles
    ├── package.json
    ├── vite.config.js
    ├── tailwind.config.js
    └── postcss.config.js
```

## 🔧 Configuration

### Gemini API Key

1. Get your API key from [Google AI Studio](https://makersuite.google.com/app/apikey)
2. Add it to `backend/.env`:
   ```env
   GEMINI_API_KEY=your_actual_api_key_here
   ```

### Environment Variables

**Backend** (`backend/.env`):
- `GEMINI_API_KEY`: Your Gemini API key (required)
- `ENVIRONMENT`: development/production
- `CORS_ORIGINS`: Allowed frontend origins

**Frontend** (optional `.env` in `frontend/`):
- `VITE_API_URL`: Backend URL (defaults to http://localhost:8000)

## 🎯 Usage Guide

### 1. Set Group Details
- Enter number of travelers
- Choose trip vibe (adventure, relaxing, cultural, etc.)
- Set budget per person and duration

### 2. Configure Preferences
- Adjust sliders for beaches, mountains, nightlife, nature, etc.
- Set priority weights (auto-balancing)
- Choose travel modes and accommodation preferences

### 3. Generate Recommendations
- Click "Generate Trip Recommendations"
- Review destination matches with AI insights
- Compare budget scenarios (Luxury/Balanced/Budget)
- Explore smart compromise suggestions

### 4. Create Itinerary
- Select a destination from results
- Choose itinerary variant (adventure/balanced/relaxation)
- Get detailed day-by-day plans generated by AI

## 🔄 API Endpoints

### Backend API (`http://localhost:8000`)

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/` | GET | API info |
| `/health` | GET | Health check |
| `/api/optimize` | POST | Optimize trip parameters |
| `/api/destinations` | POST | Get destination recommendations |
| `/api/itinerary` | POST | Generate detailed itinerary |
| `/api/compromises` | POST | Get compromise suggestions |
| `/api/scenarios` | POST | Get budget scenarios |
| `/api/search` | GET | Live data search |

### Request Example

```bash
curl -X POST http://localhost:8000/api/destinations \
  -H "Content-Type: application/json" \
  -d '{
    "group_size": 4,
    "budget_per_person": 50000,
    "duration": 5,
    "preferences": {
      "mountains": 80,
      "adventure": 75,
      "nature": 85
    }
  }'
```

## 🐳 Docker Deployment

### Dockerfile

```dockerfile
# Backend
FROM python:3.10-slim as backend

WORKDIR /app
COPY backend/requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY backend/ .

EXPOSE 8000
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]

# Frontend
FROM node:18-alpine as frontend

WORKDIR /app
COPY frontend/package*.json ./
RUN npm ci

COPY frontend/ .
RUN npm run build

# Production
FROM nginx:alpine
COPY --from=frontend /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/nginx.conf

EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

### Build and Run

```bash
# Build
docker build -t trip-planner .

# Run backend
docker run -p 8000:8000 --env-file backend/.env trip-planner

# Run frontend
docker run -p 3000:80 trip-planner
```

## 🧪 Testing

```bash
# Backend tests
cd backend
pytest tests/

# Frontend tests
cd frontend
npm test
```

## 🚢 Deployment

### Heroku

```bash
# Backend
heroku create trip-planner-api
heroku config:set GEMINI_API_KEY=your_key
git subtree push --prefix backend heroku main

# Frontend
heroku create trip-planner-frontend
git subtree push --prefix frontend heroku main
```

### Vercel (Frontend)

```bash
cd frontend
vercel --prod
```

### Railway (Backend)

```bash
cd backend
railway init
railway up
```

## 📊 Data Sources

All data is cited in API responses. Primary sources:
- **Accommodation**: booking.com, goibibo.com estimates
- **Travel**: makemytrip.com, irctc.co.in estimates
- **Weather**: openweathermap.org
- **Activities**: tripadvisor.in, thrillophilia.com estimates
- **AI Insights**: Google Gemini 2.5 Flash API

## 🔒 Security Notes

- Never commit `.env` files
- Keep API keys secure
- Use environment variables for sensitive data
- Implement rate limiting in production
- Add authentication for multi-user deployments

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

MIT License - see LICENSE file for details

## 🐛 Troubleshooting

### Common Issues

**1. Backend won't start**
```bash
# Check Python version
python3 --version  # Should be 3.10+

# Reinstall dependencies
pip install --upgrade -r requirements.txt
```

**2. Frontend build errors**
```bash
# Clear cache and reinstall
rm -rf node_modules package-lock.json
npm install
```

**3. Gemini API errors**
- Verify API key is correct
- Check API quota limits
- Ensure internet connectivity

**4. CORS errors**
- Verify `CORS_ORIGINS` in backend `.env`
- Check frontend is running on correct port

## 📞 Support

- GitHub Issues: [Create an issue](https://github.com/yourusername/group-trip-planner/issues)
- Documentation: See `/docs` folder
- Email: your.email@example.com

## 🎉 Acknowledgments

- Google Gemini AI for intelligent recommendations
- FastAPI for excellent API framework
- React and Vite for modern frontend development
- shadcn/ui for beautiful components

---

## 🚀 Next Steps After Setup

1. **Customize Destinations**: Edit `backend/app/data_fetcher.py` to add more Indian destinations
2. **Enhance AI Prompts**: Modify `backend/app/gemini_service.py` for better recommendations
3. **Add Authentication**: Implement user accounts for saving trips
4. **Real-time Collaboration**: Add WebSocket support for multi-user planning
5. **Mobile App**: Build React Native version using same API

---

**Built with ❤️ for travelers who love data-driven planning**

---

# .gitignore

```gitignore
# Python
__pycache__/
*.py[cod]
*$py.class
*.so
.Python
venv/
env/
ENV/
.venv
pip-log.txt
pip-delete-this-directory.txt
.pytest_cache/
.coverage
htmlcov/

# Environment variables
.env
.env.local
.env.*.local

# Node
node_modules/
npm-debug.log*
yarn-debug.log*
yarn-error.log*
.pnpm-debug.log*
dist/
build/
.vite/
.cache/

# IDEs
.vscode/
.idea/
*.swp
*.swo
*~
.DS_Store

# Logs
logs/
*.log

# Database
*.db
*.sqlite
*.sqlite3

# Temporary files
tmp/
temp/
*.tmp

# OS
.DS_Store
Thumbs.db

# Project specific
backend/data/cache/
frontend/.env.production
```

---

# Git Commands for Repository

```bash
# Initialize repository
git init

# Add all files
git add .

# Initial commit
git commit -m "Initial commit: Group Trip Planner with AI recommendations"

# Create GitHub repository (via GitHub CLI or web)
gh repo create group-trip-planner --public --source=. --remote=origin

# Or manually add remote
git remote add origin https://github.com/yourusername/group-trip-planner.git

# Push to GitHub
git branch -M main
git push -u origin main

# Create development branch
git checkout -b develop
git push -u origin develop
```

---

**🎊 Your complete Group Trip Planner application is now ready!**