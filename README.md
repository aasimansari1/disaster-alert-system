<div align="center">

# 🚨 Disaster Alert System

### Real-time disaster alerts on an interactive map — with live Socket.IO updates, severity levels, safe zones, and evacuation instructions.

[![React](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev)
[![Node.js](https://img.shields.io/badge/Node.js-18+-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org)
[![Socket.IO](https://img.shields.io/badge/Socket.IO-4-010101?style=for-the-badge&logo=socketdotio&logoColor=white)](https://socket.io)
[![MongoDB](https://img.shields.io/badge/MongoDB-7-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://mongodb.com)
[![Leaflet](https://img.shields.io/badge/Leaflet-Maps-199900?style=for-the-badge&logo=leaflet&logoColor=white)](https://leafletjs.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-22C55E?style=for-the-badge)](LICENSE)

</div>

---

> **When disaster strikes, seconds matter.**
> This system broadcasts geo-tagged alerts to all connected users in real time — showing affected radius, safe zones, evacuation routes, and step-by-step safety instructions on an interactive map.

---

## ✨ Features

<table>
<tr>
<td width="50%">

**🗺️ Interactive Map**
- React Leaflet map with geo-tagged alerts
- Visual affected radius per disaster
- Safe zone markers (shelters, hospitals, evacuation points)
- Click any alert for full details

</td>
<td width="50%">

**⚡ Real-Time Updates**
- Socket.IO pushes new alerts instantly to all connected users
- No page refresh needed
- Live connection status indicator

</td>
</tr>
<tr>
<td width="50%">

**🌪️ Disaster Types**
- Earthquake, Flood, Cyclone, Fire
- Heavy Rainfall, Landslide, Tsunami, Drought
- 4 severity levels: Low / Medium / High / Critical

</td>
<td width="50%">

**🛡️ Safety Tools**
- Step-by-step safety instructions per alert
- Safe zone locations with type (shelter / hospital / evacuation)
- Alert status tracking: Active / Monitoring / Resolved

</td>
</tr>
</table>

---

## 📸 Screenshots

| Live Map View | Alert Details |
|:---:|:---:|
| ![Map](client/public/map.png) | ![Detail](client/public/detail.png) |

---

## ⚡ Quick Start

```bash
git clone https://github.com/aasimansari1/disaster-alert-system.git
cd disaster-alert-system

# Backend
cd server
cp .env.example .env     # add MONGO_URI and JWT_SECRET
npm install
npm start                # → http://localhost:5000

# Frontend (new terminal)
cd ../client
npm install
npm start                # → http://localhost:3000
```

---

## 🔧 Environment Variables

```env
# server/.env
MONGO_URI=mongodb://localhost:27017/disaster-alerts
JWT_SECRET=your-secret-key
PORT=5000
NODE_ENV=development

# Optional — email notifications on critical alerts
MAIL_HOST=smtp.gmail.com
MAIL_USER=your@gmail.com
MAIL_PASS=your-app-password
```

---

## 🏗️ Architecture

```
  Browser A                Browser B                Browser C
     │                        │                        │
     └──────────────┬──────────────────────────────────┘
                    │  Socket.IO (real-time)
                    ▼
          ┌─────────────────┐
          │   Node.js /     │
          │   Express       │
          │   Socket.IO     │
          └────────┬────────┘
                   │
                   ▼
          ┌─────────────────┐
          │    MongoDB      │
          │  (alerts, users,│
          │   safe zones)   │
          └─────────────────┘

  New alert posted → Socket.IO broadcasts to ALL connected clients instantly
```

---

## 📡 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register user |
| POST | `/api/auth/login` | Login, returns JWT |
| GET | `/api/alerts` | Get all active alerts |
| POST | `/api/alerts` | Create new alert *(auth required)* |
| GET | `/api/alerts/:id` | Get alert details |
| PATCH | `/api/alerts/:id` | Update alert status |
| GET | `/api/alerts/nearby` | Alerts within radius of coords |

---

## 🗂️ Project Structure

```
disaster-alert-system/
├── client/                     # React frontend
│   └── src/
│       ├── components/
│       │   ├── Map/            # React Leaflet map + markers
│       │   ├── Alerts/         # Alert list, detail, filters
│       │   ├── Charts/         # Chart.js disaster analytics
│       │   └── Layout/         # Navbar, sidebar
│       ├── context/            # Auth, Socket context
│       ├── hooks/              # useAlerts, useSocket, useLocation
│       ├── pages/              # Dashboard, Map, Alerts, Login
│       └── services/           # Axios API client
└── server/
    ├── config/                 # MongoDB connection
    ├── controllers/            # Alert, auth, user logic
    ├── middleware/             # JWT auth, rate limiting, helmet
    ├── models/                 # Alert (geo + severity), User
    ├── routes/                 # alerts, auth, users
    ├── socket/                 # Socket.IO event handlers
    └── index.js                # Entry point
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 18, React Leaflet, Chart.js, Framer Motion |
| Real-Time | Socket.IO (client + server) |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose (GeoJSON 2dsphere index) |
| Auth | JWT, bcryptjs |
| Security | Helmet, express-rate-limit, express-validator |
| Notifications | Nodemailer (email alerts) |

---

## 🗺️ Roadmap

- [ ] Push notifications (PWA / Firebase)
- [ ] SMS alerts via Twilio
- [ ] Government API integration for verified alerts
- [ ] Offline mode (service worker)
- [ ] Multi-language support

---

## 🤝 Contributing

```bash
git checkout -b feature/your-feature
git commit -m 'Add your feature'
git push origin feature/your-feature
```

---

## 📄 License

MIT © [Mohd Aasim Ansari](https://github.com/aasimansari1)

---

<div align="center">

**Built to keep people safe. If this is useful to you, please ⭐ star the repo!**

</div>
