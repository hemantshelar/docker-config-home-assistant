# MQTT Temperature Sensor Setup

## Overview

This setup simulates a temperature sensor publishing telemetry to Mosquitto, with Home Assistant consuming and displaying it.

**Telemetry format:** `id`, `date-time`, `temperature` (Celsius)

---

## 1. Start the Stack

```powershell
docker compose down
docker compose up -d
```

> **Note:** If you already have Mosquitto running on port 1883, either stop it or remove the `mosquitto` service from `docker-compose.yml` and use `host.docker.internal` as the broker in `config/configuration.yaml`.

---

## 2. MQTTX Configuration

Connect MQTTX to your broker:

- **Host:** `localhost`
- **Port:** `1883`
- **Client ID:** any (e.g. `neoeye`)

### Publish Temperature Telemetry

- **Topic:** `sensors/temperature`
- **Payload format:** JSON
- **Example payload:**

```json
{
  "id": "sensor-001",
  "date-time": "2026-03-15 18:30:00",
  "temperature": 23.5
}
```

### Sample Payloads (copy & paste into MQTTX)

```json
{"id": "sensor-001", "date-time": "2026-03-15 18:30:00", "temperature": 23.5}
```

```json
{"id": "sensor-001", "date-time": "2026-03-15 19:00:00", "temperature": 24.2}
```

```json
{"id": "sensor-001", "date-time": "2026-03-15 19:15:00", "temperature": 22.8}
```

---

## 3. Home Assistant

1. Restart Home Assistant after config changes: **Settings → System → Restart**
2. Add the sensor to your dashboard:
   - **Overview → Edit (pencil) → Add card**
   - Choose **Entity** and select **Simulated Temperature**
3. The sensor shows:
   - **State:** temperature value (°C)
   - **Attributes:** `id`, `date_time`

---

## 4. Using Existing Mosquitto

If Mosquitto runs elsewhere (e.g. another Docker project):

1. Remove the `mosquitto` service from `docker-compose.yml`
2. Remove `depends_on: mosquitto` from the homeassistant service
3. In `config/configuration.yaml`, set:
   ```yaml
   mqtt:
     broker: host.docker.internal  # Windows/Mac Docker Desktop
     port: 1883
   ```
