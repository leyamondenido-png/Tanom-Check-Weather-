# 🌱 TanomCheck

**Real-World Question:**  
*"Should I irrigate or apply fertilizer today, or is the soil already wet enough with rain on the way?"*

TanomCheck is a mobile-friendly, single-page agricultural decision dashboard that combines location geocoding, multi-depth soil moisture telemetry, rainfall forecasts, and crop evapotranspiration (`ET₀`) into an actionable **Irrigate / Hold / Optimal Window** recommendation.

## Live Demo & Links
- **Live Vercel App:**(https://tanom-check-weather.vercel.app)
- **Results & Findings Report:** [`REPORT.md`](./REPORT.md)
- https://docs.google.com/document/d/1WayUTgbYWtwpHSVEOcNAsdbgXUJrq43G8hB2hFrsh0M/edit?usp=drivesdk
- 
- **2–3 Min Video Demo:** https://youtube.com/shorts/_dfBdNceJ2g?feature=shared

---

## Keyless, Browser-Ready APIs Used

### 1. Open-Meteo Geocoding API
Resolves a user-entered municipality, barangay, or city name into latitude, longitude, and administrative region metadata with zero API key and full CORS support.

- **Endpoint:** `https://geocoding-api.open-meteo.com/v1/search`
  https://geocoding-api.open-meteo.com/v1/search?name=Ipil&count=1&language=en&format=json

