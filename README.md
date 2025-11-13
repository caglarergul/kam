# 🐺 KAM — Universal Deployment Manager

```markdown
# 🚀 KAM — Universal Deployment Manager  
**Multi-Project | Multi-Language | PM2 + Nginx Automation | Easy Deploy & Redeploy | Static / React / Next.js Support**

KAM is a command-line deployment tool for Linux servers (Ubuntu recommended), allowing you to deploy, redeploy, restart, stop, remove, and monitor multiple projects with simple commands.

Supports:
- Static Websites (HTML/CSS/JS)
- React Apps
- Next.js Apps (SSR & SSG)
- PM2 Process Management
- Nginx Reverse Proxy Automation
- Auto metadata storage (`.kam`)
- Multi-project management
- Global and per-project status
- Language selection (EN / TR)

---

## ✨ Features

### ✔ Multi-project support  
Manage unlimited projects:
```

kam project1 deploy
kam project2 redeploy
kam project3 status

```

### ✔ Multi-language (EN / TR)  
On first run, KAM asks:
```

Select Language / Dil seç:

1. English
2. Türkçe

```

### ✔ Deploy (First-time setup)
- Git clone  
- npm install  
- npm run build  
- PM2 start  
- Nginx config create  
- Auto metadata file  

### ✔ Redeploy (Auto update)
- git pull  
- npm install  
- npm run build  
- PM2 restart  
- Nginx reload  

### ✔ Project actions  
```

kam myapp stop
kam myapp restart
kam myapp remove
kam myapp status

```

### ✔ Global status  
```

kam status

```
Shows:
- All PM2 apps  
- All Nginx configs  
- All project folders  

### ✔ Metadata storage  
Each project stores metadata at:

```

/var/www/<project>/.kam

```

Contents:
```

TYPE="next"
DOMAIN="myapp.com"
PORT="3000"

```

Used for automatic redeploy.

---

## 🛠 Install

Copy the `kam` script into:

```

/usr/local/bin/kam

````

Make executable:

```bash
chmod +x /usr/local/bin/kam
````

---

## 🚀 Usage

### **Deploy**

```bash
kam <project> deploy
```

KAM will ask:

* project type (static/react/next)
* git repo
* domain
* port

### **Redeploy**

```bash
kam <project> redeploy
```

### **Status (single project)**

```bash
kam <project> status
```

### **Status (all projects)**

```bash
kam status
```

### **Stop**

```bash
kam <project> stop
```

### **Restart**

```bash
kam <project> restart
```

### **Remove**

```bash
kam <project> remove
```

Options:

* Delete PM2 process
* Delete Nginx config
* Optional project folder deletion

---

## 📁 Directory Structure

```
/var/www/<project>          → Project folder  
/var/www/<project>/.kam     → Metadata file  
/etc/nginx/sites-available  → Nginx configs  
/etc/nginx/sites-enabled    → Active sites  
```

---

## 🔒 Requirements

* Ubuntu 20+ recommended
* PM2 installed
* Nginx installed
* Node.js 16+
* Git installed

---

## 🌍 Roadmap

* SSL automation (`kam ssl <project>`)
* Project logs viewer (`kam logs <project>`)
* Rollback system
* HTTP health check
* CI/CD Webhook connector

---

## ❤️ Author

Built for VPS developers who want reliable and clean deployments without complex CI/CD tools.

---

# 🇹🇷 Türkçe Açıklama

**KAM**, VPS üzerinde birden fazla projeyi kolayca yönetmek için geliştirilmiş bir deploy aracıdır.

### Destekler:

* Statik siteler (HTML/CSS/JS)
* React projeleri
* Next.js projeleri
* PM2 yönetimi
* Nginx otomatik ayarlama
* Metadata dosyası
* Çoklu dil (EN / TR)
* Sınırsız proje desteği

---

## 🔧 Kullanım

### Deploy:

```bash
kam <proje> deploy
```

### Redeploy:

```bash
kam <proje> redeploy
```

### Durum (tek proje):

```bash
kam <proje> status
```

### Durum (tüm projeler):

```bash
kam status
```

### Durdur:

```bash
kam <proje> stop
```

### Restart:

```bash
kam <proje> restart
```

### Kaldır:

```bash
kam <proje> remove
```

---

## 📌 Gereksinimler

* Node.js
* PM2
* Nginx
* Git
* Ubuntu

---

## 📜 Lisans

MIT

