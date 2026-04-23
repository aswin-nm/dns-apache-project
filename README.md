# 🚀 DNS + Apache Web Server Setup (RHEL)

## 📌 Project Overview

This project demonstrates how to set up a complete DNS infrastructure using BIND and host a website using Apache HTTP Server on a RHEL-based system. The DNS server resolves domain names, and the Apache server delivers web content accessible from multiple clients (Linux and Windows).

---

## 🏗️ Architecture

```
Clients (Windows / Ubuntu / Kali)
            ↓
     DNS Server (192.168.1.50)
            ↓
     Apache Web Server
            ↓
  dns1.dns-server.com
```

---

## ⚙️ Technologies Used

* Linux (RHEL, Ubuntu, Kali)
* BIND (DNS Server)
* Apache HTTP Server
* NetworkManager (nmcli)
* Netplan (Ubuntu)
* Windows Networking

---

## ✨ Features

* Forward DNS Zone configuration
* Reverse DNS Zone configuration
* Apache Web Server hosting
* Cross-platform client connectivity
* Manual DNS configuration for clients

---

## 📁 Project Structure

```
dns-apache-project/
│
├── server-config/
│   ├── named.conf
│   ├── dns-server.com.zone
│   └── 192.168.1.rev
│
├── apache/
│   └── index.html
│
├── client-setup/
│   ├── ubuntu-netplan.yaml
│   ├── nmcli-commands.txt
│   └── windows-dns.txt
│
└── screenshots
│
└── README.md
```

---

## 🔧 Server Configuration

### 1. Install Required Packages

```bash
sudo dnf install bind bind-utils httpd -y
```

---

### 2. Configure DNS (BIND)

#### Edit Named Configuration

```bash
sudo nano /etc/named.conf
```

Add:

```conf
zone "dns-server.com" IN {
    type master;
    file "dns-server.com.zone";
};

zone "1.168.192.in-addr.arpa" IN {
    type master;
    file "192.168.1.rev";
};
```

---

### 3. Create Forward Zone File

```bash
sudo nano /var/named/dns-server.com.zone
```

```dns
$TTL 86400
@   IN  SOA dns1.dns-server.com. admin.dns-server.com. (
        2024032001
        3600
        1800
        604800
        86400
)

@       IN  NS      dns1.dns-server.com.
dns1    IN  A       192.168.1.50
www     IN  A       192.168.1.50
```

---

### 4. Create Reverse Zone File

```bash
sudo nano /var/named/192.168.1.rev
```

```dns
$TTL 86400
@   IN  SOA dns1.dns-server.com. admin.dns-server.com. (
        2024032001
        3600
        1800
        604800
        86400
)

@       IN  NS      dns1.dns-server.com.
50      IN  PTR     dns1.dns-server.com.
```

---

### 5. Set Permissions

```bash
sudo chown root:named /var/named/dns-server.com.zone
sudo chown root:named /var/named/192.168.1.rev
```

---

### 6. Start and Enable Services

```bash
sudo systemctl enable --now named
sudo systemctl enable --now httpd
```

---

### 7. Configure Firewall

```bash
sudo firewall-cmd --permanent --add-service=dns
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --reload
```

---

## 🌐 Apache Configuration

### Create Web Page

```bash
sudo nano /var/www/html/index.html
```

```html
<h1>Welcome to Our Website!🚀</h1>
```

---

## 🖥️ Client Configuration

### 🔹 Linux (Ubuntu / Kali)

```bash
nmcli con mod "Wired connection 1" ipv4.dns "192.168.1.50"
nmcli con mod "Wired connection 1" ipv4.ignore-auto-dns yes
nmcli con up "Wired connection 1"
```

---

### 🔹 Ubuntu (Netplan Alternative)

```bash
sudo nano /etc/netplan/00-installer-config.yaml
```

```yaml
network:
  ethernets:
    ens33:
      dhcp4: true
      dhcp6: true
      match:
        macaddress: 00:0c:29:b4:7f:f2
      set-name: ens33
      nameservers:
        addresses:
          - 192.168.1.50
  version: 2
  renderer: NetworkManager
```

Apply:

```bash
sudo netplan apply
```

---

### 🔹 Windows Client

1. Open Network Settings
2. Change Adapter Options
3. Set DNS manually:

   ```
   Preferred DNS: 192.168.1.50
   ```

---

## 🧪 Testing

### DNS Resolution

```bash
dig dns1.dns-server.com
nslookup dns1.dns-server.com
ping dns1.dns-server.com
```

---

### Web Access

Open browser:

```
http://dns1.dns-server.com
```

---

## ✅ Output

* DNS name resolution working successfully
* Website accessible from Windows, Ubuntu, and Kali clients
* Forward and reverse lookup verified

---

## 🧠 What I Learned

* DNS server configuration using BIND
* Forward and reverse zone management
* Apache web hosting setup
* Client-server communication
* Cross-platform networking

---

## 🚀 Future Improvements

* Add Apache Virtual Hosts
* Enable HTTPS (SSL/TLS)
* Automate setup using shell scripts
* Use Ansible for deployment

---

## 📌 Conclusion

This project demonstrates a real-world implementation of DNS and web server integration. It provides hands-on experience in system administration, networking, and service configuration across multiple platforms.

---

