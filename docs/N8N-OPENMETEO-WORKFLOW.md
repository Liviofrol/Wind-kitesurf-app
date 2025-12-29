# N8N + Open-Meteo + Evolution API Integration

## Executive Summary

This document provides a complete implementation guide for executing the Open-Meteo forecast API through N8N workflows, with WhatsApp delivery via Evolution API.

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           N8N WORKFLOW                                   │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  ┌────────────┐   ┌─────────────────┐   ┌────────────────────────────┐  │
│  │  TRIGGER   │──▶│   LOOP SPOTS    │──▶│   HTTP REQUEST             │  │
│  │            │   │                 │   │   Open-Meteo API           │  │
│  │ - Cron     │   │ Cumbuco         │   │                            │  │
│  │ - Webhook  │   │ Taíba           │   │ GET /v1/forecast           │  │
│  │ - Manual   │   │ Jericoacoara    │   │ ?latitude=X&longitude=Y    │  │
│  └────────────┘   │ Paracuru        │   │ &hourly=wind_speed_10m...  │  │
│                   │ ...             │   │ &wind_speed_unit=kn        │  │
│                   └─────────────────┘   └──────────────┬─────────────┘  │
│                                                        │                 │
│                    ┌───────────────────────────────────┘                 │
│                    ▼                                                     │
│  ┌─────────────────────────────────┐   ┌────────────────────────────┐   │
│  │   CODE NODE                     │──▶│   IF NODE                  │   │
│  │   Process Weather Data          │   │   Check Conditions         │   │
│  │                                 │   │                            │   │
│  │ - Parse JSON response           │   │ windSpeed >= 14 kn?        │   │
│  │ - Classify wind direction       │   │ direction != TERRAL?       │   │
│  │ - Calculate best hours          │   │ gusts < 35 kn?             │   │
│  │ - Determine status              │   │                            │   │
│  └─────────────────────────────────┘   └──────────────┬─────────────┘   │
│                                                        │                 │
│                         ┌──────────────────────────────┴───────┐        │
│                         ▼                                      ▼        │
│           ┌──────────────────────┐              ┌──────────────────┐    │
│           │   FORMAT MESSAGE     │              │   SKIP           │    │
│           │                      │              │   (Poor winds)   │    │
│           │ Generate WhatsApp    │              └──────────────────┘    │
│           │ formatted text       │                                      │
│           └──────────┬───────────┘                                      │
│                      │                                                   │
│                      ▼                                                   │
│           ┌──────────────────────────────────────────────────────────┐  │
│           │              HTTP REQUEST - Evolution API                 │  │
│           │                                                           │  │
│           │  POST https://evo.yourdomain.com/message/sendText/inst   │  │
│           │  Headers: { "apikey": "your-api-key" }                   │  │
│           │  Body: { "number": "5585...", "text": "..." }            │  │
│           └──────────────────────────────────────────────────────────┘  │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Step 1: Open-Meteo API Request Configuration

### Endpoint Details

```
GET https://api.open-meteo.com/v1/forecast
```

### Required Query Parameters

| Parameter | Value | Description |
|-----------|-------|-------------|
| `latitude` | `-3.6261` | Spot latitude (Cumbuco example) |
| `longitude` | `-38.7358` | Spot longitude |
| `hourly` | `wind_speed_10m,wind_direction_10m,wind_gusts_10m,temperature_2m,cloud_cover` | Hourly variables |
| `current` | `wind_speed_10m,wind_direction_10m,wind_gusts_10m` | Current conditions |
| `wind_speed_unit` | `kn` | **CRITICAL**: Use knots for kitesurf |
| `timezone` | `America/Fortaleza` | Brazil/Ceará timezone |
| `forecast_days` | `3` | Days to forecast |

### Full URL Example

```
https://api.open-meteo.com/v1/forecast?latitude=-3.6261&longitude=-38.7358&hourly=wind_speed_10m,wind_direction_10m,wind_gusts_10m,temperature_2m,cloud_cover&current=wind_speed_10m,wind_direction_10m,wind_gusts_10m&wind_speed_unit=kn&timezone=America/Fortaleza&forecast_days=3
```

