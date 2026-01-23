<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Auction Dashboard Cheat Sheet</title>
<style>
body { font-family: Arial, sans-serif; line-height: 1.6; margin: 30px; }
h1,h2,h3 { color: #2c3e50; }
pre { background: #f4f4f4; padding: 10px; border-left: 5px solid #3498db; overflow-x: auto; }
code { background: #eee; padding: 2px 4px; border-radius: 4px; }
.alert { background: #e74c3c; color: #fff; padding: 5px 10px; display:inline-block; border-radius:4px; }
.success { background: #2ecc71; color: #fff; padding: 5px 10px; display:inline-block; border-radius:4px; }
.input { background: #3498db; color: #fff; padding: 5px 10px; display:inline-block; border-radius:4px; }
table { border-collapse: collapse; width: 100%; margin-bottom: 20px; }
table, th, td { border: 1px solid #ccc; }
th, td { padding: 8px; text-align: left; }
</style>
</head>
<body>

<h1>Auction Dashboard Cheat Sheet</h1>

<h2>1️⃣ GitHub Repository შექმნა</h2>
<pre>https://github.com/new
Repository Name: auction-dashboard
Visibility: Public
Init with README.md ✔
Create Repository ✅</pre>

<h2>2️⃣ Local Folder Setup</h2>
<pre>
mkdir auction-dashboard
cd auction-dashboard
</pre>

<p>Folder Structure:</p>
<pre>
auction-dashboard/
├─ backend/
├─ frontend/
├─ deploy.sh
├─ README.md
└─ .gitignore
</pre>

<h2>3️⃣ Add Backend + Frontend Files</h2>
<ul>
<li>Backend: server.js, scraper.js, calc.js, favorites.js, cron/priceAlerts.js</li>
<li>Frontend: LanguageSwitcher.jsx, VinForm.jsx, FinalDashboard.tsx, Top3Table.tsx, ShippingTable.tsx, locales/ka.js/ru.js/en.js</li>
</ul>

<h2>4️⃣ One-Click Deploy Script</h2>
<pre>chmod +x deploy.sh
./deploy.sh</pre>

<h2>5️⃣ GitHub Push</h2>
<pre>
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/<username>/auction-dashboard.git
git push -u origin main
</pre>

<h2>6️⃣ Local Test</h2>
<pre>
./deploy.sh
Open browser: http://localhost:5000
</pre>
<p>Blue = Inputs, Red = Alerts, Green = Top3 results</p>

<h2>7️⃣ Cloud Deployment</h2>
<table>
<tr><th>Cloud</th><th>Steps</th></tr>
<tr><td>Heroku</td><td>Create App → Connect GitHub → Set Env → Deploy Branch → Open App</td></tr>
<tr><td>Railway</td><td>New Project → Deploy from GitHub → Set Env → Start Project</td></tr>
<tr><td>Vercel</td><td>Import GitHub → Build Command → Output frontend/build → Set Env → Deploy</td></tr>
</table>

<h2>8️⃣ Live Test</h2>
<ul>
<li>Enter VIN + LOT</li>
<li>Toggle Favorites</li>
<li>Check Alerts popup</li>
<li>Switch Languages KA / RU / EN</li>
</ul>

<h2>9️⃣ Continuous Updates</h2>
<ul>
<li>Cron checks every 15 mins</li>
<li>WebSocket sends live price updates</li>
<li>Automatic deploy on GitHub branch push</li>
</ul>

<p>✅ Cheat Sheet Complete! Ready for production</p>

</body>
</html>
