## 9-3 SIEM Installation and Research

### Deliverables: (in document or linked from tech journal)

### List what SIEM you will use, what server OS and which agent on the BLUE network you will use

> - I’m going to use Wazuh, as I have experience with it before, launching it on an Ubuntu server, and the agent I’ll be using is the FOG server. This is so I could hypothetically monitor the images I create and keep them more secure.

### List/link the install guide(s) that you will use

- https://wazuh.com/install/

- https://documentation.wazuh.com/current/installation-guide/wazuh-agent/wazuh-agent-package-linux.html

- https://documentation.wazuh.com/current/installation-guide/wazuh-server/step-by-step.html

## Outline the server and agent install steps as it will be valuable for building your Ansible playbooks

### Wazuh Server Installation:

- Curl the Wazuh installation script from the website:

```
https://packages.wazuh.com/4.3/wazuh-install.sh
```

- Run the script:

```
bash wazuh-install.sh --wazuh-dashboard dashboard
```

- Extract wazuh passwords:

```
tar -O -xvf wazuh-install-files.tar wazuh-install-files/wazuh-passwords.txt
```

### Install Wazuh on Rocky Agent (FOG)

- Adding Wazuh Repo

```
rpm --import https://packages.wazuh.com/key/GPG-KEY-WAZUH
```
```
cat > /etc/yum.repos.d/wazuh.repo << EOF
[wazuh]
gpgcheck=1
gpgkey=https://packages.wazuh.com/key/GPG-KEY-WAZUH
enabled=1
name=EL-\$releasever - Wazuh
baseurl=https://packages.wazuh.com/4.x/yum/
protect=1
EOF
```

- Deploy the Wazuh Agent

```
WAZUH_MANAGER="10.0.0.2" yum install wazuh-agent
```

- Enable Wazuh as a system service

```
systemctl daemon-reload
systemctl enable wazuh-agent
systemctl start wazuh-agent
```

- 

