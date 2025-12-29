# Plan: WhatsApp Weather Message Formatter

## Objective
Create a TypeScript module that fetches weather data from Open-Meteo API and formats it into a readable WhatsApp message, similar to the iKitesurf app display style.

---

## Reference Analysis: iKitesurf App Screenshot

The iKitesurf app displays the following data in a detailed hourly table:

| Data Point | Description | Open-Meteo Equivalent |
|------------|-------------|----------------------|
| Hour | 3AM, 6AM, 9AM, 12PM, 3PM, 6PM, 9PM... | `hourly.time` |
| Wind (mph) | Wind speed values | `hourly.wind_speed_10m` |
| Wind Direction | Degrees + arrow icons | `hourly.wind_direction_10m` (from current params) |
| Gust | Gust values | `hourly.wind_gusts_10m` |
| Sky | Cloud icons | `hourly.cloud_cover` |
| Temperature (°F) | Temperature values | `hourly.temperature_2m` |
| Precip | Precipitation | `hourly.precipitation` |
| Cloud (%) | Cloud coverage percentage | `hourly.cloud_cover` |
| Pressure (MB) | Atmospheric pressure | Need to add `hourly.pressure_msl` |

---

## Implementation Plan

### Step 1: Project Setup

**Files to create:**
```
/src
  /services
    weather-api.ts          # Open-Meteo API integration
  /formatters
    whatsapp-formatter.ts   # Message formatting logic
  /utils
    wind-classifier.ts      # Wind direction classification
    date-utils.ts           # Date/time formatting helpers
    units-converter.ts      # Unit conversions (m/s to knots, etc.)
  /types
    weather.types.ts        # TypeScript interfaces
  /config
    spots.config.ts         # Kitesurf spots configuration
  index.ts                  # Main entry point
package.json
tsconfig.json
```

### Step 2: Weather Types Definition

```typescript
// src/types/weather.types.ts

interface KitesurfSpot {
  name: string;
  latitude: number;
  longitude: number;
  beachOrientation: 'N-S' | 'NE-SW' | 'E-W' | 'NW-SE';
}

interface HourlyForecast {
  time: Date;
  windSpeed: number;      // in knots
  windDirection: number;  // in degrees
  windGusts: number;      // in knots
  temperature: number;    // in Celsius
  cloudCover: number;     // percentage
  precipitation: number;  // in mm
}

interface DailyForecast {
  date: Date;
  maxWindSpeed: number;
  maxWindGusts: number;
  hourlyForecasts: HourlyForecast[];
}

interface SpotForecast {
  spot: KitesurfSpot;
  current: CurrentWeather;
  daily: DailyForecast[];
}

type WindClassification = 'MARAL' | 'TERRAL' | 'LATERAL' | 'MARAL-LATERAL' | 'TERRAL-LATERAL';
type WindConditionStatus = 'EXCELENTE' | 'BOM' | 'MODERADO' | 'FRACO' | 'PERIGOSO';
```

### Step 3: Weather API Service

**Updates to the provided Open-Meteo code:**
- Add `wind_speed_unit=kn` for native knots support
- Add `timezone` parameter for correct local times
- Add `pressure_msl` for atmospheric pressure
- Structure into a reusable service class

```typescript
// src/services/weather-api.ts

const params = {
  latitude: spot.latitude,
  longitude: spot.longitude,
  daily: ["wind_speed_10m_max", "wind_gusts_10m_max"],
  hourly: [
    "temperature_2m",
    "precipitation",
    "cloud_cover",
    "wind_speed_10m",
    "wind_direction_10m",  // Added
    "wind_gusts_10m",
    "pressure_msl"         // Added for pressure data
  ],
  current: [
    "wind_speed_10m",
    "wind_direction_10m",
    "wind_gusts_10m",
    "temperature_2m"
  ],
  wind_speed_unit: "kn",              // Native knots!
  timezone: "America/Fortaleza",      // Brazil timezone
  forecast_days: 3,                   // 3-day forecast
  models: "gfs_seamless"
};
```

### Step 4: WhatsApp Message Formatter

**Two message formats:**

#### Format A: Summary Message (Daily Overview)
```
🌊 PREVISAO KITESURF - 28/12/2024
━━━━━━━━━━━━━━━━━━━━━━━

📍 CUMBUCO
   💨 22 kn (E) → MARAL ✅
   🌬️ Raj: 28 kn | 🌡️ 29°C
   ⭐ EXCELENTE

📍 TAIBA
   💨 18 kn (SE) → LATERAL ✅
   🌬️ Raj: 24 kn | 🌡️ 28°C
   ⭐ BOM

━━━━━━━━━━━━━━━━━━━━━━━
🔔 Melhor janela: 10h-16h
```

#### Format B: Detailed Hourly Message (like iKitesurf)
```
🌊 CUMBUCO - Dom, 28 Dez
━━━━━━━━━━━━━━━━━━━━━━━

⏰ Previsao Horaria:

06h │ 💨 14kn ↙️ │ 🌬️ 18 │ 🌡️ 26°
09h │ 💨 18kn ← │ 🌬️ 22 │ 🌡️ 28°
12h │ 💨 22kn ← │ 🌬️ 28 │ 🌡️ 30°
15h │ 💨 24kn ↙️ │ 🌬️ 30 │ 🌡️ 29°
18h │ 💨 20kn ← │ 🌬️ 26 │ 🌡️ 27°

━━━━━━━━━━━━━━━━━━━━━━━
📐 Direcao: MARAL-LATERAL
☁️ Nuvens: 60-80%
⭐ Status: EXCELENTE

🪁 Bons ventos!
```