### Expected Response Structure

```json
{
  "latitude": -3.625,
  "longitude": -38.75,
  "timezone": "America/Fortaleza",
  "current": {
    "time": "2025-01-15T14:00",
    "wind_speed_10m": 22.5,
    "wind_direction_10m": 90,
    "wind_gusts_10m": 28.3
  },
  "hourly": {
    "time": ["2025-01-15T00:00", "2025-01-15T01:00", ...],
    "wind_speed_10m": [14.2, 15.1, 16.8, ...],
    "wind_direction_10m": [85, 88, 90, ...],
    "wind_gusts_10m": [18.5, 19.2, 21.3, ...],
    "temperature_2m": [26.5, 26.2, 25.8, ...],
    "cloud_cover": [45, 50, 55, ...]
  }
}
```

---

## Step 2: N8N Workflow Configuration

### Node 1: Schedule Trigger (Cron)

```json
{
  "parameters": {
    "rule": {
      "interval": [
        {
          "field": "cronExpression",
          "expression": "0 6 * * *"
        }
      ]
    }
  },
  "name": "Daily 6AM Trigger",
  "type": "n8n-nodes-base.scheduleTrigger",
  "typeVersion": 1.2
}
```

**Schedule Options:**
- `0 6 * * *` - Daily at 6:00 AM
- `0 6,12,18 * * *` - 6AM, 12PM, 6PM
- `0 */3 * * *` - Every 3 hours

### Node 2: Set Spots Data

```json
{
  "parameters": {
    "mode": "raw",
    "jsonOutput": "={{ [\n  { \"name\": \"Cumbuco\", \"lat\": -3.6261, \"lon\": -38.7358, \"orientation\": \"NE-SW\" },\n  { \"name\": \"Taíba\", \"lat\": -3.5117, \"lon\": -38.9056, \"orientation\": \"N-S\" },\n  { \"name\": \"Paracuru\", \"lat\": -3.4067, \"lon\": -39.0333, \"orientation\": \"NE-SW\" },\n  { \"name\": \"Jericoacoara\", \"lat\": -2.7975, \"lon\": -40.5142, \"orientation\": \"NE-SW\" },\n  { \"name\": \"Preá\", \"lat\": -2.8000, \"lon\": -40.4167, \"orientation\": \"NE-SW\" }\n] }}"
  },
  "name": "Kitesurf Spots",
  "type": "n8n-nodes-base.set",
  "typeVersion": 3.4
}
```

### Node 3: Loop Over Spots

```json
{
  "parameters": {
    "options": {}
  },
  "name": "Loop Over Spots",
  "type": "n8n-nodes-base.splitInBatches",
  "typeVersion": 3
}
```

### Node 4: HTTP Request - Open-Meteo

```json
{
  "parameters": {
    "method": "GET",
    "url": "https://api.open-meteo.com/v1/forecast",
    "sendQuery": true,
    "queryParameters": {
      "parameters": [
        { "name": "latitude", "value": "={{ $json.lat }}" },
        { "name": "longitude", "value": "={{ $json.lon }}" },
        { "name": "hourly", "value": "wind_speed_10m,wind_direction_10m,wind_gusts_10m,temperature_2m,cloud_cover" },
        { "name": "current", "value": "wind_speed_10m,wind_direction_10m,wind_gusts_10m" },
        { "name": "wind_speed_unit", "value": "kn" },
        { "name": "timezone", "value": "America/Fortaleza" },
        { "name": "forecast_days", "value": "3" }
      ]
    },
    "options": {
      "timeout": 10000
    }
  },
  "name": "Open-Meteo API",
  "type": "n8n-nodes-base.httpRequest",
  "typeVersion": 4.2
}
```

### Node 5: Code Node - Process Weather Data

