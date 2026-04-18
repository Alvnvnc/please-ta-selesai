# Diagram yang Perlu Dibuat: Polyglot Architecture

## File: Polyglot_Architecture.png

### Deskripsi
Diagram arsitektur polyglot persistence untuk sistem monitoring POME yang menunjukkan alur data antara sensor, application server, PostgreSQL, dan InfluxDB.

### Komponen yang Harus Ditampilkan:

1. **Layer Sensor (Kiri)**
   - Icon sensor (pH, Temperature, DO, TDS, Turbidity, Ammonia)
   - Label: "IoT Sensors (50-100 units)"
   - Protokol: MQTT/HTTP

2. **Application Server (Tengah)**
   - Label: "Application Server"
   - Sub-komponen:
     - API Gateway
     - Business Logic
     - Data Router
   - Bahasa: Golang + Gin Framework

3. **PostgreSQL Database (Kanan Atas)**
   - Icon database relasional
   - Label: "PostgreSQL (RDBMS)"
   - Konten:
     - Device Config
     - User Profiles
     - Alert Rules
     - Metadata
   - Arrow dari App Server (sync, ACID)

4. **InfluxDB Database (Kanan Bawah)**
   - Icon time-series database
   - Label: "InfluxDB (TSDB)"
   - Konten:
     - Sensor Readings
     - Raw Data (7 days)
     - Hourly Aggregates (1 year)
     - Daily Summary (5 years)
   - Arrow dari App Server (async, high throughput)

5. **Continuous Tasks (Dalam InfluxDB)**
   - Icon gear/automation
   - Label: "Auto Downsampling"
   - Arrow: raw → hourly → daily

6. **Dashboard/Query Layer (Bawah)**
   - Label: "Dashboard & Analytics"
   - Arrow query ke InfluxDB (metrics)
   - Arrow query ke PostgreSQL (metadata)
   - Label: "Join in App Layer"

7. **Alert System (Samping)**
   - Label: "Alert Engine"
   - Arrow ke PostgreSQL (rules)
   - Arrow ke InfluxDB (real-time data)
   - Output: Email/SMS/Webhook

### Alur Data (Numbered):
1. Sensor → MQTT/API → App Server
2. App Server → PostgreSQL (config, sync)
3. App Server → InfluxDB (telemetry, async)
4. InfluxDB Continuous Tasks (auto downsampling)
5. Dashboard ← InfluxDB (metrics) + PostgreSQL (metadata)
6. Alert Engine ← PostgreSQL (rules) + InfluxDB (evaluation)

### Warna yang Disarankan:
- PostgreSQL: Biru (#336791)
- InfluxDB: Ungu (#9394FF)
- Application Server: Hijau (#00C853)
- Sensor: Orange (#FF9800)
- Dashboard: Cyan (#00BCD4)

### Tool yang Dapat Digunakan:
- draw.io (diagrams.net)
- Lucidchart
- Microsoft Visio
- PlantUML (untuk diagram as code)

### Ukuran Optimal:
- Width: 1200-1600 px
- Height: 800-1000 px
- Format: PNG dengan background putih
- DPI: 300 untuk kualitas print

### Referensi Style:
Gunakan style diagram arsitektur modern dengan:
- Rounded rectangles untuk komponen
- Solid arrows untuk synchronous communication
- Dashed arrows untuk asynchronous communication
- Icons untuk database dan sensors
- Clear labels dan legends
