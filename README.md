# 🌐 Apache Web Server Installation and Configuration
Linux Administration Laboratory — Experiment 10

A hands-on Linux administration experiment focused on deploying an Apache HTTP Server, configuring its listening port, managing its system service, and generating a self-signed SSL certificate using OpenSSL.

## 🔎 Experiment Overview

Apache HTTP Server is an open-source web server used to host and deliver web content over HTTP and HTTPS.

This experiment covers the essential stages involved in setting up and managing an Apache web server in an Ubuntu/Debian-based Linux environment.

| Area | Activities |
|---|---|
| 📦 Installation | Updating repositories and installing Apache |
| 🔍 Verification | Checking the installed version and service status |
| ⚙️ Configuration | Modifying the default listening port |
| 🔄 Service Administration | Restarting and monitoring Apache |
| 🔐 Security | Generating a self-signed SSL certificate |

## 🎯 Aim

To install and configure the Apache HTTP Server in Linux, modify its listening port, manage the service using systemctl, and generate a self-signed SSL certificate using OpenSSL.

## 🧩 Web Server Deployment Flow

```text
     UPDATE REPOSITORY
            |
            v
      INSTALL APACHE
            |
            v
    VERIFY INSTALLATION
            |
            v
    MODIFY LISTENING PORT
            |
            v
     RESTART APACHE
            |
            v
     CHECK SERVICE STATUS
            |
            v
    GENERATE SSL CERTIFICATE
            |
            v
     VERIFY CONFIGURATION
```

---

## 📦 Part A — Apache Installation

### 1. Refresh Package Information

**Command**
```bash
sudo apt update
```

**Purpose**

Updates the local package index with the latest information available from configured repositories.

### 2. Install Apache HTTP Server

**Command**
```bash
sudo apt install apache2
```

**Purpose**

Downloads and installs the Apache HTTP Server package and its required dependencies.

**Key Concept**

Apache acts as a web server that receives HTTP requests and delivers website content to clients.

---

## 🔍 Part B — Installation Verification

### 3. Display Apache Version

**Command**
```bash
apache2 -v
```

**Sample Output**
```text
Server version: Apache/2.4.x (Ubuntu)
```

**Purpose**

Displays the installed Apache version and confirms that the Apache executable is available.

### 4. Inspect Apache Service Status

**Command**
```bash
sudo systemctl status apache2
```

**Expected Status**
```text
Active: active (running)
```

**Purpose**

Checks whether the Apache service is currently running.

**Information Available**

- Service activity state
- Main process information
- Process ID (PID)
- Recent service logs

---

## ⚙️ Part C — Custom Port Configuration

### 5. Open Apache Port Configuration

**Command**
```bash
sudo nano /etc/apache2/ports.conf
```

**Purpose**

Opens the Apache port configuration file using the Nano text editor.

Locate the default listening directive:

```text
Listen 80
```

Modify it to:

```text
Listen 8080
```

**Key Concept**

- Port `80` is the standard HTTP port.
- Port `8080` is commonly used as an alternative HTTP port.

Changing the listening directive configures Apache to listen on port 8080 instead of port 80.

**Save and Exit Nano**

- Press `Ctrl + O` to save.
- Press `Enter` to confirm.
- Press `Ctrl + X` to exit.

---

## 🔄 Part D — Applying and Monitoring Configuration

### 6. Restart Apache Service

**Command**
```bash
sudo systemctl restart apache2
```

**Purpose**

Restarts Apache so that the modified port configuration can take effect.

### 7. Verify Apache Operation

**Command**
```bash
sudo systemctl status apache2
```

**Expected Status**
```text
Active: active (running)
```

**Purpose**

Confirms that Apache has successfully started after applying the configuration changes.

---

## 🔐 Part E — SSL Certificate Generation

### 8. Generate a Self-Signed SSL Certificate

**Command**
```bash
sudo openssl req -x509 -nodes -days 365 \
-newkey rsa:2048 \
-keyout /etc/ssl/private/apache.key \
-out /etc/ssl/certs/apache.crt
```

**Purpose**

Uses OpenSSL to generate a self-signed SSL certificate and its corresponding private key.

**Command Breakdown**

| Option | Function |
|---|---|
| `req` | Handles certificate request operations |
| `-x509` | Generates a self-signed X.509 certificate |
| `-nodes` | Creates the private key without encryption using a passphrase |
| `-days 365` | Sets the certificate validity period to 365 days |
| `-newkey rsa:2048` | Generates a new 2048-bit RSA key |
| `-keyout` | Specifies the private key output location |
| `-out` | Specifies the certificate output location |

**Certificate Details**

During execution, OpenSSL requests information such as:

- Country Name
- State or Province
- Locality
- Organization
- Organizational Unit
- Common Name
- Email Address

**Generated Files**

| File | Purpose |
|---|---|
| `/etc/ssl/private/apache.key` | Private key |
| `/etc/ssl/certs/apache.crt` | Self-signed SSL certificate |

