# NetPulse 🛡️📡

**NetPulse** is a lightweight, real-time **Network Traffic Analyzer & Intrusion Detection Platform** designed to monitor device communication, detect suspicious network behavior in real time, and visualize live network topology through a modern web dashboard.

Built with a decoupled multi-language architecture combining low-level Linux packet inspection (`C`), an enterprise-grade backend (`Java / Spring Boot`), in-memory stream processing (`Redis`), relational persistence (`PostgreSQL`), machine learning anomaly detection (`Python`), and containerized deployment (`Docker`).

---

## 🧠 Why NetPulse? (vs. Traditional Tools)

- **Not just Wireshark:** Wireshark is an offline/manual microscope for inspecting individual packet bytes after an issue occurs. **NetPulse** runs continuously as an automated flow engine that detects active threats and exposes a live web API.
- **Security by Design:** Only the minimal `C` packet sensor requires elevated network capture capabilities (`CAP_NET_RAW`); the backend API, database, and ML engine run completely unprivileged.
- **Decoupled & Resilient:** Redis Streams decouple packet capture from API processing and ML scoring, preventing packet loss during traffic bursts or service restarts.

---

## 🏗️ System Architecture

```text
[ Linux Network Interface (eth0 / wlan0) ]
                   │
                   ▼
   1. C Packet Sensor (libpcap + hiredis)
      • Captures Ethernet / IPv4 / TCP / UDP / DNS / ARP
      • Aggregates raw packets into 1-second flow summaries
                   │
                   ▼  (Redis Stream: netpulse:flows)
   2. Redis (Message Bus & Real-Time Sliding Windows)
      • Decouples high-speed capture from downstream consumers
      • Powers fast rate-tracking & port-scan detection windows
                   │
        ┌──────────┴──────────┐
        ▼                     ▼
   3. Java Backend        4. Python ML Worker
   (Spring Boot)          (scikit-learn)
   • Rule-based IDS       • Isolation Forest anomaly scoring
   • PostgreSQL storage   • Publishes ML alerts to Redis
   • REST & WebSocket API
        │
        ▼
   5. Web Dashboard (JS + Cytoscape.js)
      • Live Network Topology Graph & Real-Time Threat Alerts
```

---

## 🛠️ Tech Stack

- **Packet Sensor:** C (`gcc`, `libpcap`, `libhiredis`) on Linux
- **Backend API & Rule Engine:** Java (Spring Boot, Spring Data JPA, Spring Data Redis, WebSocket)
- **Message Broker & Cache:** Redis (Streams, Sorted Sets, Pub/Sub)
- **Database:** PostgreSQL
- **ML Anomaly Detection & Testing:** Python (`scikit-learn`, `redis`, `psycopg2`, `scapy`)
- **Frontend:** JavaScript / React + Cytoscape.js *(Network Topology Visualization)*
- **Infrastructure:** Docker & Docker Compose

---

## 📂 Repository Structure

```text
netpulse/
├── sensor-c/               # C packet capture & protocol/flow engine
│   ├── src/
│   └── Makefile
├── backend-java/           # Java Spring Boot REST/WebSocket API & rule detectors
├── ml-python/              # Python ML anomaly detection worker
├── frontend/               # Interactive network topology & alert dashboard
├── scripts/                # Safe simulated attack & traffic generator tools
├── docker-compose.yml      # Orchestrates Redis, PostgreSQL, Backend, ML, Frontend
└── README.md
```

---

## ✨ Planned Features & Roadmap

- [ ] **Phase 1 — C Packet Sensor:** Live capture (`libpcap`), Ethernet/IPv4/TCP/UDP/DNS/ARP header parsing, and flow aggregation.
- [ ] **Phase 2 — Streaming & Storage:** Redis Streams pipeline (`C -> Redis -> Java`) and PostgreSQL schema for devices, flows, and alerts.
- [ ] **Phase 3 — Rule-Based Intrusion Detection:** Real-time detection of Port Scans, SYN Floods / traffic spikes, and unknown MAC addresses.
- [ ] **Phase 4 — API & Live Topology UI:** Spring Boot REST + WebSocket endpoints feeding an interactive device/connection graph.
- [ ] **Phase 5 — ML Anomaly Engine & Simulator:** Unsupervised anomaly detection (`Isolation Forest`) + safe attack-simulation script for reproducible testing.

---

## 🚀 Getting Started *(In Progress)*

### Prerequisites
- Linux (or WSL2 on Windows)
- `gcc`, `make`, `libpcap-dev`
- Java 17+ & Maven/Gradle
- Python 3.10+
- Docker & Docker Compose

### Building the C Sensor
```bash
cd sensor-c
make
```

*(Full Docker Compose instructions and configuration details will be added as each module is completed.)*
