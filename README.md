# NetPulse 🛡️

**NetPulse** is a lightweight, real-time Network Traffic Analyzer and Intrusion Detection platform. It combines a low-level **C** packet capture engine with a **Java (Spring Boot)** backend, **Redis** stream processing, **PostgreSQL** persistence, and a **Python** Machine Learning anomaly detector—orchestrated with **Docker**.

> 🚧 *Status: Active Development*

---

## 🎯 Why NetPulse?

Traditional tools like **Wireshark** are built for manual, offline packet inspection by an expert after an issue happens. **NetPulse** is designed to run continuously as an automated monitoring system:
- Aggregates raw packets into lightweight behavioral flows instead of dumping millions of raw bytes.
- Detects real-time threats (port scans, traffic spikes, unknown devices) using in-memory sliding windows.
- Scores subtle abnormal traffic patterns using unsupervised Machine Learning.
- Visualizes live device-to-device and external network connections on an interactive web topology map.

---

## 🏗️ System Architecture

```text
[ Linux Network Interface (eth0 / wlan0) ]
                   │
                   ▼
   1. C Packet Sensor (libpcap)
      • Captures Ethernet, IPv4, TCP, UDP, DNS, ARP
      • Aggregates raw packets into flow summaries
                   │
                   ▼
   2. Redis (In-Memory Stream & Sliding-Window Cache)
      • Decouples high-speed C capture from backend processing
      • Powers real-time rate/port-scan counters
                   │
        ┌──────────┴──────────┐
        ▼                     ▼
   3. Java (Spring Boot)    4. Python (ML Worker)
      • Rule-based detectors   • Isolation Forest anomaly scoring
      • REST + WebSocket API   • Learns baseline traffic behavior
        │                     │
        └──────────┬──────────┘
                   ▼
   5. PostgreSQL (Persistent Storage)
      • Device inventory, historical flows, security alerts
                   │
                   ▼
   6. Web Dashboard (JavaScript + Cytoscape.js)
      • Live Network Topology Graph & Alert Feed
```

---

## 🛠️ Tech Stack

- **Packet Sensor:** C (`gcc`, `make`, `libpcap`)
- **Backend API & Rule Engine:** Java (Spring Boot, REST, WebSockets)
- **Caching & Message Stream:** Redis
- **Database:** PostgreSQL
- **Anomaly Detection:** Python (`scikit-learn`)
- **Frontend:** JavaScript, HTML/CSS, Cytoscape.js
- **Containerization & CI:** Docker, Docker Compose, GitHub Actions

---

## 📂 Project Structure

```text
netpulse/
├── sensor-c/           # C packet capture & protocol parser (libpcap)
├── backend-java/       # Spring Boot REST/WebSocket API, Redis & DB integration
├── ml-python/          # Python ML anomaly scoring worker & simulation scripts
├── frontend/           # Interactive network topology & alert dashboard
├── docker-compose.yml  # Multi-container setup (Redis, PostgreSQL, Backend, ML)
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites
- Linux (or WSL2) with `gcc`, `make`, and `libpcap-dev`
- Docker & Docker Compose
- Java 17+ & Python 3.10+ (for local development outside Docker)

### 1. Build the C Packet Sensor
```bash
cd sensor-c
make
sudo ./netpulse-sensor
```
*(Root or `CAP_NET_RAW` capability is required to capture live packets on a network interface.)*

### 2. Start Infrastructure & Services
```bash
docker compose up --build
```
*(Setup instructions will expand as backend, ML, and frontend modules are completed.)*

---

## 🗺️ Roadmap

- [x] Repository & project structure initialization
- [ ] **Phase 1:** C `libpcap` packet capture & Ethernet/IP/TCP/UDP/DNS parser
- [ ] **Phase 2:** Redis flow pipeline, PostgreSQL schema & Java Spring Boot rule detectors (Port Scan, SYN Spike, Unknown MAC)
- [ ] **Phase 3:** REST & WebSocket API + Interactive Network Topology UI
- [ ] **Phase 4:** Python ML anomaly detector, safe attack simulation script & GitHub Actions CI
