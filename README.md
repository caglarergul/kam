# 🐺 KAM — Universal Deployment Manager

## 🚀 Overview
KAM is a universal deployment manager designed for VPS environments. It allows you to deploy, redeploy, restart, stop, remove, and monitor multiple web projects easily through a clean command-line interface.

Supports:
- Static Websites (HTML/CSS/JS)
- React Apps
- Next.js Apps (SSR / SSG)
- PM2 Process Management
- Automatic Nginx Configuration
- Auto metadata storage (`.kam`)
- Multi-project management
- Global + per-project status
- Multi-language support (EN / TR)

---

## ✨ Features

### ✔ Multi-project support  
Manage unlimited apps:
```
kam project1 deploy
kam project2 redeploy
kam project3 status
```

### ✔ Multi-language (English / Türkçe)
On first run:
```
Select Language / Dil seç:
1) English
2) Türkçe
```

### ✔ Deploy (First-time setup)
- Git clone  
- npm install  
- npm run build  
- PM2 start  
- Nginx config generation  
- Metadata file creation  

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
- PM2 processes  
- Nginx configs  
- Project folders  

### ✔ Metadata (.kam)
Location:
```
/var/www/<project>/.kam
```

Example:
```
TYPE="next"
DOMAIN="myapp.com"
PORT="3000"
```

Used during redeploy.

---

## 🛠 Install

Place the `kam` script into:

```
/usr/local/bin/kam
```

Make it executable:

```bash
sudo chmod +x /usr/local/bin/kam
```

---

## 🚀 Usage

### Deploy
```bash
kam <project> deploy
```

### Redeploy
```bash
kam <project> redeploy
```

### Status (Single Project)
```bash
kam <project> status
```

### Status (All Projects)
```bash
kam status
```

### Stop
```bash
kam <project> stop
```

### Restart
```bash
kam <project> restart
```

### Remove
```bash
kam <project> remove
```

---

## 📁 Directory Structure

```
/var/www/<project>          → Project folder  
/var/www/<project>/.kam     → Metadata file  
/etc/nginx/sites-available  → Nginx configs  
/etc/nginx/sites-enabled    → Active configs  
```

---

## 🔒 Requirements
- Ubuntu 20+
- PM2
- Nginx
- Node.js 16+
- Git

---

## 🌍 Roadmap
- SSL automation (`kam ssl <project>`)
- Logs viewer (`kam logs <project>`)
- Rollback system
- HTTP health checks
- GitHub Webhook CI/CD

---

## ❤️ Author: Caglar Ergul
Developed for VPS users who want fast, reliable deployments without complex pipelines.

---

# 🇹🇷 Türkçe Açıklama

KAM, VPS üzerinde birden fazla projeyi kolayca yönetmek için geliştirilmiş bir komut satırı deployment aracıdır.

### Destekler:
- Statik Siteler
- React Projeleri
- Next.js Projeleri
- PM2 Yönetimi
- Nginx Otomatik Ayarlama
- Metadata Dosyası (.kam)
- Çoklu Dil Desteği (EN / TR)
- Sınırsız Proje Yönetimi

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

## 📜 Lisans
MIT
