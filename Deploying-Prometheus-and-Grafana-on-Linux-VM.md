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
* 

#### Installing and Configuring Grafana 


#### Setting up node-exporter on VM and scraping metrics into Prometheus


### Setting up kube-state-metrics on Kubernetes and scraping the metrics into Prometheus 


### Setting up cadvisor on kubernetes and scraping the metrics into Prometheus


