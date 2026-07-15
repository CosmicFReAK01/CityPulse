# 🏙️ CityPulse — Urban Intelligence Platform

> **Empowering citizens and administrators to build smarter, safer, and more connected cities.**

CityPulse is a full-stack urban intelligence platform built for a hackathon. It gives citizens, planners, and city administrators a single dashboard to monitor infrastructure, track real estate, analyze growth metrics, report issues, view traffic patterns, and receive real-time alerts — all on top of a live interactive map of the city.

---

## 🌟 Unique Selling Points (USPs)

| USP | Description |
|-----|-------------|
| 🗺️ **Live Interactive Map** | Leaflet.js-powered city map with clickable issue pins, real-time markers, user geolocation, and layer controls |
| 📊 **Multi-Metric Dashboard** | Single-screen overview of infrastructure projects, congestion, hazards, and reports with animated counters |
| 🚨 **Citizen Issue Reporting** | Anyone can pin a location on the map and report potholes, traffic light faults, water leaks, sewage issues and more |
| 📈 **Growth Analytics** | Historical population, housing, and economic growth charts with annual/quarterly/monthly views |
| 🏗️ **Infrastructure Tracker** | Project cards with status badges (Active / Completed / Planned), budget, timeline, and category filters |
| 🏠 **Real Estate Hub** | Featured property listings, new developments, and market trend analysis |
| 🚦 **Traffic Patterns** | Daily traffic charts, congestion heatmaps by area, and a live incident feed |
| 🔔 **Smart Alerts Panel** | Categorised alerts (Critical / Warning / Info) with dismiss, mark-as-read, and notification badge |
| ⚙️ **Multilingual Settings** | Appearance (dark/light/auto), font size, notification preferences, and language selection |
| 📶 **Offline-first Reporting** | Reports are saved to localStorage when the backend is offline — no data is ever lost |
| 📱 **Fully Responsive** | Mobile-first layout with slide-in sidebar, swipe gestures, and touch-optimised controls |
| 🔐 **Auth Flow** | Sign Up page with full form validation, password show/hide toggle, and Google/Facebook sign-up hooks |

---

## 📸 Pages & Features

### 1. 🏠 Homepage — `UI/Main.html`
- Full-screen video background (india.mp4)
- Entry point for the platform

### 2. 📊 Dashboard — `UI/dashboard.html`
- KPI cards: Active Projects, Completed Projects, Reported Hazards, Congestion Points
- Infrastructure project list with status badges and budgets
- Recent alerts sidebar
- Chart.js visualisations
- Animated stat counters

### 3. 🗺️ Interactive Map — `UI/1.html`
- Leaflet.js map centred on New Delhi (28.6139°N, 77.2090°E)
- Click anywhere to drop a report pin with coordinates displayed
- Issue report form: type, description, optional contact
- Live statistics panel (Projects / Alerts / Reports / Congestion)
- My Location button (Geolocation API)
- Reset View button
- Swipe-to-open sidebar on mobile
- Reports persisted to localStorage (offline-safe)

### 4. 🏗️ Infrastructure — `UI/Infrastructure.html`
- Filter by category and status
- Project cards with progress indicators
- Budget and timeline metadata
- Annual / Quarterly / Monthly view toggle

### 5. 🏠 Real Estate Hub — `UI/Real Estate.html`
- Featured property listings with price, area, bedrooms
- Market trend charts
- New development projects with developer info and investment size

### 6. 📈 Growth Metrics — `UI/Growth Metrics Interface.html`
- Annual / Quarterly / Monthly toggle
- Filter by metric type and year range
- Urban Growth Trends line chart (Population, Housing, Economic)
- Growth Distribution doughnut chart
- Key Indicators: Population Density, New Construction, Employment Rate, Infrastructure Investment
- Recent Development Projects list

### 7. 🚦 Traffic Patterns — `UI/Traffic Patterns Interface.html`
- Daily traffic patterns bar chart
- Congestion by area bar chart
- Recent traffic incidents list (collision, construction, congestion)

### 8. 🔔 Alerts — `UI/alter.html`
- Categorised alert system: Critical, Warning, Info
- Notification badge on header bell icon
- Mark individual alerts as read / dismiss

### 9. ⚙️ Settings — `UI/setting.html`
- Appearance: Dark / Light / Auto theme, accent colour, font size
- Account: Profile information, change password
- Notifications: Email alerts, push notifications, weekly digest
- Language: Application language, content language (multilingual data-i18n system)

### 10. 🔐 Sign Up / Login — `UI/singup.html`
- Full form validation (name, email, password length, confirm match)
- Show / hide password toggle
- Google & Facebook sign-up hooks (toast feedback)
- Video background
- On success: loading spinner → redirect to dashboard

---

## 🗂️ File Structure

