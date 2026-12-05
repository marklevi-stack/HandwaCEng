# HandwaCEng IoT Dashboard

Responsive React/TypeScript dashboard with a Node.js HTTP API and PostgreSQL persistence for ESP32 telemetry, dispensing events, and historical consumption.

## Run locally

Create a PostgreSQL database and set its connection URL, then configure two distinct secrets (each at least 32 characters) before starting the API:

```powershell
$env:DATABASE_URL = "postgresql://user:password@localhost:5432/handwaceng"
$env:ESP32_API_KEY = "replace-with-a-random-device-secret-at-least-32-chars"
$env:DASHBOARD_API_KEY = "replace-with-a-different-random-dashboard-secret"
$env:CORS_ORIGIN = "http://localhost:5173"
$env:HOST = "127.0.0.1"
npm run backend
```

For Aiven, use the PostgreSQL service URI as `DATABASE_URL` and provide its CA certificate as base64 in `DATABASE_SSL_CA` (the application verifies the server certificate). For example, in PowerShell, encode a downloaded `ca.pem` with `[Convert]::ToBase64String([Text.Encoding]::UTF8.GetBytes((Get-Content .\ca.pem -Raw)))`. Never commit the connection URL, CA material, or API keys.

In a second terminal run `npm install` if needed, then `npm run dev`. The API listens on port `3001`; Vite proxies `/api` to it. Enter the dashboard secret in Settings when enabling live mode. It is stored for the browser session only and is never part of the frontend build. `npm run build` builds the frontend. The backend creates its PostgreSQL tables at startup. `npm run test:backend` runs the backend integration tests when `TEST_DATABASE_URL` is set to a dedicated test database.

Generate strong random secrets, for example with `node -e "console.log(require('node:crypto').randomBytes(32).toString('hex'))"`. Do not reuse the device and dashboard keys. Telemetry ingestion always requires `ESP32_API_KEY`; dashboard data endpoints always require the separate `DASHBOARD_API_KEY`. The API refuses to start if either is missing, shorter than 32 bytes, or if both are identical.

```powershell
$env:DATABASE_URL = "postgresql://user:password@db.example.com:5432/handwaceng?sslmode=require"
$env:DATABASE_SSL_CA = "<base64-encoded-Aiven-CA-certificate>"
$env:ESP32_API_KEY = "use-a-random-device-secret-of-at-least-32-bytes"
$env:DASHBOARD_API_KEY = "use-a-different-random-dashboard-secret"
$env:PORT = "3001"
$env:HOST = "127.0.0.1"
$env:DEVICE_OFFLINE_AFTER_MS = "15000"
$env:TELEMETRY_MIN_INTERVAL_MS = "30000"
$env:CORS_ORIGIN = "https://dashboard.example.com"
npm run backend
```

The backend rejects browser origins unless they exactly match `CORS_ORIGIN`; configure one explicit dashboard origin, never `*`. ESP32 requests without an `Origin` header authenticate using the device key. Render terminates HTTPS and proxies requests to the Node server, which listens on `0.0.0.0` and `PORT`; do not configure application TLS certificate paths on Render. If ESP32 connects directly, use the Render HTTPS URL and keep certificate validation enabled in the firmware. Configure `VITE_API_BASE_URL` at frontend build time only when the API is not served from the same origin; never put either credential in a `VITE_*` variable.

### Deploy with Vercel, Render, and Aiven

1. Create an Aiven PostgreSQL service and copy its connection URI. Download the service CA certificate and store its base64-encoded contents in Render as `DATABASE_SSL_CA`.
2. Deploy the repository to Render as a Web Service. Use `npm ci` as the build command and `npm start` as the start command. Set `DATABASE_URL`, `DATABASE_SSL_CA`, `ESP32_API_KEY`, `DASHBOARD_API_KEY`, and `CORS_ORIGIN` in the Render environment. Set `CORS_ORIGIN` to the exact deployed Vercel origin. The backend binds to Render's `PORT` on `0.0.0.0`.
3. After the Render service is live, verify `https://<render-service>.onrender.com/api/health`.
4. Import the repository into Vercel. Use `npm run build` and `dist` as the output directory. Set `VITE_API_BASE_URL` to `https://<render-service>.onrender.com`, then redeploy. Do not configure device or dashboard credentials as Vercel build variables.
5. In dashboard Settings, enter the Render API URL and the separate dashboard API key, save, then switch from DEMO MODE after verifying the ESP32 connection. Set the firmware telemetry URL to `https://<render-service>.onrender.com/api/telemetry` and provision the separate device API key.

The PostgreSQL schema is in `backend/schema.sql`; the server applies its `CREATE TABLE IF NOT EXISTS` statements on startup. The former SQLite database is not migrated automatically. Export/import any existing SQLite history separately before switching production traffic.

