Welcome to the Prometheus and Grafana Deployment wiki!

### Overview
This wiki lays out the step-by-step instructions on how to deploy and configure Prometheus and Grafana on a linux (Ubuntu) VM. Furthermore, it also has instructions on deploying a Prometheus exporter, scraping metrics from the exporter endpoint, and finally visualizing the metrics on a Grafana Dashboard. 

### Setting up Linux VM on Azure 

* CPU 1 or 2 vcpu
* Ram 2GB
* Storage 30 to 50 gb

### Installing and Configuring Prometheus
#### Setting up User, Directories and Downloading Prometheus
* Let’s start by creating the Prometheus system user and group: `sudo groupadd --system prometheus`
* The group with ID < 1000 is a system group. Once the system group is added, create Prometheus system user and assign primary group created: `sudo useradd -s /sbin/nologin --system -g prometheus prometheus`
* Create data & configs directories. Prometheus needs a directory to store its data. We will create this under /var/lib/prometheus. `sudo mkdir /var/lib/prometheus`
* Prometheus primary configuration files directory is /etc/prometheus/. It will have some sub-directories: `for i in rules rules.d files_sd; do sudo mkdir -p /etc/prometheus/${i}; done`
* Install wget: `sudo apt update` then `sudo apt -y install wget curl vim`
* Then download latest binary archive for Prometheus: `mkdir -p /tmp/prometheus && cd /tmp/prometheus` then `curl -s https://api.github.com/repos/prometheus/prometheus/releases/latest | grep browser_download_url | grep linux-amd64 | cut -d '"' -f 4 | wget -qi -`
* Extract the file: `tar xvf prometheus*.tar.gz` then `cd prometheus*/`
* Move the binary files to /usr/local/bin/ directory: `sudo mv prometheus promtool /usr/local/bin/`
* Check installed version: `prometheus --version`
* Move Prometheus configuration template to /etc directory: `sudo mv prometheus.yml /etc/prometheus/prometheus.yml`
* Also move consoles and console_libraries to /etc/prometheus directory: `sudo mv consoles/ console_libraries/ /etc/prometheus/`
#### Configuring Prometheus
* Create or edit a configuration file for Prometheus – /etc/prometheus/prometheus.yml: `sudo vim /etc/prometheus/prometheus.yml`
* The default prometheus.yml file already has a template set in it:

![image](https://github.com/aminjafer-n3o/monitoring-wiki/assets/129605331/79e1e509-13f8-4973-8356-c29691143a30)
#### Setting up a Service in systemd for Prometheus
* The command to create the service: <code>sudo tee /etc/systemd/system/prometheus.service<<EOF
[Unit]
Description=Prometheus
Documentation=https://prometheus.io/docs/introduction/overview/
Wants=network-online.target
After=network-online.target
[Service]
Type=simple
User=prometheus
Group=prometheus
ExecReload=/bin/kill -HUP \$MAINPID
ExecStart=/usr/local/bin/prometheus \
  --config.file=/etc/prometheus/prometheus.yml \
  --storage.tsdb.path=/var/lib/prometheus \
  --web.console.templates=/etc/prometheus/consoles \
  --web.console.libraries=/etc/prometheus/console_libraries \
  --web.listen-address=0.0.0.0:9090 \
  --web.external-url=<br/><br/>
SyslogIdentifier=prometheus
Restart=always<br/><br/>
[Install]
WantedBy=multi-user.target
EOF</code>
* Changing directory permissions to give ownership to Prometheus user and group: `for i in rules rules.d files_sd; do sudo chown -R prometheus:prometheus /etc/prometheus/${i}; done` then `for i in rules rules.d files_sd; do sudo chmod -R 775 /etc/prometheus/${i}; done` then `sudo chown -R prometheus:prometheus /var/lib/prometheus/`
* Reload systemd daemon and start the service: `sudo systemctl daemon-reload` then `sudo systemctl start prometheus` then `sudo systemctl enable prometheus`

#### Installing and Configuring Grafana 


#### Setting up node-exporter on VM and scraping metrics into Prometheus


### Setting up kube-state-metrics on Kubernetes and scraping the metrics into Prometheus 


### Setting up cadvisor on kubernetes and scraping the metrics into Prometheus


