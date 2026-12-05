# 🛡️ Burp Suite Professional Installation Guide for Kali Linux

A beginner-friendly guide to installing, configuring, and using **Burp Suite Professional** on Kali Linux for web application security testing and ethical hacking.

## 📌 About This Repository

This repository is designed to help cybersecurity students, beginners, and ethical hackers get started with Burp Suite.

Burp Suite is a popular web application security testing tool developed by **PortSwigger**. It allows security researchers to intercept, inspect, modify, and analyze HTTP and HTTPS traffic.

This repository covers installation methods and configuration.

## 🚀 Features

- Step-by-step Burp Suite Professional installation on Kali Linux
- Burp Suite Professional Edition setup
- Browser proxy configuration
- HTTPS interception and CA certificate setup
- Introduction to Burp Proxy, Repeater, Intruder, and Decoder

## 💻 System Requirements

- Operating system: Kali Linux or another supported Linux distribution
- Internet connection for downloading Burp Suite Professional Zip file
- Sufficient available memory and disk space
- A web browser

Refer to PortSwigger's official documentation for current system requirements.

## 📥 Installation Guide

### Step 1: Update Kali Linux

Open your terminal and execute:

```bash
sudo apt update
```

### Step 2: Update Java and Javac

Change your Java and Javac version into 21.0.11

```bash
sudo apt install -y openjdk-21-jdk ca-certificates-java
```

Run the command for changing the version of Java and Javac into the latest version we have downloaded

**Java:**

```bash
sudo update-alternatives --config java
```

**Javac:**

```bash
sudo update-alternatives --config javac
```

### Step 3: Download Burp-Suite Professional

Download the Brup-Suite Professional Zip file from this repository using git clone then extract it and navigate into the folder where you can find the `install.sh` file.

### Step 4: Run the Installation Script

Execute the installation script using the following command:

```bash
./install.sh
```

Wait until the installation process is completed.

### Step 5  : Execute the Burpsuitepro from the loader.jar containing folder 

```bash
./burpsuitepro
```

## 🌐 Configure Burp Suite Proxy

1. Open Burp Suite.
2. Navigate to **Proxy → Intercept**.
3. Click **Open Browser** to use Burp's preconfigured browser.
4. Browse a local test application.
5. Observe HTTP requests inside Burp Suite.

For an external browser, configure it to use Burp's proxy listener, commonly `127.0.0.1:8080`, and install the Burp CA certificate for HTTPS interception.

Official browser configuration instructions:

https://portswigger.net/burp/documentation/desktop/external-browser-config

## 🛠️ Important Burp Suite Tools

| Tool | Purpose |
| --- | --- |
| Proxy | Intercept and inspect HTTP/HTTPS traffic |
| Repeater | Modify and resend HTTP requests |
| Intruder | Automate customized HTTP request testing |
| Decoder | Encode and decode data |
| Comparer | Compare application responses |
| Scanner | Automated vulnerability scanning in Professional |

Some tools and capabilities vary by edition.

## 🧪 Practice Environment

You can learn Burp Suite using intentionally vulnerable applications and authorized training labs.

Recommended platforms:

- PortSwigger Web Security Academy
- TryHackMe
- OWASP Juice Shop
- OWASP WebGoat

Only test systems you own or are explicitly permitted to assess.


## ⚠️ Disclaimer

This repository is intended for cybersecurity education and awareness.

Burp Suite is proprietary software developed and maintained by PortSwigger. All trademarks, copyrights, and intellectual property rights belong to their respective owners.

This repository is an independent project and is not affiliated with, authorized by, or endorsed by PortSwigger.

Unauthorized modification, activation, or redistribution of proprietary software may violate software licensing agreements and applicable copyright laws.

Users are encouraged to obtain Burp Suite through official distribution channels and comply with PortSwigger's licensing terms.

All security testing must be performed on systems that you own or have explicit permission to assess.

Official website: https://portswigger.net/


## 📚 Official Resources

- [PortSwigger Official Website](https://portswigger.net/)
- [Burp Suite Downloads](https://portswigger.net/burp/downloads)
- [Burp Suite Documentation](https://portswigger.net/burp/documentation)
- [Web Security Academy](https://portswigger.net/web-security)

## 🤝 Contributions

Contributions, corrections, screenshots, and beginner-friendly tutorials are welcome.

Please open a GitHub issue or pull request to suggest improvements.

## ⭐ Support This Repository

If this guide helps you learn Burp Suite, consider starring the repository and sharing it with other cybersecurity learners.

**Happy Ethical Hacking! 🔐**