## Database schema

PostgreSQL enforces foreign keys and stores timestamps as `TIMESTAMPTZ` (UTC instants), structured payloads as JSON, booleans as `BOOLEAN`, and generated identifiers as `BIGSERIAL`.

| Table | Columns and purpose |
|---|---|
| `devices` | `device_id TEXT PRIMARY KEY`, `status TEXT` (`online`/`offline`), `last_seen TIMESTAMPTZ`, `last_payload_json JSON`, `created_at TIMESTAMPTZ`. Latest payload is retained internally; live API responses hide it once stale. |
| `telemetry` | `id BIGSERIAL PRIMARY KEY`, `device_id TEXT` FK, `received_at TIMESTAMPTZ`, `device_timestamp TIMESTAMPTZ`, water/soap remaining `DOUBLE PRECISION NULL`, `sensors_json JSON`, `fan_on BOOLEAN NULL`, `music_playing BOOLEAN NULL`, `system_status TEXT`, `payload_hash TEXT`. Identical consecutive readings are not recorded repeatedly. |
| `activity_events` | `id BIGSERIAL PRIMARY KEY`, `device_id TEXT` FK, `event_id TEXT`, `event_type TEXT`, `quantity_ml DOUBLE PRECISION NULL`, `details_json JSON`, `occurred_at TIMESTAMPTZ`, `received_at TIMESTAMPTZ`; unique `(device_id, event_id)` makes event retries safe. |
| `consumption` | `id BIGSERIAL PRIMARY KEY`, `event_row_id BIGINT UNIQUE` FK to `activity_events`, `device_id TEXT` FK, `resource TEXT` (`water`/`soap`), `volume_ml DOUBLE PRECISION`, `occurred_at TIMESTAMPTZ`. Cumulative totals are derived from these confirmed dispensing events. |

Remaining-volume measurements are nullable because not all hardware has level sensors. They are only exposed as current readings while a recent ESP32 heartbeat confirms connectivity. Exact repeated readings are omitted; sensor-only changes are sampled no more often than `TELEMETRY_MIN_INTERVAL_MS` (default 30 seconds), while supply-level, actuator, or system-status changes are recorded immediately. Historical telemetry, events, and totals remain available offline, clearly as history.

## HTTP API

All responses are JSON. Telemetry payloads are limited to 256 KB. `POST /api/telemetry` requires `Authorization: Bearer <ESP32_API_KEY>`. Dashboard reads (`/api/status`, `/api/dashboard`, `/api/activity`) require `Authorization: Bearer <DASHBOARD_API_KEY>`. `/api/health` is public and contains no device data.

### `POST /api/telemetry` — ESP32 ingest

```json
{
  "deviceId": "HandwaCEng-01",
  "timestamp": "2026-11-30T12:52:00.000Z",
  "waterRemainingMl": 1700,
  "soapRemainingMl": 390,
  "sensors": {
    "water": { "distanceCm": 21.5, "detected": false, "status": "ok" },
    "soap": { "distanceCm": 8.0, "detected": true, "status": "ok" },
    "fan": { "distanceCm": null, "status": "unavailable" }
  },
  "fanOn": false,
  "musicPlaying": false,
  "selectedMelody": "Twinkle Twinkle Little Star",
  "systemStatus": "operational",
  "events": [
    {
      "eventId": "device-boot-id:sequence-1042",
      "type": "water_dispensed",
      "quantityMl": 125,
      "timestamp": "2026-11-30T12:51:59.000Z",
      "details": { "confirmed": true }
    }
  ]
}
```

`deviceId` defaults to `HandwaCEng-01`; sensor measurements and levels may be omitted or `null` when unsupported. Sensor status is `ok`, `error`, or `unavailable`. Dispensing events must include a stable, unique `eventId` and non-negative `quantityMl`. Retry the same event with the same ID: it is acknowledged as a duplicate and will not deduct consumption twice. Valid event types are `water_dispensed`, `soap_dispensed`, `handwash_completed`, `fan_started`, `fan_stopped`, `buzzer_started`, `buzzer_stopped`, `system_status`, and `sensor_error`.

Success response (`202`):

```json
{ "accepted": true, "deviceId": "HandwaCEng-01", "receivedAt": "2026-11-30T12:52:00.100Z", "acceptedEvents": 1, "duplicateEvents": 0 }
```

### Read endpoints

