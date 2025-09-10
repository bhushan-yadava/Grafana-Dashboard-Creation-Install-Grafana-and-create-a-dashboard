# 🚀 Monitoring Stack with Prometheus, Node Exporter, and Grafana

This project sets up a complete monitoring solution using **Docker Compose** to run:
- ✅ Prometheus: Collects system metrics  
- ✅ Node Exporter: Exposes system-level metrics (CPU, memory, etc.)  
- ✅ Grafana: Visualizes metrics in a beautiful dashboard

---

## ✅ Features

- Prometheus scrapes metrics from Node Exporter every 15 seconds  
- Grafana dashboard displays CPU and Memory usage in real-time  
- Simple Docker-based setup — no local installations required

---

## ⚡ Prerequisites

- Docker & Docker Compose installed  
  🔗 https://www.docker.com/products/docker-desktop

---

## 🚀 Usage

1. Clone this repository:
   
   git clone https://github.com/your-username/monitoring-stack.git
   cd monitoring-stack

2. Start the monitoring stack:

docker-compose up -d


### Access services:

Prometheus → http://localhost:9090

Grafana → http://localhost:3000

(Default login: admin / admin)

### Configure Grafana Data Source:

URL: http://prometheus:9090

Import or create dashboards to visualize CPU and Memory usage:

### CPU Query:

100 - (avg by(instance) (irate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)


### Memory Query:

(node_memory_MemTotal_bytes - node_memory_MemAvailable_bytes) / node_memory_MemTotal_bytes * 100

⚡ Project Structure
monitoring-stack/
├── docker-compose.yml
├── prometheus.yml
├── .gitignore
└── README.md

✅ Cleanup

To stop and remove containers:

docker-compose down
