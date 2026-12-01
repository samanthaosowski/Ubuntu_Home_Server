 <h1>Ubuntu Home Server</h1>

<h2>Description</h2>
This project involved repurposing an old laptop into a dedicated Ubuntu Linux home server. The server was configured for remote administration using SSH key-based authentication, with password authentication disabled to strengthen security. Network configuration included establishing a DHCP address reservation to maintain consistent connectivity. Docker engine and Docker compose were installed to support containerized applications, and Uptime Kuma was deployed to monitor SSH service availability.
<br />

<h2>Languages and Utilities Used</h2>

- <b>Bash / Linux CLI</b>
- <b>YAML (Docker Compose configuration) </b>
- <b>Docker Engine (Containerization and application deployment) </b>
- <b>Docker Compose (Container configuration and management) </b>
- <b>OpenSSH (Secure remote server administration) </b>
- <b>Uptime Kuma (Service availability monitoring) </b>


<h2>Environments Used </h2>

- <b> Ubuntu Server 24.04 LTS </b> 
- <b> Windows / PowerShell  </b>

<h2>Objectives</h2>

- <b>Deploy and configure an Ubuntu Linux home server</b>
- <b>Establish secure remote server access using SSH key-based authentication</b>
- <b>Configure network settings to maintain reliable connectivity and consistent IP addressing</b>
- <b>Install and manage Docker containers to support self-hosted applications and services</b>
- <b>Implement service monitoring to track server availability and connectivity </b>

<h2>Project walk-through:</h2>

<ins>_Step 1 Ubuntu Server Installation & Configuration:_</ins>
- <b>Installed Ubuntu Server 24.04 LTS directly onto old laptop, repurposing it as a dedicated Linux home server.</b>
- <b>Configured the server for headless operation, allowing for remote administration.</b>
- <b>Updated system packages using the Advanced Package Tool (APT) to maintain an up-to-date operating system.</b>
- <b>Modified systemd login management settings to prevent the laptop from entering sleep mode when the lid is closed.</b>

<br />

<ins>_Step 2 Secure SSH Configuration:_</ins>
- <b>Installed and configured OpenSSH Server to enable remote administration from a Windows computer using PowerShell.</b>
- <b>Generated an SSH key pair to establish secure public-key authentication.</b>
- <b>Added the public SSH key to the Ubuntu server's authorized keys file and configured appropriate directory and file permissions.</b>
- <b>Configured SSH to disable password-based authentication and keyboard-interactive authentication.</b>
- <b>Verified SSH configuration settings and tested remote connectivity using the server's local IP address.</b>

<br />

<ins>_Step 3 Network Configuration:_</ins>
- <b>Identified the server's assigned IPv4 address and network interface information through the Linux command line.</b>
- <b>Configured DHCP address reservation through the router's administration interface to maintain a consistent local IP address.</b>
- <b>Associated the server's network adapter MAC address with its reserved IP address.</b>
- <b>Rebooted the server and verified that the reserved IP address remained unchanged.</b>

<br />

<ins>_Step 4 Docker Installation & Configuration:_</ins>
- <b>Installed Docker Engine, Docker CLI, containerd, Docker Buildx, and Docker Compose using Docker's official Ubuntu package repository.</b>
- <b>Verified that the Docker service was active and running using systemctl.</b>
- <b>Confirmed Docker functionality by successfully downloading and executing the hello-world test container.</b>

<br />

<ins>_Step 5 Uptime Kuma:_</ins>
- <b>Created a dedicated application directory for Uptime Kuma within the server's Docker directory structure.</b>
- <b>Developed a Docker Compose YAML configuration defining the application image, container name, restart policy, port mapping, and persistent storage.</b>
- <b>Deployed the application using docker compose up -d and verified that the container reported a healthy running status.</b>

<br />

<ins>_Step 6 Service Monitoring & Verification:_</ins>
- <b>Accessed the Uptime Kuma web dashboard from a Windows computer using the Ubuntu server's local IP address.</b>
- <b>Configured a TCP port monitor to check SSH service availability.</b>
- <b>Set up recurring availability checks to determine whether the SSH service was accepting network connections.</b>
- <b>Verified successful monitoring after the SSH monitor displayed an UP status.</b>

<br />
