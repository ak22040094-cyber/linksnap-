# 🔗 LinkSnap — URL Shortener with Analytics

A full-stack URL shortener that lets you create short links, generate QR codes,
and track clicks with charts for devices, browsers, countries, referrers, and
daily traffic.

![Stack](https://img.shields.io/badge/stack-React%20%7C%20Express%20%7C%20SQLite-4f46e5)

## ✨ Features

- **Shorten any URL** with auto-generated short codes (e.g. `/abc1234`)
- **Custom aliases** for branded links (e.g. `/my-project`)
- **QR code generation** for every short link
- **Click analytics** with:
  - Total click count
  - Clicks over time (last 14 days, area chart)
  - Breakdown by device, browser, and country (pie charts)
  - Top referrers
- **Copy & delete** links
- **Persistent storage** with SQLite (no external database to set up)
- **Responsive UI** built with React + Recharts

## 🛠️ Tech Stack

| Layer     | Technology |
|-----------|------------|
| Frontend  | React 18, Vite, Recharts, qrcode.react |
| Backend   | Node.js, Express |
| Database  | SQLite (via `better-sqlite3`) |
| Other     | nanoid (short codes), valid-url, ua-parser-js |

## 📁 Project Structure

```
url-shortener/
├── server/          # Express + SQLite API
│   ├── index.js     # App entry
│   ├── db.js        # Database setup
│   ├── routes/
│   │   ├── urls.js      # CRUD + analytics endpoints
│   │   └── redirect.js  # Redirect & click logging
│   ├── .env.example
│   └── package.json
├── client/          # React + Vite frontend
│   ├── src/
│   │   ├── App.jsx
│   │   ├── styles.css
│   │   └── main.jsx
│   ├── index.html
│   └── package.json
└── README.md
```

## 🚀 Getting Started

### Prerequisites
- Node.js **18+** and npm

### 1. Run the backend

```bash
cd server
npm install
cp .env.example .env      # optional, defaults work fine
npm run dev
```
The API runs on `http://localhost:4000`.

### 2. Run the frontend

In a second terminal:

```bash
cd client
npm install
npm run dev
```
The app opens at `http://localhost:5173`. Vite proxies `/api` requests to the
backend automatically.

### 3. Try it

1. Paste a long URL and click **Shorten** (optionally add a custom alias).
2. Click the generated short link (or scan the QR code) in a browser.
3. Hit **Analytics** to see the click recorded with charts.

## 🔌 API Reference

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/urls` | Create a short URL. Body: `{ "originalUrl": "...", "customAlias": "..." }` |
| `GET`  | `/api/urls` | List all short URLs with click counts |
| `GET`  | `/api/urls/:shortCode/analytics` | Full analytics for one link |
| `DELETE` | `/api/urls/:shortCode` | Delete a short URL and its clicks |
| `GET`  | `/:shortCode` | Redirects to the original URL and logs the click |
| `GET`  | `/api/health` | Health check |

### Example request

```bash
curl -X POST http://localhost:4000/api/urls \
  -H "Content-Type: application/json" \
  -d '{"originalUrl": "https://github.com", "customAlias": "gh"}'
```

### Example response

```json
{
  "id": 1,
  "shortCode": "gh",
  "originalUrl": "https://github.com",
  "shortUrl": "http://localhost:4000/gh",
  "createdAt": "2026-08-08 10:00:00"
}
```

## ☁️ Deployment

- **Backend:** deploy the `server/` folder to [Render](https://render.com), Railway,
  or Fly.io. Set `BASE_URL` to your deployed backend's public URL.
- **Frontend:** deploy the `client/` folder to [Vercel](https://vercel.com) or Netlify.
  Point the API proxy (or build-time env var) at your deployed backend.
- SQLite works out of the box; for high traffic you can swap in Postgres with
  minimal changes to `db.js`.

## 🧑‍💻 What I Learned / Demonstrated

- Building a REST API with Express, including input validation and error handling
- Relational data modeling with SQLite (one-to-many: URLs → clicks)
- Parsing user-agent strings for device/browser analytics
- Data visualization with Recharts (area + pie charts)
- QR code generation
- Responsive UI design with modern CSS
- End-to-end full-stack architecture and local dev proxying

## 📝 License

MIT — free to use, modify, and build upon.