- `GET /api/health` — `{ "ok": true, "timestamp": "..." }`.
- `GET /api/status?deviceId=HandwaCEng-01` — `{ "deviceId": "...", "connected": true, "lastSeen": "...", "current": { ...latest telemetry... } }`. When offline or unknown, `connected` is `false` and `current` is `null`; an old reading is never returned as live.
- `GET /api/dashboard?deviceId=HandwaCEng-01&limit=20` — `{ "status": ..., "totals": { "waterConsumedMl": 125, "soapConsumedMl": 0, "dispensingOperations": 1 }, "recent": [...events...], "history": [...telemetry samples...] }`. History remains available offline. `limit` is clamped to 1–100.
- `GET /api/activity?deviceId=HandwaCEng-01&limit=50` — `{ "events": [...] }`; `limit` is clamped to 1–200.

Invalid JSON/data returns `400`, missing or invalid device/dashboard credentials return `401`, unapproved browser origins return `403`, oversized payloads return `413`, and unknown routes return `404`.

## ESP32 firmware integration

The integrated sketch is in `firmware/HandwaCEng/HandwaCEng.ino`. Use an ESP32 board with Arduino-ESP32 Core 3.x and install the `hd44780` library. Copy `firmware/HandwaCEng/secrets.example.h` to `firmware/HandwaCEng/secrets.h`, then set the Wi-Fi network, the API's HTTPS telemetry URL, the device API key, the server's issuing CA certificate, and a stable device ID. Keep `secrets.h` out of source control. The ESP32 synchronizes its clock before making certificate-validated HTTPS requests; it never disables TLS verification or sends the key over plain HTTP.

The firmware posts a structured snapshot every four seconds from a separate FreeRTOS task, so HTTPS requests do not pause sensor sampling or timed relay shutoff. Snapshots include measured ultrasonic distances and sensor statuses, actual fan/music states, selected melody, system status, and `null` supply readings because this pinout has no tank-level sensors. The server marks devices offline after `DEVICE_OFFLINE_AFTER_MS` (default 15 seconds) without valid telemetry.

Dispense events have chip-specific, persistent monotonic IDs and are stored in ESP32 NVS until the API returns `202` with `accepted: true`. Retries preserve their IDs, so the backend's unique event constraint prevents duplicate consumption deductions, including across device-storage resets. The bounded queue blocks new dispensing when it cannot safely retain another event. Quantities are calibrated timed-pump estimates, not measured flow: set `SOAP_DISPENSE_ML` to the measured amount for `SOAP_DISPENSE_DURATION`, and measure the installed water pump's flow before setting `WATER_FLOW_ML_PER_SECOND`. At its safe default of `0`, water dispensing is disabled rather than sending inaccurate consumption data. If a sensor has no valid echo, its distance is `null` with `status: "error"`; values beyond the hand threshold remain available for diagnostics.

The sketch's melody buttons and local actuator behavior remain local. The web app currently has no authenticated command endpoint or device acknowledgement protocol, so it cannot remotely start or stop pumps, fan, or music; its hardware controls remain read-only. Verify the actual relay polarity, ESP32 pinout, pump calibration, TLS chain, and operation under real water flow before deployment. Ensure every sensor echo output is at or below 3.3 V at the ESP32 input; add level shifting where required.

The dashboard polls the backend every three seconds, displays only recent confirmed hardware readings in live mode, and resumes automatically after valid telemetry returns. Actuator controls are intentionally read-only until corresponding secure backend command endpoints and firmware acknowledgements exist.

## Development, live-mode transition, and verification

1. Run `npm run test:backend`, `npm run build`, then start the API and Vite development server in separate terminals.
2. Keep **DEMO MODE** enabled for interface demonstrations. Its simulated values and sample activities are labeled and are never posted to the backend.
3. Start the API, connect the ESP32, and send a test telemetry heartbeat. Confirm `GET /api/health`, then `GET /api/status` shows `connected: true` and actual values. Confirm the dashboard leaves DEMO MODE only when explicitly switched and reports **LIVE HARDWARE**.
4. Trigger one confirmed dispensing cycle. Verify a new row in `activity_events`, one related `consumption` row, and updated cumulative totals in `/api/dashboard`. Retry its identical `eventId` and confirm totals remain unchanged.
5. Disconnect or power off the ESP32. Within the offline timeout, verify status is `connected: false`, `current: null`, current dashboard readings show unavailable, and historical charts/logs remain marked as recorded history. Reconnect and verify live readings recover automatically.
6. For deployment, use HTTPS for both browser and device traffic, network-isolate the device/API where possible, configure different strong device/dashboard secrets, set an exact allowed `CORS_ORIGIN`, back up PostgreSQL, and build frontend assets with the production API base URL configured, never with credentials embedded.

The API, persistence layer, frontend, and ESP32 telemetry/dispensing-event path are implemented. Physical sensor calibration, Wi-Fi/API credentials, certificate provisioning, pump calibration, and actuator behavior still require commissioning and testing on the actual ESP32 installation.
