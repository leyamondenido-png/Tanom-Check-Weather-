# 🌱 TanomCheck

**Real-World Question:**  
*"Should I irrigate or apply fertilizer today, or is the soil already wet enough with rain on the way?"*

TanomCheck is a mobile-friendly, single-page agricultural decision dashboard that combines location geocoding, multi-depth soil moisture telemetry, rainfall forecasts, and crop evapotranspiration (`ET₀`) into an actionable **Irrigate / Hold / Optimal Window** recommendation.

## Live Demo & Links
- **Live Vercel App:** `https://tanomcheck.vercel.app` *(replace with your deployed URL)*
- **Results & Findings Report:** [`REPORT.md`](./REPORT.md)
- **2–3 Min Video Demo:** *(add your YouTube / Loom / Google Drive link here)*

---

## Keyless, Browser-Ready APIs Used

### 1. Open-Meteo Geocoding API
Resolves a user-entered municipality, barangay, or city name into latitude, longitude, and administrative region metadata with zero API key and full CORS support.

- **Endpoint:** `https://geocoding-api.open-meteo.com/v1/search`
- **Example Request URL:**
  ```text
  [https://geocoding-api.open-meteo.com/v1/search?name=Ipil&count=1&language=en&format=json](https://geocoding-api.open-meteo.com/v1/search?name=Ipil&count=1&language=en&format=json)
