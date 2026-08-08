# Resume Entry — LinkSnap (URL Shortener with Analytics)

Copy-paste one of these into your resume under **Projects**.

---

## Bullet-point version (recommended)

**LinkSnap — URL Shortener with Analytics** | [GitHub] · [Live Demo] | *Month Year*
- Built a full-stack URL shortener using **React, Node.js, Express, and SQLite** that
  generates short links, supports custom aliases, and logs every click.
- Implemented **click analytics** (daily traffic, device/browser/country breakdowns,
  and top referrers) by parsing User-Agent strings and visualizing data with **Recharts**.
- Added **QR code generation**, one-click copy, and link deletion through a responsive,
  mobile-friendly UI with a clean REST API.
- Modeled a relational schema (one-to-many: URLs → clicks) and validated user input
  with proper HTTP error handling; deployed the frontend and backend separately.

**Tech:** React, Vite, Node.js, Express, SQLite (better-sqlite3), Recharts, qrcode.react, nanoid.

---

## One-line version (for compact resumes)

- **LinkSnap** (React, Express, SQLite): Full-stack URL shortener with custom aliases,
  QR codes, and click-analytics dashboards (devices, browsers, referrers, daily traffic).

---

## Interview talking points

1. **Why SQLite?** — Zero-setup, file-based, and perfect for a portfolio project;
   the data-access layer is isolated in `db.js`, so swapping to Postgres is straightforward.
2. **How redirects work** — A `/:shortCode` route looks up the original URL, inserts a
   click row with parsed UA metadata, and returns a `302` redirect.
3. **Analytics query** — Aggregations use `GROUP BY` on the clicks table for devices,
   browsers, referrers, and a 14-day `date(clicked_at)` series.
4. **Challenges** — Input validation for URLs and aliases, avoiding short-code
   collisions, and designing a responsive two-column layout.
5. **Future improvements** — Add user accounts/auth, rate limiting, Redis caching for
   popular links, and a geo-IP lookup for country data.

---

## Before you publish

- Replace `[GitHub]` and `[Live Demo]` with your actual links.
- Update *Month Year* to when you built it.
- Push the code to GitHub and write a strong README (already included).
- Deploy it (Render/Railway for the API, Vercel/Netlify for the client) and add the live URL.
