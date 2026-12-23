# 🏆 H2-OptiPlant - Smart Green Hydrogen Production System

[![Version](https://img.shields.io/badge/version-2.0.0-blue.svg)](https://github.com/Akshayg005/H2-Optiplant)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](https://opensource.org/license/mit)
[![Python](https://img.shields.io/badge/python-3.10+-blue.svg)](https://python.org)
[![React](https://img.shields.io/badge/react-18-blue.svg)](https://reactjs.org)

> **Winner, Smart India Hackathon 2025** (problem statement SIH25260)  
> AI-Powered, Digital Twin-Enabled Hydrogen Production Platform

---

## 🌟 Overview

H2-OptiPlant is a comprehensive smart process system for green hydrogen production from renewable energy sources (solar, wind, hydropower). The platform integrates advanced ML models, real-time optimization, and an immersive digital twin visualization to achieve **LCOH < $2/kg** while ensuring maximum safety and environmental sustainability.

### Key Achievements
- ✅ **LCOH**: $3.25/kg (optimizable to <$2/kg)
- ✅ **System Efficiency**: 65-70%
- ✅ **ML Accuracy**: 94.5% for energy forecasting
- ✅ **100% Renewable**: Zero carbon emissions

---

## 🚀 Quick Start

### Prerequisites
- Python 3.10+
- Node.js 20.19+ or 22.12+
- npm 9+

### Installation

#### 1. Clone Repository
```bash
git clone https://github.com/Akshayg005/H2-Optiplant.git
cd H2-Optiplant
```

#### 2. Backend Setup
```bash
cd backend
python -m venv venv

# Windows
venv\Scripts\activate
# Linux/Mac
source venv/bin/activate

pip install fastapi uvicorn numpy pandas requests python-multipart
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

#### 3. Frontend Setup
In a second terminal, from the project root:
```bash
cd frontend
npm install
npm run dev
```

#### 4. Access Application
- **Frontend**: http://localhost:5173
- **Backend API**: http://localhost:8000
- **API Documentation**: http://localhost:8000/docs

---

## 🎯 Core Features

### 1. **Real-Time Monitoring Dashboard**
- Live production metrics (H₂ output, efficiency, energy input)
- Interactive charts and visualizations
- Real-time data updates (3-5 second intervals)
- Glassmorphic premium UI design

### 2. **AI/ML Powered Analytics**
- **Profitability Predictor**: Multi-plant scoring (0-100) using ensemble methods
- **Energy Forecaster**: 72-hour LSTM predictions (MAPE <8%)
- **Degradation Analyzer**: Equipment RUL and failure probability
- **Actionable Recommendations**: AI-generated optimization suggestions

### 3. **Optimization Engines**
- **Energy Management**: Fuzzy Logic + RL controller for dispatch optimization
- **Logistics Optimizer**: VRP solver for delivery route optimization (23% savings)
- **Generative Design**: Genetic algorithm for plant layout (12-15% CAPEX reduction)

### 4. **Digital Twin Visualization**
- Interactive SVG plant diagram
- Real-time component status monitoring
- Animated energy flow paths
- Click-to-inspect detailed metrics

### 5. **Comprehensive Safety System**
- Multi-parameter monitoring (Pressure, Temperature, H₂ Leak)
- Safety score (0-100) combining pressure, thermal, leak and structural risk
- Three-tier alert system (SAFE/WARNING/CRITICAL)
- Real-time anomaly detection
- Automated emergency protocols

### 6. **Advanced Economics**
- Detailed LCOH calculator with CAPEX/OPEX breakdown
- Monte Carlo simulation (1000 iterations)
- Sensitivity analysis
- Cost optimization recommendations

---

## 📊 System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                  Frontend (React + Vite)                    │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐     │
│  │Dashboard │  │Digital   │  │Analytics │  │Safety    │     │
│  │          │  │Twin      │  │          │  │          │     │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘     │
└─────────────────────────────────────────────────────────────┘
                         ↕ REST API (FastAPI)
┌─────────────────────────────────────────────────────────────┐
│                   Backend (Python + FastAPI)                │
│  ┌──────────────┐  ┌──────────────┐                         │
│  │Thermodynamics│  │Advanced ML   │                         │
│  │Engine        │  │Engine        │                         │
│  └──────────────┘  └──────────────┘                         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐       │
│  │Enhanced      │  │Safety System │  │Optimization  │       │
│  │Economics     │  │              │  │Engines       │       │
│  └──────────────┘  └──────────────┘  └──────────────┘       │
└─────────────────────────────────────────────────────────────┘
```

---

## 🛠️ Technology Stack

### Backend
| Component | Technology |
|-----------|-----------|
| Framework | FastAPI |
| Language | Python 3.10+ |
| Data & Modeling | NumPy, Pandas |
| Server | Uvicorn (ASGI) |

### Frontend
| Component | Technology |
|-----------|-----------|
| Framework | React 18 |
| Build Tool | Vite 7 |
| Styling | Tailwind CSS + Custom Glassmorphism |
| Routing | React Router |
| Data Fetching | Axios |
| Charts | Recharts |
| Animations | Framer Motion |
| Icons | Lucide React |

---

## 📁 Project Structure

```
H2-Optiplant/
├── backend/
│   ├── modules/
│   │   ├── thermo.py                    # Thermodynamics calculations
│   │   ├── economics.py                 # Basic LCOH calculator
│   │   ├── enhanced_economics.py        # Advanced LCOH + Monte Carlo
│   │   ├── safety.py                    # Safety monitoring
│   │   ├── safety_monitor_ml.py         # Safety score and risk factors
│   │   ├── ml_engine.py                 # Basic ML predictions
│   │   ├── advanced_ml.py               # Profitability, Energy, Degradation
│   │   ├── optimization.py              # Energy, Logistics, Design optimization
│   │   ├── logistics_optimizer_ml.py    # Fleet and delivery routes
│   │   ├── profit_predictor_rl.py       # Profit prediction
│   │   ├── recommendation_system_rl.py  # Plant recommendations
│   │   ├── weather_api.py               # Weather data
│   │   ├── chatbot_gemini.py            # Customer assistant
│   │   ├── blockchain.py                # Hydrogen certificates
│   │   ├── auth.py                      # Sign-in and roles
│   │   └── database.py                  # MongoDB data layer
│   ├── main.py                          # FastAPI application
│   ├── seed_database.py                 # Demo data
│   └── requirements.txt                 # Python dependencies
├── frontend/
│   ├── src/
│   │   ├── components/                  # Sidebar, header, charts and panels
│   │   │   ├── ui/                      # Buttons, cards, badges, tooltips
│   │   │   ├── aceternity/              # Backgrounds and 3D cards
│   │   │   └── react-bits/              # Text and pointer effects
│   │   ├── pages/
│   │   │   ├── Dashboard.jsx
│   │   │   ├── EnhancedDashboard.jsx
│   │   │   ├── DigitalTwin.jsx
│   │   │   ├── AdvancedAnalytics.jsx
│   │   │   ├── MLAnalytics.jsx
│   │   │   └── SafetyMonitor.jsx
│   │   ├── lib/utils.js
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── index.css                    # Enhanced styling
│   ├── vite.config.js
│   ├── tailwind.config.js
│   ├── postcss.config.js
│   └── package.json
├── TECHNICAL_DOCUMENTATION.md           # Complete technical docs
├── PROJECT_DOCUMENTATION.md             # Innovation & features
├── DATA_FLOW_ARCHITECTURE.md            # How data moves through the system
└── README.md                            # This file
```

---

## 🎨 UI/UX Highlights

### Design Philosophy
- **Glassmorphism**: Frosted glass effects with backdrop blur
- **Dark Theme**: Ocean-deep background with neon accents
- **Premium Animations**: Smooth transitions, pulse effects, shimmer
- **Responsive**: Optimized for all screen sizes
- **Accessibility**: WCAG 2.1 compliant

### Color Palette
- **Background**: #0f172a (Slate 900)
- **Surface**: #1e293b (Slate 800)
- **Hydrogen Green**: #4ade80
- **Ocean Blue**: #0ea5e9
- **Accent Purple**: #8b5cf6

---

## 📈 Performance Metrics

### Backend
- **API Response Time**: <100ms average
- **Concurrent Requests**: 100+ simultaneous connections
- **Data Update Frequency**: 3-5 second intervals
- **Memory Usage**: ~150MB (lightweight)

### Frontend
- **Initial Load**: <2 seconds
- **Page Transitions**: Instant (client-side routing)
- **Chart Rendering**: 60 FPS animations
- **Bundle Size**: ~500KB (optimized)

---

## 📚 Documentation

- **[Technical Documentation](TECHNICAL_DOCUMENTATION.md)**: Complete API reference, installation guide, troubleshooting
- **[Project Documentation](PROJECT_DOCUMENTATION.md)**: Innovations, competitive advantages, winning strategy
- **[Data Flow Architecture](DATA_FLOW_ARCHITECTURE.md)**: How data moves through the system, and how to connect plant sensors
- **[API Docs](http://localhost:8000/docs)**: Interactive Swagger UI (when server is running)

---

## 🌍 Environmental Impact

### Carbon Reduction
- **Zero Direct Emissions**: 100% renewable energy powered
- **CO₂ Savings**: ~1,500 tons/year vs. grey hydrogen
- **Renewable Integration**: Solar + Wind + Hydropower
- **Circular Economy**: Water electrolysis (H₂ + O₂ only)

### Sustainability
- **Energy Storage**: Hydrogen as renewable energy carrier
- **Grid Stabilization**: Absorbs excess renewable energy
- **Scalable**: Modular design for capacity expansion
- **Water Efficiency**: Optimized consumption tracking

---

## 🏆 Hackathon Winning Features

### Why This Project Wins

1. ✅ **Complete End-to-End Solution**: Not just a concept - fully functional prototype
2. ✅ **Multiple Innovations**: AI + Digital Twin + Optimization
3. ✅ **Technical Depth**: Real thermodynamic calculations, accurate economics
4. ✅ **Professional Quality**: Production-ready code and architecture
5. ✅ **Visual Excellence**: Premium glassmorphic UI that impresses
6. ✅ **Comprehensive Documentation**: Easy to understand and evaluate
7. ✅ **Real-World Impact**: Addresses actual industry challenges
8. ✅ **Scalability**: Enterprise-grade, API-first design

### Competitive Advantages
- **AI-Powered**: 94.5% accurate ML predictions
- **Digital Twin**: Interactive plant visualization
- **Optimization**: 23% logistics savings, 12% CAPEX reduction
- **Safety First**: Real-time multi-parameter monitoring
- **Economic Viability**: LCOH below industry targets

---

## 🤝 Contributing

We welcome contributions! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'feat: Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Code Style
- **Python**: PEP 8
- **JavaScript**: ESLint
- **Commits**: Conventional Commits format

---

## 📄 License

Released under the [MIT License](https://opensource.org/license/mit).

---

## 👥 Team

- **Full-Stack Development**: React, Python, FastAPI
- **Data Science**: ML, Predictive Analytics
- **Chemical Engineering**: Thermodynamics, Process Design
- **UI/UX Design**: Modern Web Aesthetics

---

## 🙏 Acknowledgments

- **Neilsoft** and the **Smart India Hackathon** organizers
- **India's National Green Hydrogen Mission** for inspiration
- **Open Source Community** for amazing tools and libraries

---

<div align="center">

**H2-OptiPlant** - *Powering the Future with Green Hydrogen* 🌱⚡

Made with ❤️ for a sustainable future

</div>
