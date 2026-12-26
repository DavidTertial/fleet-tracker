# NB Fleet Tracker 🚚

A real-time dashboard that simulates delivery trucks moving across New Brunswick and flags the ones that are running late, drifting off route, or need maintenance.

## 🎥 Demo

[▶️ Watch the demo video](DEMO_VIDEO_LINK) · [Live site](LIVE_DEMO_LINK)

<!-- TODO: replace both links, or delete the ones you don't have yet -->

![Dashboard](docs/screenshot.png)

## ✨ Features

- Trucks move along NB highway routes on a live Leaflet map, updated every 2 seconds
- Event-driven alerts pushed over WebSockets: **late**, **off-route** and **maintenance**
- Truck list and alert panel stay in sync with the map
- REST endpoints for health, routes and a truck snapshot on first load

## 🛠️ Tech Stack

**Backend:** Node.js · Express · Socket.io
**Frontend:** React 18 · Vite · Leaflet / react-leaflet · socket.io-client

## 🏗️ How it works

`server/simulator.js` produces truck positions and anomaly events, and `server/index.js` broadcasts them to connected clients over Socket.io. The simulator and the API are split on purpose, so the transport could be swapped for a message broker such as Kafka without touching the detection logic.

## ▶️ Run locally

Requires Node.js 18+.

```bash
git clone https://github.com/DavidTertial/fleet-tracker.git
cd fleet-tracker

# terminal 1: backend on http://localhost:4000
cd server && npm install && npm run dev

# terminal 2: frontend
cd client && npm install && npm run dev
```

Set `VITE_SERVER_URL` in the client if the backend runs somewhere other than `http://localhost:4000`.

## 📂 Structure

```
server/   Express + Socket.io API, truck simulator, route data
client/   React + Vite dashboard (MapView, TruckList, AlertPanel)
```

## 👤 Author

David Ajaero · [GitHub](https://github.com/DavidTertial)