```javascript
// N8N Code Node - Process Weather Data

const spot = $('Loop Over Spots').item.json;
const weather = $input.first().json;

// Helper functions
function getCardinalDirection(degrees) {
  const directions = ['N', 'NE', 'E', 'SE', 'S', 'SW', 'W', 'NW'];
  const index = Math.round(degrees / 45) % 8;
  return directions[index];
}

function getWindArrow(degrees) {
  // Arrows show where wind is COMING FROM
  const arrows = ['↓', '↙', '←', '↖', '↑', '↗', '→', '↘'];
  const index = Math.round(degrees / 45) % 8;
  return arrows[index];
}

function classifyWindDirection(windDeg, beachOrientation) {
  const orientations = {
    'N-S': 90,
    'NE-SW': 135,
    'E-W': 180,
    'NW-SE': 45
  };

  const perpMar = orientations[beachOrientation] || 90;
  let diff = Math.abs(windDeg - perpMar);
  if (diff > 180) diff = 360 - diff;

  if (diff <= 30) return 'MARAL';
  if (diff >= 150) return 'TERRAL';
  if (diff <= 60) return 'MARAL-LATERAL';
  if (diff >= 120) return 'TERRAL-LATERAL';
  return 'LATERAL';
}

function getStatus(windSpeed, classification) {
  if (windSpeed < 12) return { status: 'FRACO', emoji: '⚪' };
  if (windSpeed > 35) return { status: 'PERIGOSO', emoji: '🔴' };
  if (classification === 'TERRAL' && windSpeed > 20) return { status: 'PERIGOSO', emoji: '🔴' };
  if (windSpeed >= 18 && windSpeed <= 28 &&
      ['LATERAL', 'MARAL-LATERAL', 'MARAL'].includes(classification)) {
    return { status: 'EXCELENTE', emoji: '🟢' };
  }
  if (windSpeed >= 14 && windSpeed <= 30) return { status: 'BOM', emoji: '🟡' };
  return { status: 'MODERADO', emoji: '🟠' };
}

function findBestWindow(times, speeds, gusts) {
  let bestStart = -1;
  let bestEnd = -1;
  let bestAvg = 0;

  for (let i = 0; i < times.length; i++) {
    const hour = new Date(times[i]).getHours();
    // Focus on daylight hours (6AM - 6PM)
    if (hour >= 6 && hour <= 18 && speeds[i] >= 14 && speeds[i] <= 30 && gusts[i] < 40) {
      if (bestStart === -1) bestStart = hour;
      bestEnd = hour;
      bestAvg = Math.max(bestAvg, speeds[i]);
    }
  }

  if (bestStart !== -1) {
    return `${bestStart}h - ${bestEnd}h`;
  }
  return null;
}

// Process current conditions
const current = weather.current;
const hourly = weather.hourly;

const windSpeed = Math.round(current.wind_speed_10m);
const windGusts = Math.round(current.wind_gusts_10m);
const windDir = current.wind_direction_10m;
const cardinal = getCardinalDirection(windDir);
const arrow = getWindArrow(windDir);
const classification = classifyWindDirection(windDir, spot.orientation);
const { status, emoji } = getStatus(windSpeed, classification);

// Find best window for today
const todayTimes = hourly.time.slice(0, 24);
const todaySpeeds = hourly.wind_speed_10m.slice(0, 24);
const todayGusts = hourly.wind_gusts_10m.slice(0, 24);
const bestWindow = findBestWindow(todayTimes, todaySpeeds, todayGusts);

// Get max values for today
const maxSpeed = Math.round(Math.max(...todaySpeeds));
const maxGusts = Math.round(Math.max(...todayGusts));

// Build hourly forecast for key hours (6, 9, 12, 15, 18)
const keyHours = [6, 9, 12, 15, 18];
const hourlyForecast = keyHours.map(h => {
  const idx = hourly.time.findIndex(t => new Date(t).getHours() === h);
  if (idx === -1) return null;
  return {
    hour: h,
    speed: Math.round(hourly.wind_speed_10m[idx]),
    gusts: Math.round(hourly.wind_gusts_10m[idx]),
    direction: hourly.wind_direction_10m[idx],
    temp: Math.round(hourly.temperature_2m[idx]),
    cloud: hourly.cloud_cover[idx]
  };
}).filter(Boolean);

return {
  spot: spot.name,
  orientation: spot.orientation,
  current: {
    windSpeed,
    windGusts,
    windDir,
    cardinal,
    arrow,
    classification,
    status,
    statusEmoji: emoji
  },
  today: {
    maxSpeed,
    maxGusts,
    bestWindow
  },
  hourlyForecast,
  isGoodCondition: windSpeed >= 14 && classification !== 'TERRAL' && windGusts < 40
};
```

