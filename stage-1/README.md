# 🚀 HNG Stage 1 - Personal API

## 📌 Overview
This project is a simple REST API built as part of the HNG DevOps Stage 1 task.  
It demonstrates how to provision a cloud server, build an API, and deploy it using Nginx as a reverse proxy.

---

## 🌐 Live URL

http://3.87.235.111
*for demo purpose*


---

## ⚙️ Tech Stack
- Node.js
- Express.js
- Nginx (Reverse Proxy)
- PM2 (Process Manager)
- Ubuntu 22.04
- AWS EC2

---

## ☁️ Cloud Setup (EC2 Instance)

### 🔹 Step 1: Create EC2 Instance
- Logged into AWS Console  
- Navigated to **EC2 → Launch Instance**  
- Selected:
  - Ubuntu Server 22.04 LTS  
  - t2.micro instance  
- Created key pair (`.pem`)  
- Configured Security Group:
  - Port 22 (SSH)
  - Port 80 (HTTP)
  - Port 443 (HTTPS)

---

### 🔹 Step 2: Connect to Server

```bash
chmod 400 your-key.pem
ssh -i your-key.pem ubuntu@<PUBLIC_IP>
```
### 🔹 Step 3: Update Server
```
sudo apt update && sudo apt upgrade -y
```

## 🛠️ Application Setup
### 🔹 Step 4: Install Node.js
```
sudo apt install nodejs npm -y
```

### 🔹 Step 5: Create Project
```
mkdir hng-stage1-api
cd hng-stage1-api
npm init -y
npm install express
```

### 🔹 Step 6: Create API

##### Create a file named index.js:
```
const express = require('express');
const app = express();

const PORT = 3000;

// Root endpoint
app.get('/', (req, res) => {
  res.status(200).json({ message: "API is running" });
});

// Health endpoint
app.get('/health', (req, res) => {
  res.status(200).json({ message: "healthy" });
});

// Personal endpoint
app.get('/me', (req, res) => {
  res.status(200).json({
    name: "Your Full Name",
    email: "you@example.com",
    github: "https://github.com/yourusername"
  });
});

app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
```

### 🔹 Step 7: Run Application
```
node index.js
```
Test locally:

curl http://localhost:3000/
curl http://localhost:3000/health
curl http://localhost:3000/me

## 🔄 Process Management (PM2)

### 🔹 Step 8: Install and Start PM2
```
sudo npm install -g pm2
pm2 start index.js --name hng-api
pm2 save
pm2 startup
```

## 🌐 Nginx Reverse Proxy Setup
### 🔹 Step 9: Install Nginx
```
sudo apt install nginx -y
```


### 🔹 Step 10: Configure Nginx
```
sudo nano /etc/nginx/sites-available/default
```


Replace the configuration with:
```
server {
    listen 80;
    server_name _;

    location / {
        proxy_pass http://localhost:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

### 🔹 Step 11: Restart Nginx
```
sudo nginx -t
sudo systemctl restart nginx
```

#### 📡 API Endpoints
🔹 **GET /**
{
  "message": "API is running"
}
🔹 **GET /health**
{
  "message": "healthy"
}
🔹 **GET /me**
{
  "name": "Samkeliso Dube",
  "email": "lainnecoatzee@gmail.com",
  "github": "https://github.com/Samkeliso-Dube"
}

### ✅ Deployment Summary
API runs on port 3000 (private)
Nginx proxies traffic from port 80 (public)
PM2 ensures the application runs continuously
API is publicly accessible via server IP
🧪 Testing

Test using browser or curl:

curl http://<YOUR_PUBLIC_IP>/
curl http://<YOUR_PUBLIC_IP>/health
curl http://<YOUR_PUBLIC_IP>/me


👤 Author
Samkeliso Dube
📧 lainnecoatzee@gmail.com
🔗 https://github.com/Samkeliso-Dube
