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
* Now we will need to edit the systemctl service for Prometheus to refer to the web-config.yml file. To edit the file use the command: `systemctl edit --full prometheus.yml`
* Once the file is open in the editor, add/modify the ExcecStart to add the flag `--web.config.file=/etc/prometheus/web-config.yml`
* Restart the service using `systemctl restart prometheus.service`
* Now you should be able to access Prometheus UI on https

#### Setting up etckeeper on the VM
Ubuntu has an official [etckeeper](https://ubuntu.com/server/docs/tools-etckeeper) that can be downloaded with apt.

To integrate etckeeper with GitHub so that changes made on GitHub reflect in the Linux `/etc` directory, you can follow these general steps:

1. Set up a Git repository for etckeeper on your local machine:
   - Install etckeeper: `sudo apt-get install etckeeper`
   - Initialize the Git repository for etckeeper: `sudo etckeeper init`
   - Configure etckeeper to use Git: `sudo etckeeper set vcs "git"`

2. Create a new repository on GitHub:
   - Go to the GitHub website (https://github.com) and log in to your account.
   - Click on the "New" button to create a new repository.
   - Provide a name and optional description for the repository.
   - Choose any additional settings you require and create the repository.

3. Configure etckeeper to use the GitHub repository:
   - On your local machine, navigate to the etckeeper configuration directory: `cd /etc/etckeeper`
   - Edit the `etckeeper.conf` file: `sudo nano etckeeper.conf`
   - Uncomment the line that starts with `PUSH_REMOTE` and set it to the GitHub repository URL, for example:
     ```
     PUSH_REMOTE="origin git@github.com:<username>/<repository>.git"
     ```
   - Save the file and exit the text editor.

4. Set up SSH keys for authentication (if needed):
   - If you haven't already, [generate an SSH key pair](https://www.digitalocean.com/community/tutorials/how-to-set-up-ssh-keys-on-ubuntu-20-04) on your local machine using `ssh-keygen`.
   - In the terminal enter the command: `ssh-keygen`
   - This will output the public/private rsa key pair and also alert you if one was already existing and ask to overwrite it.
   - There will be a prompt to give a file name, you may use 'ssh-key' as the name.
   - There will be a prompt to enter a passphrase
   - After providing the passphrase, the output will show you where the private and public keys are stored. 
   - To display the contents of the public key use the command: `cat ~/.ssh/id_rsa.pub`
   - Add the public key (`ssh-key.pub`) to your GitHub account by going to "Settings" -> "SSH and GPG keys" -> "New SSH key".
   - Ensure that the private key (`ssh-key`) is present in the `~/.ssh` directory and has the appropriate permissions.

5. 

Now, whenever you make changes to the `/etc` directory and commit them using `sudo etckeeper commit`, you can use `sudo etckeeper push` to push those changes to the GitHub repository.

Note: It's important to exercise caution when making changes to critical system files in the `/etc` directory. Always ensure you have proper backups and understand the implications of modifying these files.

#### Installing and Configuring Grafana 


#### Setting up node-exporter on VM and scraping metrics into Prometheus


### Setting up kube-state-metrics on Kubernetes and scraping the metrics into Prometheus 


### Setting up cadvisor on kubernetes and scraping the metrics into Prometheus