### Node 6: Format WhatsApp Message

```javascript
// N8N Code Node - Format WhatsApp Message

const data = $input.first().json;
const date = new Date().toLocaleDateString('pt-BR');

// Summary format for single spot
let message = `🌊 *PREVISÃO KITESURF* - ${date}\n`;
message += `━━━━━━━━━━━━━━━━━━━━━━━\n\n`;

message += `📍 *${data.spot.toUpperCase()}*\n`;
message += `   💨 ${data.current.windSpeed} kn (${data.current.cardinal}) ${data.current.arrow}\n`;
message += `   📐 ${data.current.classification} `;
message += data.current.classification !== 'TERRAL' ? '✅\n' : '⚠️\n';
message += `   🌬️ Rajadas: ${data.current.windGusts} kn\n`;
message += `   ${data.current.statusEmoji} Status: *${data.current.status}*\n\n`;

// Hourly forecast
message += `⏰ *Previsão Horária:*\n`;
message += `┌────┬────────┬──────┬─────┐\n`;
message += `│ HR │  VENTO │ RAJ  │ T°C │\n`;
message += `├────┼────────┼──────┼─────┤\n`;

for (const h of data.hourlyForecast) {
  const hr = String(h.hour).padStart(2, '0');
  const spd = String(h.speed).padStart(2, ' ');
  const gst = String(h.gusts).padStart(2, ' ');
  const tmp = String(h.temp).padStart(2, ' ');
  const arr = getWindArrow(h.direction);
  message += `│ ${hr}h│ ${spd}kn ${arr} │ ${gst}kn│ ${tmp}° │\n`;
}

message += `└────┴────────┴──────┴─────┘\n\n`;

// Best window
if (data.today.bestWindow) {
  message += `🎯 *Melhor janela:* ${data.today.bestWindow}\n`;
}

message += `📊 Max: ${data.today.maxSpeed}kn / Raj: ${data.today.maxGusts}kn\n\n`;
message += `🪁 Bons ventos!`;

function getWindArrow(degrees) {
  const arrows = ['↓', '↙', '←', '↖', '↑', '↗', '→', '↘'];
  const index = Math.round(degrees / 45) % 8;
  return arrows[index];
}

return {
  message,
  spotName: data.spot,
  isGoodCondition: data.isGoodCondition
};
```

### Node 7: HTTP Request - Evolution API

```json
{
  "parameters": {
    "method": "POST",
    "url": "={{ $env.EVOLUTION_API_URL }}/message/sendText/{{ $env.EVOLUTION_INSTANCE }}",
    "sendHeaders": true,
    "headerParameters": {
      "parameters": [
        { "name": "apikey", "value": "={{ $env.EVOLUTION_API_KEY }}" },
        { "name": "Content-Type", "value": "application/json" }
      ]
    },
    "sendBody": true,
    "specifyBody": "json",
    "jsonBody": "={\n  \"number\": \"{{ $env.WHATSAPP_GROUP_ID }}\",\n  \"text\": {{ JSON.stringify($json.message) }}\n}",
    "options": {
      "timeout": 30000
    }
  },
  "name": "Send WhatsApp",
  "type": "n8n-nodes-base.httpRequest",
  "typeVersion": 4.2
}
```

---

## Step 3: Evolution API Configuration

### Environment Variables Required

```bash
EVOLUTION_API_URL=https://evo.yourdomain.com
EVOLUTION_INSTANCE=kitesurf-bot
EVOLUTION_API_KEY=your-api-key-here
WHATSAPP_GROUP_ID=5585999999999@g.us  # or phone number
```

