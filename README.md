# Prometheus-Grafana-Setup

#### Update & Install Prometheus
```bash
sudo apt update
sudo apt install -y prometheus
sudo systemctl start prometheus
sudo systemctl enable prometheus
```
>Check-
```bash
sudo systemctl status prometheus
```
>Browser-
```text
http://localhost:9090/
```
---

#### Grafana Installation
```bash
sudo apt install -y wget gpg
wget -q -O - https://packages.grafana.com/gpg.key | gpg --dearmor | sudo tee /usr/share/keyrings/grafana-archive-keyring.gpg >/dev/null
echo "deb [signed-by=/usr/share/keyrings/grafana-archive-keyring.gpg] https://packages.grafana.com/oss/deb stable main" | sudo tee /etc/apt/sources.list.d/grafana.list
sudo apt update
sudo apt install -y grafana
sudo systemctl start grafana-server
sudo systemctl enable grafana-server
```
>Browser-
```text
http://localhost:3000/
```
---

####
```bash

```
---

####
```bash

```
---
