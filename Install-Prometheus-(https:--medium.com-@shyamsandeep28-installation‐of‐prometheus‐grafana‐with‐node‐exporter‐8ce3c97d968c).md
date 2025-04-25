# Install Prometheus on Your Server
~~~
sudo apt update -y
~~~
## 1.Creating Prometheus System Users and Directory
~~~
sudo useradd --no-create-home --shell /bin/false prometheus
sudo useradd --no-create-home --shell /bin/false node_exporter
sudo mkdir /etc/prometheus
sudo mkdir /var/lib/prometheus
~~~
## 2.Update Prometheus user
~~~
sudo chown prometheus:prometheus /etc/prometheus

sudo chown prometheus:prometheus /var/lib/prometheus
~~~
# 3.Download Prometheus Binary File
~~~
cd /opt/
wget https://github.com/prometheus/prometheus/releases/download/v2.26.0/prometheus-2.26.0.linux-amd64.tar.gz
tar -xvf prometheus-2.26.0.linux-amd64.tar.gz
cd prometheus-2.26.0.linux-amd64

~~~
## 5.Copy Prometheus Binary files
~~~
sudo cp /opt/prometheus-2.26.0.linux-amd64/prometheus /usr/local/bin/
sudo cp /opt/prometheus-2.26.0.linux-amd64/promtool /usr/local/bin/
~~~
## 6.Update Prometheus user ownership on Binaries
~~~
sudo chown prometheus:prometheus /usr/local/bin/prometheus
sudo chown prometheus:prometheus /usr/local/bin/promtool
~~~
## 7.Copy Prometheus Console Libraries
~~~
sudo cp -r /opt/prometheus-2.26.0.linux-amd64/consoles /etc/prometheus
sudo cp -r /opt/prometheus-2.26.0.linux-amd64/console_libraries /etc/prometheus
sudo cp -r /opt/prometheus-2.26.0.linux-amd64/prometheus.yml /etc/prometheus
~~~
## 8.Update Prometheus ownership on Directories
~~~
sudo chown -R prometheus:prometheus /etc/prometheus/consoles
sudo chown -R prometheus:prometheus /etc/prometheus/console_libraries
sudo chown -R prometheus:prometheus /etc/prometheus/prometheus.yml
~~~
## 9.Check Prometheus Version
~~~
prometheus --version
promtool --version
~~~
## 10.Prometheus configuration file
~~~
cat /etc/prometheus/prometheus.yml
~~~
## config file
~~~
# Alertmanager configuration
alerting:
  alertmanagers:
  - static_configs:
    - targets:
      # - alertmanager:9093
# Load rules once and periodically evaluate them according to the global 'evaluation_interval'.
rule_files:
  # - "first_rules.yml"
  # - "second_rules.yml"
# A scrape configuration containing exactly one endpoint to scrape:
# Here it's Prometheus itself.
scrape_configs:
  # The job name is added as a label `job=<job_name>` to any timeseries scraped from this config.
  - job_name: 'prometheus'
    # metrics_path defaults to '/metrics'
    # scheme defaults to 'http'.
  static_configs:
  - targets: ['localhost:9090']
~~~
## 11.Creating Prometheus Systemd file
~~~
sudo -u prometheus /usr/local/bin/prometheus \
        --config.file /etc/prometheus/prometheus.yml \
        --storage.tsdb.path /var/lib/prometheus/ \
        --web.console.templates=/etc/prometheus/consoles \
        --web.console.libraries=/etc/prometheus/console_libraries
~~~
## Now we will create a system service file in /etc/systemd/system location.

~~~
[Service]
User=prometheus
Group=prometheus
Type=simple
ExecStart=/usr/local/bin/prometheus \
    --config.file /etc/prometheus/prometheus.yml \
    --storage.tsdb.path /var/lib/prometheus/ \
    --web.console.templates=/etc/prometheus/consoles \
    --web.console.libraries=/etc/prometheus/console_libraries
[Install]
WantedBy=multi-user.targ
~~~
##  reload daemon services.
~~~
sudo systemctl daemon-reload
sudo systemctl start prometheus
sudo systemctl enable prometheus
sudo systemctl status prometheus

~~~
## 12.Accessing Prometheus
~~~
sudo ufw allow 9090/tcp
~~~
### #15.Install Node Exporter on Ubuntu 20.04 LTS
~~~
wget https://github.com/prometheus/node_exporter/releases/download/v1.2.0/node_exporter-1.2.0.linux-amd64.tar.gz
sudo tar xvzf node_exporter-1.2.0.linux-amd64.tar.gz
cd node_exporter-1.2.0.linux-amd64
sudo cp node_exporter /usr/local/bin

~~~
## 16.Creating Node Exporter Systemd service
~~~
cd /lib/systemd/system
sudo nano node_exporter.service
~~~
## conf file
~~~
[Unit]
Description=Node Exporter
Wants=network-online.target
After=network-online.target
[Service]
Type=simple
User=node_exporter
Group=node_exporter
ExecStart=/usr/local/bin/node_exporter \
— collector.mountstats \
— collector.logind \
— collector.processes \
— collector.ntp \
— collector.systemd \
— collector.tcpstat \
— collector.wifi
Restart=always
RestartSec=10s
[Install]
WantedBy=multi-user.target
~~~
## Now lets start and enable the node_exporter service using below commands

~~~
sudo systemctl daemon-reload
sudo systemctl enable node_exporter
sudo systemctl start node_exporter
sudo systemctl status node_exporter
~~~
### #17.Configure the Node Exporter as a Prometheus target
~~~
cd /etc/prometheus
sudo nano prometheus.yml
~~~
## conf file
~~~
- targets: [‘localhost:9090’, ‘localhost:9100’]
~~~
## Now restart the Prometheus Service

~~~
sudo systemctl restart prometheus
~~~