### Evolution API Endpoints

| Action | Method | Endpoint |
|--------|--------|----------|
| Send Text | POST | `/message/sendText/{instance}` |
| Send Media | POST | `/message/sendMedia/{instance}` |
| Send List | POST | `/message/sendList/{instance}` |
| Send Button | POST | `/message/sendButtons/{instance}` |

### Send Text Request Body

```json
{
  "number": "5585999999999",
  "text": "Your message here",
  "delay": 1200
}
```

### Send to Group

```json
{
  "number": "5585999999999-1234567890@g.us",
  "text": "Your message here"
}
```

---

## Step 4: Complete Workflow JSON (Import Ready)

```json
{
  "name": "Kitesurf Wind Forecast",
  "nodes": [
    {
      "parameters": {
        "rule": {
          "interval": [
            {
              "field": "cronExpression",
              "expression": "0 6 * * *"
            }
          ]
        }
      },
      "id": "trigger",
      "name": "Daily 6AM",
      "type": "n8n-nodes-base.scheduleTrigger",
      "typeVersion": 1.2,
      "position": [0, 0]
    },
    {
      "parameters": {
        "method": "GET",
        "url": "https://api.open-meteo.com/v1/forecast",
        "sendQuery": true,
        "queryParameters": {
          "parameters": [
            { "name": "latitude", "value": "-3.6261" },
            { "name": "longitude", "value": "-38.7358" },
            { "name": "hourly", "value": "wind_speed_10m,wind_direction_10m,wind_gusts_10m,temperature_2m,cloud_cover" },
            { "name": "current", "value": "wind_speed_10m,wind_direction_10m,wind_gusts_10m" },
            { "name": "wind_speed_unit", "value": "kn" },
            { "name": "timezone", "value": "America/Fortaleza" },
            { "name": "forecast_days", "value": "3" }
          ]
        }
      },
      "id": "openmeteo",
      "name": "Open-Meteo API",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.2,
      "position": [220, 0]
    },
    {
      "parameters": {
        "jsCode": "// Process weather data - paste full code from Node 5 above"
      },
      "id": "process",
      "name": "Process Data",
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [440, 0]
    },
    {
      "parameters": {
        "jsCode": "// Format message - paste full code from Node 6 above"
      },
      "id": "format",
      "name": "Format Message",
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [660, 0]
    },
    {
      "parameters": {
        "method": "POST",
        "url": "={{ $env.EVOLUTION_API_URL }}/message/sendText/{{ $env.EVOLUTION_INSTANCE }}",
        "sendHeaders": true,
        "headerParameters": {
          "parameters": [
            { "name": "apikey", "value": "={{ $env.EVOLUTION_API_KEY }}" }
          ]
        },
        "sendBody": true,
        "specifyBody": "json",
        "jsonBody": "{ \"number\": \"{{ $env.WHATSAPP_NUMBER }}\", \"text\": {{ JSON.stringify($json.message) }} }"
      },
      "id": "evolution",
      "name": "Send WhatsApp",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.2,
      "position": [880, 0]
    }
  ],
  "connections": {
    "Daily 6AM": {
      "main": [[{ "node": "Open-Meteo API", "type": "main", "index": 0 }]]
    },
    "Open-Meteo API": {
      "main": [[{ "node": "Process Data", "type": "main", "index": 0 }]]
    },
    "Process Data": {
      "main": [[{ "node": "Format Message", "type": "main", "index": 0 }]]
    },
    "Format Message": {
      "main": [[{ "node": "Send WhatsApp", "type": "main", "index": 0 }]]
    }
  }
}
```

---

## Step 5: Advanced Features

### 5.1 Alert Workflow (Ideal Conditions)

Add an IF node after processing to trigger alerts only when conditions are ideal:

