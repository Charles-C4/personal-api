# 📌 Personal API – DevOps Stage 1

## 🚀 Project Overview
This is a simple REST API built with **Node.js and Express**, deployed on an **Ubuntu VPS using Nginx as a reverse proxy** and **PM2 for process management**.

The goal of this project is to demonstrate basic DevOps skills including:
- Server provisioning
- Application deployment
- Reverse proxy configuration
- Process management
- Public API exposure

---

## 🌍 Live API Base URL
[http://44.201.5.85](http://44.201.5.85)

---

## ⚙️ Tech Stack
- Node.js
- Express.js
- Ubuntu VPS (AWS EC2)
- Nginx (Reverse Proxy)
- PM2 (Process Manager)

---

## 📡 API Endpoints

### 🔹 GET /
Returns a basic status message confirming the API is running.

**Response:**
```json
{
  "message": "API is running"
}
```
### 🔹 GET /health
Returns the health status of the application.

Response:
```json
{
  "message": "healthy"
}
```
### 🔹 GET /me
Returns developer information.

Response:
```json
{
  "name": "Chukwuleta Charles",
  "email": "chukwuletacharles@gmail.com",
  "github": "https://github.com/charles-c4"
}
```

## 🏗️ Project Architecture 

Client Request → Nginx (Port 80) → Node.js App (Port 3000) → JSON Response 

### 💻 Running Locally 

## 1. Clone the repository 

```bash

git clone https://github.com/charles-c4/personal-api.git
```

```bash
 cd personal-api 
```
## 2. Install dependencies: 

```bash
 npm install 
```
## 3. Start the server: 

```bash
node index.js
```

 **utput**[the server runs on http://localhost:3000](http://localhost:3000)

## 🚀 Deployment Details 

- the application runs on port 3000 internally, 
- Nginx exposes it publicly on port 80
- PM2 ensures the app stays alive after crashes or SSH logout

  
## 🔁 Process Manager (PM2)
### 1. Check running processes
```bash
pm2 status
```
### 2. Start application
```bash
pm2 start index.js --name personal-api
```

### 3. Restart application
```bash
pm2 restart personal-api
```

### 4. Stop application
```bash

pm2 stop personal-api
```


# published by author:

**Name: Chukwuleta Charles,**

 **Github** [https:github.com/charles-c4](https:github.com/charles-c4),

**Email** https://chukwuletacharles@gmail.com](https://chukwuletacharles@gmail.com)
