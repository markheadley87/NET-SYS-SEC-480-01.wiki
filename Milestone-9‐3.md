## 9-3 SIEM Installation and Research

### Deliverables: (in document or linked from tech journal)

### List what SIEM you will use, what server OS and which agent on the BLUE network you will use

- I’m going to use Wazuh, as I have experience with it before, launching it on an Ubuntu server, and the agent I’ll be using is the FOG server. This is so I could hypothetically monitor the images I create and keep them more secure.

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
bash ./wazuh-install.sh
```

- Extract wazuh passwords:

```
tar -O -xvf wazuh-install-files.tar wazuh-install-files/wazuh-passwords.txt
```