```json
{
  "parameters": {
    "conditions": {
      "options": {
        "caseSensitive": true,
        "leftValue": "",
        "typeValidation": "strict"
      },
      "conditions": [
        {
          "id": "wind-check",
          "leftValue": "={{ $json.current.windSpeed }}",
          "rightValue": 14,
          "operator": { "type": "number", "operation": "gte" }
        },
        {
          "id": "direction-check",
          "leftValue": "={{ $json.current.classification }}",
          "rightValue": "TERRAL",
          "operator": { "type": "string", "operation": "notEquals" }
        },
        {
          "id": "gusts-check",
          "leftValue": "={{ $json.current.windGusts }}",
          "rightValue": 40,
          "operator": { "type": "number", "operation": "lt" }
        }
      ],
      "combinator": "and"
    }
  },
  "name": "Good Conditions?",
  "type": "n8n-nodes-base.if",
  "typeVersion": 2
}
```

### 5.2 Multi-Spot Summary

Loop through multiple spots and aggregate results:

```javascript
// Aggregate all spots into single message
const allSpots = $input.all().map(i => i.json);

let message = `🌊 *RESUMO DIÁRIO KITESURF*\n`;
message += `📅 ${new Date().toLocaleDateString('pt-BR')}\n`;
message += `━━━━━━━━━━━━━━━━━━━━━━━\n\n`;

for (const spot of allSpots) {
  const icon = spot.isGoodCondition ? '🟢' : '⚪';
  message += `${icon} *${spot.spot}*: ${spot.current.windSpeed}kn ${spot.current.arrow}\n`;
  message += `   ${spot.current.classification} | Raj: ${spot.current.windGusts}kn\n\n`;
}

const goodSpots = allSpots.filter(s => s.isGoodCondition);
if (goodSpots.length > 0) {
  message += `\n🎯 *RECOMENDADOS HOJE:*\n`;
  for (const s of goodSpots) {
    message += `   • ${s.spot} (${s.today.bestWindow || 'ver horários'})\n`;
  }
}

message += `\n🪁 Bons ventos!`;

return { message };
```

### 5.3 Error Handling

```json
{
  "parameters": {
    "errorMessage": "Failed to fetch weather data",
    "continueOnFail": true
  },
  "name": "Error Handler",
  "type": "n8n-nodes-base.errorTrigger",
  "typeVersion": 1
}
```

---

## Step 6: Testing

### Test Open-Meteo API Directly

```bash
curl -s "https://api.open-meteo.com/v1/forecast?latitude=-3.6261&longitude=-38.7358&hourly=wind_speed_10m,wind_direction_10m,wind_gusts_10m&current=wind_speed_10m,wind_direction_10m,wind_gusts_10m&wind_speed_unit=kn&timezone=America/Fortaleza" | jq '.current'
```

### Test Evolution API

```bash
curl -X POST "https://evo.yourdomain.com/message/sendText/kitesurf-bot" \
  -H "apikey: your-api-key" \
  -H "Content-Type: application/json" \
  -d '{
    "number": "5585999999999",
    "text": "🧪 Teste do bot de kitesurf!"
  }'
```

---

## Environment Setup Checklist

- [ ] N8N installed and running (via Portainer)
- [ ] Evolution API configured with WhatsApp instance
- [ ] Environment variables set in N8N:
  - [ ] `EVOLUTION_API_URL`
  - [ ] `EVOLUTION_INSTANCE`
  - [ ] `EVOLUTION_API_KEY`
  - [ ] `WHATSAPP_NUMBER` or `WHATSAPP_GROUP_ID`
- [ ] Workflow imported and activated
- [ ] Cron schedule configured
- [ ] Test message sent successfully

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Empty response from Open-Meteo | Check coordinates are valid |
| Evolution API 401 | Verify API key in headers |
| Message not delivered | Check WhatsApp number format (include country code) |
| Cron not triggering | Verify N8N timezone settings |
| JSON parse error | Ensure Code nodes return valid objects |

---

## Links

- [Open-Meteo API Documentation](https://open-meteo.com/en/docs)
- [Evolution API Documentation](https://doc.evolution-api.com/)
- [N8N HTTP Request Node](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.httprequest/)
- [N8N Code Node](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.code/)
