# AirAware — Urban Air Quality Assistant

**Breathe Smarter. Live Better.**  
Built for **PromptWars Virtual – Challenge 06: Urban Air Quality Assistant**.

AirAware is a responsive, real-time urban air quality dashboard and health guidance assistant. It combines live Open-Meteo atmospheric telemetry with an intelligent pollutant-analysis engine to help users understand air quality in any city worldwide, identify dominant pollutants, and take practical steps to protect their health.

---

## Key Features

- **Worldwide City Search & Geolocation**:
  - Instant debounced city search via Open-Meteo Geocoding API showing **City, State/Region, and Country**.
  - One-click **My Location** detection using browser Geolocation API + reverse geocoding.
- **Live Air Quality Monitoring (European AQI)**:
  - Custom radial SVG **AQI Visual Gauge** with 6 EEA categories: *Good, Fair, Moderate, Poor, Very Poor, Extremely Poor*.
  - Real-time concentrations for **PM2.5**, **PM10**, **Nitrogen Dioxide (NO₂)**, and **Ozone (O₃)** compared against WHO reference guidelines.
- **Live Local Weather Telemetry**:
  - Real-time **Temperature** (plus feels-like), **Relative Humidity**, **Wind Speed**, and sky condition.
- **AI-Powered Health Assistant**:
  - Personalized daily activity and **outdoor exercise** recommendations.
  - Plain-language explanation of major pollutant risks.
  - Dedicated guidance cards for **Children**, **Older Adults**, and **Pollution-Sensitive Individuals**.
  - Clear non-medical informational disclaimer.
- **Smart Insights**:
  - Automatic **Dominant Pollutant** detection (highest ratio to WHO guidelines).
  - 12-hour trajectory analysis and weather-dispersion commentary.
  - Actionable pollution-exposure reduction measures.
- **Interactive Visualizations & Utilities**:
  - **Pollutant vs. WHO Guideline** comparison bar chart (Recharts).
  - **48-Hour Historical Trend** area chart with selectable metric tabs (`EAQI`, `PM2.5`, `PM10`, `NO2`, `O3`).
  - **City Comparison Modal** to compare any two cities side-by-side.
  - **Share Report Modal** with Copy to Clipboard, `.txt` download, and Web Share API support.
  - Loading skeletons, graceful unavailable-data states, and manual refresh.

---

## Tech Stack

- **Frontend**: React 19, TypeScript, Vite 6
- **Styling**: Tailwind CSS v4 (dark navy & deep teal glassmorphism theme with mint-green accents)
- **Charts**: Recharts
- **Icons**: Lucide React
- **Data Sources**: Open-Meteo APIs (no API keys required)

---

## Architecture

```text
src/
├── types/
│   └── airQuality.ts          # Core TypeScript interfaces for telemetry, insights & health
├── utils/
│   └── aqi.ts                 # European AQI band mapping, WHO guidelines & weather codes
├── services/
│   ├── openMeteo.ts           # Modular Open-Meteo Geocoding, Air Quality & Weather clients
│   └── healthAssistant.ts     # Smart Insights & AI-style Health Recommendation engine
└── components/
    ├── HeaderBar.tsx          # Brand, worldwide city search, geolocation & action buttons
    ├── AqiGaugeCard.tsx       # Radial European AQI gauge, category badge & timestamp
    ├── WeatherTelemetryCard.tsx # Temperature, humidity, wind speed & condition card
    ├── PollutantGrid.tsx      # PM2.5, PM10, NO2, O3 cards with WHO progress bars
    ├── ChartsSection.tsx      # WHO comparison bar chart & 48h historical area chart
    ├── HealthAssistantPanel.tsx # Exercise guidance, pollutant risks & sensitive-group advice
    ├── SmartInsightsPanel.tsx # Dominant pollutant, trend, dispersion & reduction steps
    ├── CityComparisonModal.tsx # Side-by-side two-city comparison with grouped bar chart
    ├── ShareReportModal.tsx   # Formatted report export (Copy, Download .txt, Native Share)
    └── LoadingSkeleton.tsx    # Shimmering glassmorphism loading placeholders
```

---

## API Documentation

AirAware uses zero-key, open-access endpoints:

1. **Open-Meteo Air Quality API**  
   `GET https://air-quality-api.open-meteo.com/v1/air-quality`  
   Parameters: `latitude`, `longitude`, `current=european_aqi,pm2_5,pm10,nitrogen_dioxide,ozone`, `hourly=european_aqi,pm2_5,pm10,nitrogen_dioxide,ozone`, `past_days=2`, `forecast_days=1`, `timezone=auto`

2. **Open-Meteo Weather Forecast API**  
   `GET https://api.open-meteo.com/v1/forecast`  
   Parameters: `latitude`, `longitude`, `current=temperature_2m,relative_humidity_2m,apparent_temperature,wind_speed_10m,weather_code`, `timezone=auto`

3. **Open-Meteo Geocoding API**  
   `GET https://geocoding-api.open-meteo.com/v1/search`  
   Parameters: `name`, `count=8`, `language=en`, `format=json`

4. **BigDataCloud Client Reverse Geocoding** (for browser geolocation)  
   `GET https://api.bigdatacloud.net/data/reverse-geocode-client`

---

## Local Installation

```bash
# 1. Install dependencies
npm install

# 2. Start development server
npm run dev

# 3. Type-check and build for production
npm run build

# 4. Preview production build locally
npm run preview
```

---

## Deployment on Vercel

This repository includes a preconfigured `vercel.json` for Vite SPA routing.

1. Push the project to a GitHub, GitLab, or Bitbucket repository.
2. Import the repository in [Vercel](https://vercel.com/new).
3. Vercel will automatically detect **Vite** (`npm run build`, output directory `dist`).
4. Click **Deploy** — no environment variables or API keys are required.

Or deploy directly via the Vercel CLI:

```bash
npm i -g vercel
vercel --prod
```
