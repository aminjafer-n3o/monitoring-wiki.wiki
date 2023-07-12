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
* Changing directory permissions to give ownership to Prometheus user and group: <br/>`for i in rules rules.d files_sd; do sudo chown -R prometheus:prometheus /etc/prometheus/${i}; done`  <br/>`for i in rules rules.d files_sd; do sudo chmod -R 775 /etc/prometheus/${i}; done`  <br/>`sudo chown -R prometheus:prometheus /var/lib/prometheus/`
* Reload systemd daemon and start the service: <br/>`sudo systemctl daemon-reload`  <br/>`sudo systemctl start prometheus`  <br/>`sudo systemctl enable prometheus`
* Check status using systemctl status prometheus command: systemctl status prometheus
* If ufw enabled then open port 9090 on the firewall: sudo ufw allow 9090/tcp
* Try accessing the Prometheus UI using <serverIP or Domain>:9090

#### Setting up TLS on Prometheus server so that its APIs and UI are exposed using https
* First, we need to create the certificate following the [Prometheus guide](https://prometheus.io/docs/guides/tls-encryption/#securing-prometheus-api-and-ui-endpoints-using-tls-encryption). 
* In the Prometheus directory /etc/prometheus created a new file: touch /etc/prometheus/web-config.yml 
* Edit this file using the command: sudo vi /etc/prometheus/web-config.yml
* In the vi editor, first press 'i' to change into the INSERT mode. Add the 'tls_server_config' to the file as shown in the [Guide](https://prometheus.io/docs/guides/tls-encryption/#securing-prometheus-api-and-ui-endpoints-using-tls-encryption)
* Now we will need to edit the systemctl service for Prometheus to refer to the web-config.yml file. To edit the file use the command: `sudo systemctl edit --full prometheus.service`
* Once the file is open in the editor, add/modify the ExcecStart to add the flag `--web.config.file=/etc/prometheus/web-config.yml`
* run `systemctl daemon-reload` 
* Restart the service using `systemctl restart prometheus.service`
* Now you should be able to access Prometheus UI on https

#### Setting up Basic Auth on Prometheus server
* In the same web-config.yml file we need to add a 'basic_auth_user' tag. Under this tag we will specify the users: <br/>
  ```
  basic_auth_users:
    <username>: <base64 encoded password>
  ```
* Now when we access the prometheus UI at <serverIP/DomainName>:9090 then we are prompted for a password.

#### Setting up etckeeper on the VM
Ubuntu has an official [etckeeper](https://ubuntu.com/server/docs/tools-etckeeper) that can be downloaded with apt.

To integrate etckeeper with GitHub so that changes made on GitHub reflect in the Linux `/etc` directory, you can follow these general steps:

1. Set up a Git repository for etckeeper on your local machine:
   - Install etckeeper: `sudo apt-get install etckeeper`
   - Initialize the Git repository for etckeeper: `sudo etckeeper init`
   - Configure etckeeper to use Git: `sudo etckeeper set vcs "git"`
   - **_Important Note: Please set etckeeper, .git, and .etckeeper ownership to the current user to prevent git from wrongly accessing the RSA key in root user. Now you should not use the sudo command with etckeeper_**
   - To set the ownership use the commands: 
     - `sudo chown -R <username>:<username> /etc/.etckeeper`
     - `sudo chown -R <username>:<username> /etc/etckeeper`
     - `sudo chown -R <username>:<username> /etc/.git`
     - now you can use 'etckeeper' without sudo keyword     

2. Create a new private repository on GitHub:
   - Go to the GitHub website (https://github.com) and log in to your account.
   - Click on the "New" button to create a new repository.
   - Provide a name and optional description for the repository.
   - Choose any additional settings you require and create the repository.

3. Configure etckeeper to use the GitHub repository:
   - On your local machine, navigate to the etckeeper configuration directory: `cd /etc/etckeeper`
   - Edit the 'etckeeper.conf' file: `sudo nano etckeeper.conf`
   - Uncomment the line that starts with `PUSH_REMOTE` and set it to the GitHub SSH repository URL, for example:
     ```
     PUSH_REMOTE="origin git@github.com:<username>/<repository>.git"
     ```
   - Save the file and exit the text editor.

4. To use SSH for pushing changes from etckeeper to a GitHub remote repository, you need to set up SSH authentication and configure the Git remote repository to use the SSH URL. Here's a step-by-step guide:

   - [Generate SSH key pair](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent) (if not already done):
     - Run the following command to generate a new SSH key pair:
       ```
       ssh-keygen -t ed25519 -C "your_email@example.com"
       ```
       Replace `"your_email@example.com"` with your email address associated with your GitHub account.
   - Press Enter to accept the default file location (`~/.ssh/id_rsa`) and choose a passphrase if desired.

   - Add the SSH key to your GitHub account:
     - Copy the public key to the clipboard using the following command:
       ```bash
       cat ~/.ssh/id_rsa.pub
       ```
     - Visit the GitHub website, go to your account settings, and navigate to the SSH and GPG keys section.
     - Click on "New SSH key" and paste the copied public key into the provided field.
     - Give the key a descriptive title and save it.

   - Configure the Git remote repository to use SSH:
     - In the etckeeper repository directory (`/etc/.etckeeper`), run the following command to change the remote URL to the SSH URL:
       ```bash
       sudo git remote set-url origin git@github.com:your-username/your-repo.git
       ```
       Replace `your-username` with your GitHub username and `your-repo` with the name of your repository.

   - Push changes to the GitHub remote repository:
     - Make changes to the `/etc` directory as needed.
     - Use the `etckeeper commit` command to commit the changes:
       ```bash
       sudo etckeeper commit "Your commit message"
       ```     
     - Etckeeper will now use SSH authentication to push changes to the GitHub remote repository.

### Scraping Prometheus own metrics and node-exporter metrics
Here we will configure the Prometheus configuration file to scrape it's own metrics and also deploy node-exporter on the VM to get it's own metrics. 

* To scrape it's own metrics, ensure that the following is available under 'scrape_configs' in the prometheus.yml file:
  ```
  - job_name: "prometheus"
     # metrics_path defaults to '/metrics'
     # scheme defaults to 'http'.
     scheme: https
     static_configs:
       - targets: ["localhost:9090"]
     basic_auth:
       username: '<username>'
       password: '<plain text password>'
  ```
* After adding the job mentioned above, we need to restart the Prometheus service: `sudo systemctl restart prometheus.service`
* Now, if we check the targets in Prometheus using '<serverip/domain>:9090/targets' then we'll see Prometheus endpoint https://<serverIp/domain>:9090/metrics

Next we will [install node-exporter](https://prometheus.io/docs/guides/node-exporter/) on the VM and configure Prometheus to scrape the metrics. This is a [complete guide](https://developer.couchbase.com/tutorial-node-exporter-setup) on installing and setting up a service for node-exporter.
* download the node-exporter binaries. Check the latest version in [Prometheus Downloads](https://prometheus.io/download/) and update the command below accordingly:
  ```
  wget \
  https://github.com/prometheus/node_exporter/releases/download/v1.0.1/node_exporter-1.0.1.linux-amd64.tar.gz
  ```
* Create user and directories for node-exporter:
  ```
  sudo groupadd -f node_exporter
  sudo useradd -g node_exporter --no-create-home --shell /bin/false node_exporter
  sudo mkdir /etc/node_exporter
  sudo chown node_exporter:node_exporter /etc/node_exporter
  ```
* Extract the binary:
  ```
  tar -xvf node_exporter-1.0.1.linux-amd64.tar.gz
  mv node_exporter-1.0.1.linux-amd64 node_exporter-files
  ```
* Install Node Exporter. Basically here we copy the files to the appropriate directories:
  ```
  sudo cp node_exporter-files/node_exporter /usr/bin/
  sudo chown node_exporter:node_exporter /usr/bin/node_exporter
  ```
* Create a node exporter service file: `sudo vi /usr/lib/systemd/system/node_exporter.service`
* Paste the following content into the text editor:
  ```
  [Unit]
  Description=Node Exporter
  Documentation=https://prometheus.io/docs/guides/node-exporter/
  Wants=network-online.target
  After=network-online.target

  [Service]
  User=node_exporter
  Group=node_exporter
  Type=simple
  Restart=on-failure
  ExecStart=/usr/bin/node_exporter \
    --web.listen-address=:9100

  [Install]
  WantedBy=multi-user.target
  ```
* Set appropriate permission on the service file: `sudo chmod 664 /usr/lib/systemd/system/node_exporter.service`
* Finally, we reload systemd and start node-exporter: 
  ```
  sudo systemctl daemon-reload
  sudo systemctl start node_exporter
  ```
* Check the node exporter: `sudo systemctl status node_exporter`
* Configure the service to start at boot: `sudo systemctl enable node_exporter.service`
* Verify if the node exporter is running at `http://<node_exporter-ip>:9200/metrics`
* Remove the temporary files `rm -rf node_exporter-1.0.1.linux-amd64.tar.gz node_exporter-files`
* Now we need to update the Prometheus Configuration to scrape the endpoint. In the prometheus.yml configuration file we add the following under 'scrape_config': 
  ```
  - job_name: node-exporter-vm
    static_configs:
      - targets: ["<serverIP/hostname>:9100"]
        labels:
          alias: server-own-metrics
  ```
* After adding the job mentioned above, we need to restart the Prometheus service: `sudo systemctl restart prometheus.service`.
* If we now check the Prometheus Targets under 'https://<serverIp/domain>:9090/targets' we should see the endpoint with specified job name and target url.

### Installing and Configuring Grafana 

#### Downloading and setting up Grafana
We will download and install Grafana using the official APT repository. The instructions are extracted from this [Article](https://computingforgeeks.com/how-to-install-grafana-on-ubuntu-linux-2/) 

* Ensure system is updated: `sudo apt update`
* Add the Grafana APT repository:   
  ```
  sudo apt install -y gnupg2 curl software-properties-common
  curl -fsSL https://packages.grafana.com/gpg.key|sudo gpg --dearmor -o /etc/apt/trusted.gpg.d/grafana.gpg
  ```
* Install the APT repository: `sudo add-apt-repository "deb https://packages.grafana.com/oss/deb stable main"`
* Now Install Grafana: `sudo apt -y install grafana`
* Start The grafana service: `sudo systemctl enable --now grafana-server`
* Ensure that the service is running: `systemctl status grafana-server.service` 
* If ufw is working and enabled, we need to open the port 3000 for Grafana: 
  ```
  sudo ufw allow ssh
  sudo ufw allow 3000/tcp
  ```
* Now we can access grafana dashboard at <serverip/domain>:3000 and the first time we can login using 'admin' for both user and password.

#### Configuring Grafana to use HTTPS
Grafana documentation has a complete [Guide](https://grafana.com/docs/grafana/latest/setup-grafana/set-up-https/) on setting up the HTTPS. For configuring HTTPS on the Azure VM we require a domain. 

#### Configuring Datasource and Dashboards in Grafana.
Currently we have Prometheus metrics and Node Exporter metrics for which we can visualize in Grafana. There are many readily available dashboards for the official exporters that can be used but they may require minor modification and tweaks. 
* Go to connections from the Menu in the UI:   
  ![image](https://github.com/aminjafer-n3o/monitoring-wiki/assets/129605331/21e9d19c-876d-4683-8d21-0eb965d96ee4)
* Search for and then select the Prometheus Datasource:  
  ![image](https://github.com/aminjafer-n3o/monitoring-wiki/assets/129605331/bfd67eff-4f1f-42e8-bed4-2b44a54ac84c)
* Enter the configuration details for the DataSource like the Prometheus server domain/IP:
  ![image](https://github.com/aminjafer-n3o/monitoring-wiki/assets/129605331/2c1c92e8-6564-4a5f-af6b-18f4cbc343f1)
* At the bottom of the page you can test and then save the data source. 
* Now we can add a Dashboard for node-exporter using the import functionality in dashboards:
  ![image](https://github.com/aminjafer-n3o/monitoring-wiki/assets/129605331/64da4713-37c7-4cf1-bb74-66b069139a45)
  ![image](https://github.com/aminjafer-n3o/monitoring-wiki/assets/129605331/c6b204cb-75a7-4ad2-8def-d347b4321f6b)
* On the import page specify 1860 in ID field and click load:  
  ![image](https://github.com/aminjafer-n3o/monitoring-wiki/assets/129605331/15b8c445-aa11-45d4-a95d-f57825cbdb38)
* Now confirm the name, Folder and data source. Click Import to complete the import process. 
* Go back to the list of Dashboards and select the one we just imported. It should start displaying some metrics data on the graphs:
  ![image](https://github.com/aminjafer-n3o/monitoring-wiki/assets/129605331/8ad14efa-2474-4b43-a8c5-b4819b62e2fa)

#### Configuring Grafana to work with AzureAD Auth2.0
The Grafana Documentation has a complete [guide for this](https://grafana.com/docs/grafana/latest/setup-grafana/configure-security/configure-authentication/azuread/)

### Setting up kube-state-metrics on Kubernetes and scraping the metrics into Prometheus 
To keep the deployment simple, we will be using the example provided in the [kube-state-metrics](https://github.com/kubernetes/kube-state-metrics) official docs.
* On our local machine, we download/clone the git repo for [kube-state-metrics](https://github.com/kubernetes/kube-state-metrics): `git clone https://github.com/kubernetes/kube-state-metrics.git`
* Navigate into the repository: `git clone https://github.com/kubernetes/kube-state-metrics.git`
* We need to verify that we have added the kubernetes cluster in the kubectl context and that the current one is configured. To check which one is currently configured we use the command: `kubectl config get-contexts`
* Now we use the standard example for deploying the Kube-state-metrics using kubectl. This will apply the yaml files under the example/standard/ directory in the cloned repo: `kubectl apply -f examples/standard/`
* The pods and service should be created which we can verify by using the commands: 
  ```
  kubectl get pods
  kubectl get svc
  ```
* If this is deployed on Kubernetes in Docker desktop, then the metrics endpoint for Kube state metrics will not be exposed directly on the port or IP specified on the service.yml file, rather we will need to specify an available port minikube instance on Docker. Then to access it locally we can use http://localhost:<port>/metrics.
* On Azure Kubernetes the traffic is routes via ambassador hence we will need to work out how the endpoint will be exposed to the Linux VM. I believe we should be able to expose it on the intranet in Azure without having to expose publicly. 

### Setting up Prometheus Node Exporter using daemonset on Kubernetes Cluster to scrape node level metrics
We need to deploy node exporter on all the Kubernetes nodes as a daemonset. Daemonset makes sure one instance of node-exporter is running in all the nodes. It exposes all the node metrics on port 9100 on the /metrics endpoint. We then create a service that listens on port 9100 and points to all the daemonset node exporter pods. We would be monitoring the service endpoints (Node exporter pods) from Prometheus using the endpoint job config.

#### Creating the Daemonset and Service for exposing the node metrics

* We create a daemonset.yaml file that will specify the node exporter pods to deploy. This is creating it another namespace called 'monitoring':

  ```
  apiVersion: apps/v1
  kind: DaemonSet
  metadata:
    labels:
      app.kubernetes.io/component: exporter
      app.kubernetes.io/name: node-exporter
    name: node-exporter
    namespace: monitoring
  spec:
    selector:
      matchLabels:
        app.kubernetes.io/component: exporter
        app.kubernetes.io/name: node-exporter
    template:
      metadata:
        labels:
          app.kubernetes.io/component: exporter
          app.kubernetes.io/name: node-exporter
      spec:
        containers:
        - args:
          - --path.sysfs=/host/sys
          - --path.rootfs=/host/root
          - --no-collector.wifi
          - --no-collector.hwmon
          - --collector.filesystem.ignored-mount-points=^/(dev|proc|sys|var/lib/docker/.+|var/lib/kubelet/pods/.+)($|/)
          - --collector.netclass.ignored-devices=^(veth.*)$
          name: node-exporter
          image: prom/node-exporter
          ports:
            - containerPort: 9100
              protocol: TCP
          resources:
            limits:
              cpu: 250m
              memory: 180Mi
            requests:
              cpu: 102m
              memory: 180Mi
          volumeMounts:
          - mountPath: /host/sys
            mountPropagation: HostToContainer
            name: sys
            readOnly: true
          - mountPath: /host/root
            mountPropagation: HostToContainer
            name: root
            readOnly: true
        volumes:
        - hostPath:
            path: /sys
          name: sys
        - hostPath:
            path: /
          name: root
  ```
* Now deploy the daemonset using the kubectl command: `kubectl create -f daemonset.yaml`
* Verify the daemonset deployment: `kubectl get daemonset -n monitoring`
* Now create another file called the service.yml: 
  ```
  ---
  kind: Service
  apiVersion: v1
  metadata:
    name: node-exporter
    namespace: monitoring
    annotations:
        prometheus.io/scrape: 'true'
        prometheus.io/port:   '9100'
  spec:
    selector:
        app.kubernetes.io/component: exporter
        app.kubernetes.io/name: node-exporter
    ports:
    - name: node-exporter
      protocol: TCP
      port: 9100
      targetPort: 9100
  ```
* Create the service: `kubectl create -f service.yaml`
* Now we can check the service endpoints: `kubectl get endpoints -n monitoring` 
* The 'node-exporter' endpoint will be having the IP:Port list for each node: 
  ![image](https://github.com/aminjafer-n3o/monitoring-wiki/assets/129605331/b9c6045a-f9b0-4cd0-a699-d141a43aca33)
* If deploying on Kubernetes running on docker desktop we need to check if the metrics are exposed on the localhost
* Next, we need to update the Prometheus config to scrape these metrics. We might need service-discovery mechanisms in Prometheus.

### Challenges of setting up Prometheus outside the Kubernetes cluster
#### Overview
When setting up any monitoring stack, we always prefer to have it setup external to resources that we are monitoring. Let's say we are trying to monitor a Kubernetes cluster for tracking resource usage by the various components like Nodes, Pods, Containers etc. Here we would prefer to not install the monitoring stack of Prometheus and/or Grafana on the same cluster since if there is any issue in the cluster itself, we will potentially lose access to the monitoring tools thus leaving us in the dark. 
The main challenge arises when we actually try to implement this approach. Prometheus in specific, is especially designed to run within the same cluster that we need to monitor since it uses Kubernetes Service Discovery to automatically get the Kubernetes objects like Nodes, and Pods and then scrapes the metrics from them. When trying to retrieve metrics from outside the cluster, we do not have a reliable way as also discussed in detail [here](https://github.com/prometheus/prometheus/issues/4633). This would require us to setup a proxy that the Prometheus external installation would be scraping and internally the proxy would then redirect the request to other resources within the cluster.
There are two other ways to reliably monitor a Kubernetes cluster: Prometheus Federation, and Prometheus Remote Write. Remote Write is arguably the better approach for certain reasons. 

### Using the Kube-Prometheus stack to deploy Prometheus on the Kubernetes cluster
* Modification of the manifest files
* Configuring remote write on the Central Prometheus
* To configure remote write on K8s Prometheus we need to take into account the basic auth that is enabled on the central Prometheus. 
* Use the [secrets](https://kubernetes.io/docs/tasks/configmap-secret/managing-secret-using-config-file/) option in kubernetes to store the username and password. 
* In the manifests folder of the kube-prometheus stack, we need to edit the prometheus-prometheus.yml file. 
* Configuring remote write on the K8s Prometheus instance
* Get the K8s Prometheus to write to the Central Prometheus instance. 
* https://grafana.com/docs/grafana-cloud/kubernetes-monitoring/other-methods/prometheus/remote_write_operator/#create-a-kubernetes-secret-to-store-grafana-cloud-credentials
* To actually access a resource outside the cluster we usually use [externalname service](https://www.ithands-on.com/2021/06/kubernetes-101-externalname-service.html)
* [Deploying ftp on ubuntu](https://www.hostinger.com/tutorials/how-to-setup-ftp-server-on-ubuntu-vps/#:~:text=To%20start%2C%20launch%20FileZilla%20and,the%20Ubuntu%20FTP%20server%20details.&text=Once%20ready%2C%20click%20Connect%2C%20and,After%20that%2C%20hit%20OK.)
* https://github.com/n3oltd/devops/issues/21


