# AI Money Mentor

## Live Demo

- **Frontend (Vercel):** [https://ai-money-mentor-azure.vercel.app](https://ai-money-mentor-azure.vercel.app)
- **Backend API (Render):** [https://ai-money-mentor-lvdl.onrender.com](https://ai-money-mentor-lvdl.onrender.com)
- **API Health Check:** [https://ai-money-mentor-lvdl.onrender.com/api/health-check](https://ai-money-mentor-lvdl.onrender.com/api/health-check)


Intelligent financial planning web application with three core modules:

- **FIRE Path Planner** — Personalized month-by-month roadmap to Financial Independence
- **Money Health Score** — Multi-dimensional financial wellness evaluation
- **Tax Wizard** — Old vs New regime comparison with optimization strategies

## Tech Stack

- **Frontend:** React 18 + Vite + TailwindCSS + Recharts
- **Backend:** Flask (Python)
- **APIs:** Alpha Vantage, Eulerpool, MFAPI, Hugging Face Inference

## Setup

### 1. Environment variables

Copy `.env` and fill in your API keys:

### 2. Backend

```bash
cd backend
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python app.py
```

Backend runs on `http://localhost:5000`.

### 3. Frontend

```bash
cd frontend
npm install
npm run dev
```

Frontend runs on `http://localhost:5173` and proxies API requests to the backend.
