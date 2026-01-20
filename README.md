# auction-dashboard
Auction import dashboard w/ customs, shipping, charts, alerts
auction-dashboard/
├─ backend/
│   ├─ routes/
│   │   ├─ calc.js
│   │   └─ favorites.js
│   ├─ services/
│   │   ├─ shipping.js
│   │   ├─ customs.js
│   │   ├─ summarize.js
│   │   └─ scraper.js
│   ├─ cron/
│   │   └─ priceAlerts.js
│   ├─ server.js
│   └─ package.json
├─ frontend/
│   ├─ components/
│   │   ├─ FinalDashboard.tsx
│   │   ├─ Top3Table.tsx
│   │   ├─ ShippingTable.tsx
│   │   └─ LanguageSwitcher.jsx
│   ├─ pages/
│   │   └─ VinForm.jsx
│   ├─ locales/
│   │   ├─ ka.js
│   │   ├─ ru.js
│   │   └─ en.js
│   ├─ App.jsx
│   ├─ index.js
│   └─ package.json
├─ deploy.sh
├─ README.md
└─ .gitignore
auction-dashboard/
├─ backend/
│   ├─ server.js
│   ├─ routes/
│   │   ├─ calc.js
│   │   └─ favorites.js
│   ├─ services/
│   │   ├─ shipping.js
│   │   ├─ customs.js
│   │   ├─ summarize.js
│   │   └─ scraper.js
│   ├─ cron/
│   │   └─ priceAlerts.js
│   └─ package.json
├─ frontend/
│   ├─ components/
│   │   ├─ FinalDashboard.tsx
│   │   ├─ Top3Table.tsx
│   │   ├─ ShippingTable.tsx
│   │   └─ LanguageSwitcher.jsx
│   ├─ pages/
│   │   └─ VinForm.jsx
│   ├─ locales/
│   │   ├─ ka.js
│   │   ├─ ru.js
│   │   └─ en.js
│   ├─ App.jsx
│   ├─ index.js
│   └─ package.json
├─ deploy.sh
├─ README.md
└─ .gitignore
git clone https://github.com/yourusername/auction-dashboard.git
cd auction-dashboard
export MONGO_URI="your_mongodb_connection_string"
export PORT=5000
chmod +x deploy.sh
./deploy.sh
http://localhost:5000
git init
git add .
git commit -m "Initial commit - Auction Dashboard"
git branch -M main
git remote add origin https://github.com/<შენი‑username>/auction-dashboard.git
git push -u origin main
heroku create auction-dashboard
heroku config:set MONGO_URI="your_mongo_uri"
git push heroku main
# Auction Dashboard

## Features
- VIN/LOT lookup from Copart/IAAI/Bid.cars
- Shipping cost calculation (multiple companies)
- Georgia & Russia customs calculation
- Top 3 most profitable options
- Favorites toggle
- Interactive Chart.js breakdown
- Alerts (WebSocket + cron price checks)
- Multi-language: KA / RU / EN
- Tailwind responsive UI
- One‑click deploy support

## Setup

### Requirements
- Node.js
- MongoDB Atlas (MONGO_URI)
- Git

### Install & Run

```bash
git clone https://github.com/<YOUR_USERNAME>/auction-dashboard.git
cd auction-dashboard

# Backend
cd backend
npm install

# Frontend
cd ../frontend
npm install
export MONGO_URI="your_connection_string"
export PORT=5000
chmod +x deploy.sh
./deploy.sh