```
Hackathon/
├── UI/                                      # All frontend pages
│   ├── Main.html                            # Homepage (video background)
│   ├── dashboard.html                       # Main dashboard
│   ├── 1.html                               # Interactive map + issue reporting
│   ├── Infrastructure.html                  # Infrastructure tracker
│   ├── Real Estate.html                     # Real estate listings
│   ├── Growth Metrics Interface.html        # Growth analytics
│   ├── Traffic Patterns Interface.html      # Traffic data
│   ├── alter.html                           # Alerts & notifications
│   ├── setting.html                         # User settings
│   ├── singup.html                          # Sign up / login
│   ├── Footer.html                          # Shared footer component
│   ├── style.css                            # Global stylesheet
│   ├── homepage.css                         # Homepage-specific styles
│   ├── index.js                             # Shared JS utilities
│   ├── india.mp4                            # Background video (homepage)
│   ├── video1.mp4                           # Background video (sign up)
│   ├── MAP.jpg                              # Map fallback image
│   └── 1.jpg / 2.jpg / 3.jpg               # Property / UI images
│
├── Maps/                                    # Backend server
│   └── server/                              # Express.js + MongoDB API
│
├── README.md                                # This file
├── SETUP_COMPLETE.md                        # Setup verification notes
├── SYSTEM_STATUS.md                         # System health status
├── package.json                             # Node.js dependencies
├── comprehensive_test.js                    # API test suite
├── test_frontend.html                       # Frontend integration test
├── test_sse.html                            # SSE real-time test
├── start_project.bat                        # Windows one-click launcher
└── start_citypulse.bat                      # Windows full-stack launcher
```

---

## 🛠️ Tech Stack

### Frontend

| Technology | Purpose |
|-----------|---------|
| HTML5 / Vanilla CSS / Vanilla JS | Core structure, styling, logic |
| Tailwind CSS (CDN) | Utility classes on select pages |
| Chart.js | All charts and visualisations |
| Leaflet.js | Interactive map engine |
| Font Awesome 6 | Icons throughout |
| Google Fonts — Inter | Typography |
| CSS Variables + Glassmorphism | Design system / dark theme |
| localStorage | Offline report persistence |
| Geolocation API | "My Location" on map |

### Backend

| Technology | Purpose |
|-----------|---------|
| Node.js + Express.js | REST API server |
| MongoDB Atlas | Cloud database |
| Mongoose | ODM / schema validation |
| Server-Sent Events (SSE) | Real-time live updates to frontend |
| CORS | Cross-origin API access |

---

## 🚀 Quick Start

### Option A — Open Without Backend (Recommended for Demo)

Just open any HTML file directly in your browser. All pages work standalone:

```
UI/dashboard.html     → Main dashboard
UI/1.html             → Interactive map
UI/singup.html        → Sign up page
```

> Reports auto-save to `localStorage` when no backend is running — no data lost.

### Option B — Full Stack (with live database)

**1. Start the Maps / API Server:**
```bash
cd Maps/server
npm install
npm run dev
# Server starts on http://localhost:4000
```

**2. Open the app:**
```
UI/Main.html   → Start here
```

**Windows shortcut:**
```
Double-click start_citypulse.bat
```

---

## 🔌 API Reference

**Base URL:** `http://localhost:4000`

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/health` | Server health check |
| `GET` | `/state` | All data — projects, alerts, reports, congestion |
| `GET` | `/reports` | All submitted issue reports |
| `POST` | `/reports` | Submit a new issue report |
| `POST` | `/projects` | Create a new infrastructure project |
| `POST` | `/alerts` | Create a new alert |
| `POST` | `/congestion` | Report a congestion event |
| `GET` | `/events` | SSE stream for real-time updates |

---

## 🗄️ Database Schema (MongoDB Atlas)

**Database:** `City-Pulse`

### `reports` collection
```js
{
  reporterId:  String,           // "citizen_<timestamp>"
  contact:     String,           // Optional phone or email
  description: String,           // Issue description
  photoUrl:    String,           // Optional image URL
  location:    { lat, lng },     // Map pin coordinates
  kind:        String,           // "pothole" | "traffic_light" | etc.
  status:      String,           // "pending" | "resolved"
  createdAt:   Date
}
```

### `projects` collection
```js
{
  name:               String,
  description:        String,
  category:           String,    // "road" | "housing" | "utilities" | etc.
  status:             String,    // "active" | "completed" | "planned"
  location:           { lat, lng },
  startedAt:          Date,
  expectedCompletion: Date,
  lastUpdatedAt:      Date
}
```

---

## 🐛 Troubleshooting

| Problem | Likely Cause | Fix |
|---------|-------------|-----|
| "Network error" on Submit Report | Backend not running | Reports auto-save to localStorage — works without server |
| Charts not rendering | DOMContentLoaded timing | Fixed — IIFE now used instead |
| Dashboard link 404 | Case-sensitive filename | Fixed — dashboard.html (lowercase) |
| Map tiles not loading | No internet | Check connection; tiles need CDN access |
| Video not playing | Browser autoplay policy | Already set to muted — should autoplay in all modern browsers |
| Port 4000 in use | Another process | Run: lsof -i :4000, kill PID, restart server |

---

## 🗺️ Navigation Map

```
singup.html
    └─▶ dashboard.html
            ├─▶ 1.html                           (Map View)
            ├─▶ Infrastructure.html
            ├─▶ Real Estate.html
            ├─▶ Growth Metrics Interface.html
            ├─▶ Traffic Patterns Interface.html
            ├─▶ alter.html                        (Alerts)
            └─▶ setting.html
```

---

## 🔮 Future Enhancements

- [ ] Real Google / Facebook OAuth integration
- [ ] Photo upload for issue reports
- [ ] Push notifications (Web Push API)
- [ ] Admin panel to update project statuses
- [ ] Advanced search and filtering across all modules
- [ ] PWA (Progressive Web App) offline mode
- [ ] Government API integrations (municipal data feeds)
- [ ] AI-powered congestion prediction

---

## 👥 Built For

**Hackathon Project** — built as a citizen-facing urban intelligence platform to bridge the gap between residents and city administration.

---

> **CityPulse** — *One dashboard. Every pulse of your city.* 🏙️✨