#### Format C: Alert Message
```
⚠️ ALERTA KITESURF!

📍 CUMBUCO
🕐 Janela Ideal: 10h - 16h

💨 Vento: 20-25 kn
📐 Direcao: LATERAL (E)
🌬️ Rajadas: até 30 kn

✅ Condicoes EXCELENTES!

🔗 Ver previsao completa
```

### Step 5: Wind Direction Emoji Mapping

```typescript
// src/utils/wind-classifier.ts

function getWindArrow(degrees: number): string {
  const arrows = ['↓', '↙️', '←', '↖️', '↑', '↗️', '→', '↘️'];
  const index = Math.round(degrees / 45) % 8;
  return arrows[index];
}

function getCardinalDirection(degrees: number): string {
  const directions = ['N', 'NE', 'E', 'SE', 'S', 'SW', 'W', 'NW'];
  const index = Math.round(degrees / 45) % 8;
  return directions[index];
}

function classifyWindCondition(
  windSpeed: number,
  direction: WindClassification
): WindConditionStatus {
  if (windSpeed < 12) return 'FRACO';
  if (windSpeed > 35) return 'PERIGOSO';
  if (direction === 'TERRAL' && windSpeed > 20) return 'PERIGOSO';
  if (windSpeed >= 18 && windSpeed <= 25 &&
      (direction === 'LATERAL' || direction === 'MARAL-LATERAL')) {
    return 'EXCELENTE';
  }
  if (windSpeed >= 14 && windSpeed <= 30) return 'BOM';
  return 'MODERADO';
}
```

### Step 6: Status Emoji Mapping

```typescript
const statusEmojis = {
  'EXCELENTE': '🟢',
  'BOM': '🟡',
  'MODERADO': '🟠',
  'FRACO': '⚪',
  'PERIGOSO': '🔴'
};

const skyEmojis = {
  clear: '☀️',      // cloud_cover < 20%
  partlyCloudy: '⛅', // cloud_cover 20-60%
  cloudy: '☁️',      // cloud_cover 60-80%
  overcast: '🌥️',    // cloud_cover > 80%
  rain: '🌧️'         // precipitation > 0
};
```

---

## Folder Structure After Implementation

```
Wind-kitesurf-app/
├── docs/
│   ├── WIND-FORECAST-API-PLAN.md
│   └── WHATSAPP-MESSAGE-FORMAT-PLAN.md
├── src/
│   ├── config/
│   │   └── spots.config.ts
│   ├── formatters/
│   │   └── whatsapp-formatter.ts
│   ├── services/
│   │   └── weather-api.ts
│   ├── types/
│   │   └── weather.types.ts
│   ├── utils/
│   │   ├── wind-classifier.ts
│   │   └── date-utils.ts
│   └── index.ts
├── package.json
├── tsconfig.json
└── README.md
```

---

## Implementation Steps (Ordered)

1. **Initialize Node.js/TypeScript project**
   - Create `package.json` with dependencies
   - Create `tsconfig.json`
   - Install `openmeteo` package

2. **Create type definitions**
   - Define all TypeScript interfaces for weather data

3. **Create spots configuration**
   - Configure all Ceará kitesurf spots with coordinates

4. **Implement weather API service**
   - Adapt the provided Open-Meteo code into a service class
   - Add proper error handling and typing

5. **Implement wind classification utilities**
   - Wind direction arrows
   - Cardinal directions
   - MARAL/TERRAL/LATERAL classification
   - Condition status evaluation

6. **Implement WhatsApp message formatter**
   - Summary format for multiple spots
   - Detailed hourly format for single spot
   - Alert format for notifications

7. **Create main entry point**
   - CLI interface or exported functions for N8N integration

---

## Dependencies

```json
{
  "dependencies": {
    "openmeteo": "^1.1.4"
  },
  "devDependencies": {
    "typescript": "^5.3.0",
    "@types/node": "^20.0.0",
    "tsx": "^4.0.0"
  }
}
```

---

## Usage Examples

```typescript
// Example 1: Get summary message for all spots
import { generateDailySummary } from './src/formatters/whatsapp-formatter';

const message = await generateDailySummary();
console.log(message);
// Send via Evolution API to WhatsApp

// Example 2: Get detailed forecast for specific spot
import { generateDetailedForecast } from './src/formatters/whatsapp-formatter';

const detailedMessage = await generateDetailedForecast('Cumbuco');
console.log(detailedMessage);

// Example 3: Check for alerts
import { checkAlerts } from './src/services/weather-api';

const alerts = await checkAlerts({ minWind: 15, preferredDirection: 'LATERAL' });
if (alerts.length > 0) {
  // Send alert messages
}
```

---

## Notes

- WhatsApp has a 65,536 character limit per message, but keeping messages under 1000 characters is recommended for readability
- Emojis render differently across devices, so the selected emojis were chosen for maximum compatibility
- Time format uses 24h for Brazil/Portuguese convention
- All wind speeds will be in knots (nautical standard for water sports)
- Temperature in Celsius (Brazil standard)