**Key Concept**

An SSL/TLS certificate is used to support encrypted communication between a web server and its clients when HTTPS is properly configured.

A self-signed certificate is useful for laboratory demonstrations and testing, but it is not automatically trusted by web browsers.

---

## 🧰 Apache Service Command Reference

| Command | Main Function |
|---|---|
| `sudo systemctl start apache2` | Starts Apache |
| `sudo systemctl stop apache2` | Stops Apache |
| `sudo systemctl restart apache2` | Restarts Apache |
| `sudo systemctl reload apache2` | Reloads configuration |
| `sudo systemctl status apache2` | Displays service status |
| `sudo systemctl enable apache2` | Enables automatic startup at boot |
| `sudo systemctl disable apache2` | Disables automatic startup at boot |

## 📂 Important Apache Configuration Locations

| Path | Purpose |
|---|---|
| `/etc/apache2/apache2.conf` | Main Apache configuration |
| `/etc/apache2/ports.conf` | Listening port configuration |
| `/etc/apache2/sites-available/` | Available virtual host configurations |
| `/var/www/html/` | Default website document root |
| `/var/log/apache2/` | Apache log files |
| `/etc/ssl/private/` | Private key storage |
| `/etc/ssl/certs/` | SSL certificate storage |

## 📊 Experiment at a Glance

| Practical Area | Commands / Files | Skill Developed |
|---|---|---|
| Repository Update | `apt update` | Package information maintenance |
| Apache Installation | `apt install apache2` | Web server deployment |
| Version Verification | `apache2 -v` | Installation verification |
| Service Monitoring | `systemctl status` | Service inspection |
| Port Configuration | `ports.conf` | Network port management |
| Service Restart | `systemctl restart` | Configuration application |
| Certificate Generation | `openssl req` | SSL certificate creation |

## 🧠 Concepts Practiced

- Apache HTTP Server
- Web server installation
- HTTP communication
- Linux package management
- systemd service administration
- Network listening ports
- Apache configuration files
- SSL/TLS certificates
- RSA key generation
- OpenSSL utilities
- Linux server administration

## 💻 Laboratory Environment

| Component | Used For |
|---|---|
| Ubuntu / Debian Linux | Operating system |
| Apache2 | HTTP web server |
| APT | Software installation |
| systemctl | Service management |
| Nano | Configuration file editing |
| OpenSSL | Certificate generation |
| Bash Shell | Command execution |

## 🎓 Learning Outcomes

After completing this experiment, I gained practical experience in:

- Installing Apache HTTP Server on Linux.
- Verifying the installed Apache version.
- Checking web server service status.
- Modifying the default listening port from 80 to 8080.
- Applying configuration changes through service restart.
- Managing Apache using systemctl commands.
- Generating a self-signed SSL certificate using OpenSSL.
- Understanding private keys and digital certificates.
- Identifying important Apache configuration and log directories.

## 🛠️ Practical Applications

The concepts covered in this experiment are useful in:

- Linux web server administration
- Website hosting
- Server configuration
- HTTP and HTTPS communication
- Network administration
- SSL/TLS security fundamentals
- DevOps infrastructure
- Cloud server deployment

## 📝 Quick Revision

```text
apt update              → Refresh package information
apt install apache2     → Install Apache
apache2 -v              → Display Apache version
systemctl status        → Check Apache status
ports.conf              → Configure listening ports
systemctl restart       → Restart Apache
openssl req             → Generate certificate
apache.key              → Private key
apache.crt              → SSL certificate
```

## ⚠️ Important Notes

- Apache must be installed before managing its service.
- Configuration changes should be followed by an appropriate service reload or restart.
- The service may fail to start if the configuration contains errors.
- Changing the listening port does not automatically configure HTTPS.
- Generating an SSL certificate alone does not enable HTTPS. Apache must also be configured with the SSL module and an appropriate HTTPS virtual host.
- A self-signed certificate is suitable for laboratory testing, but public websites generally require certificates trusted by clients.

## ✅ Result

Successfully installed and configured the Apache HTTP Server on an Ubuntu/Linux environment, verified its installation and operational status, modified the listening port to 8080, restarted the service, and generated a self-signed SSL certificate using OpenSSL.

The experiment provided practical knowledge of web server deployment, service management, network port configuration, and basic SSL/TLS certificate generation.

## 🌟 Skills Gained

🌐 Web Server Administration  
📦 Apache Installation  
⚙️ Service Configuration  
🔄 Service Management  
🔌 Network Port Configuration  
🔐 SSL Certificate Generation  
🗝️ RSA Private Key Management  
🐧 Linux Administration

---

### 👩‍💻 Academic Information

**Course:** Linux Administration & Shell Programming Laboratory  
**Experiment:** 10 — Installation and Configuration of Apache Web Server on Linux  
**Program:** B.E. Computer Science and Engineering  
**Institution:** Mepco Schlenk Engineering College

*Deploy web servers. Configure services. Understand secure communication.*
