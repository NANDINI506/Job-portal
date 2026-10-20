# 🚀 Deployment Guide: AI-Powered Job Portal & Resume Builder

This guide provides step-by-step instructions for deploying the FastAPI + AI Job Portal application across different hosting platforms.

---

## 📌 Prerequisites & Resource Recommendations

> [!IMPORTANT]
> **RAM Requirement**: This project loads **`sentence-transformers` (all-MiniLM-L6-v2)** and **spaCy (`en_core_web_sm`)**. 
> - Minimum recommended RAM: **1 GB - 2 GB**
> - On cloud providers with strict 512MB RAM limits, ensure swap space is configured or select a 1GB+ tier to prevent Out-Of-Memory (OOM) errors during startup.

### Required Environment Variables

Before deploying, ensure you have the following secrets ready:

| Variable | Description | Example / Note |
|---|---|---|
| `GEMINI_API_KEY` | Google Gemini AI API key | From [Google AI Studio](https://aistudio.google.com/) |
| `SECRET_KEY` | Secret key for sessions & security | Any random 32+ character string |
| `EMAIL_SENDER` | Gmail address for sending alerts | `your-email@gmail.com` |
| `GMAIL_APP_PASSWORD` | Google 16-character App Password | From Google Account > Security > App Passwords |
| `ADZUNA_APP_ID` | Adzuna Job Search API ID | [Adzuna Developer Portal](https://developer.adzuna.com/) |
| `ADZUNA_APP_KEY` | Adzuna Job Search API Key | [Adzuna Developer Portal](https://developer.adzuna.com/) |
| `DATABASE_URL` | Database Connection String | `sqlite:///./jobs.db` or PostgreSQL URL |
| `ENVIRONMENT` | Environment mode | `production` |
| `DEBUG` | Debug toggle | `false` |

---

## ☁️ Option 1: Render.com (Recommended for Ease)

Render supports Docker deployments directly from your GitHub repository with auto-deploy on `git push`.

### Steps:

1. **Push your code to GitHub**:
   ```bash
   git add .
   git commit -m "Configure deployment"
   git push origin main
   ```

2. **Create Web Service on Render**:
   - Log in to [Render Dashboard](https://dashboard.render.com/).
   - Click **New +** → **Web Service**.
   - Connect your GitHub repository `AI-Job-portal`.

3. **Configure the Service**:
   - **Environment**: `Docker`
   - **Dockerfile Path**: `./dockerfile`
   - **Instance Type**: **Starter** (512MB or 1GB RAM recommended for ML models)
   - **Health Check Path**: `/register` or `/login`

4. **Add Environment Variables**:
   In the Render dashboard under **Environment**:
   - `GEMINI_API_KEY` = `<your-key>`
   - `EMAIL_SENDER` = `<your-email>`
   - `GMAIL_APP_PASSWORD` = `<your-app-password>`
   - `ADZUNA_APP_ID` = `<your-adzuna-id>`
   - `ADZUNA_APP_KEY` = `<your-adzuna-key>`
   - `SECRET_KEY` = `<random-secret-string>`
   - `ENVIRONMENT` = `production`
   - `DEBUG` = `false`

5. **(Optional) Add Persistent Disk**:
   - If using SQLite and storing user resumes locally on Render, add a **Disk**:
     - Name: `portal-storage`
     - Mount Path: `/app/resumes`
     - Size: `1 GB`

6. Click **Create Web Service**. Render builds the Docker container and serves your application with free HTTPS (`https://your-app.onrender.com`).

---

## 🚂 Option 2: Railway.app (Fastest Setup)

Railway automatically detects Dockerfiles and handles ports seamlessly.

### Steps:

1. Go to [Railway.app](https://railway.app/) and sign in.
2. Click **New Project** → **Deploy from GitHub repo**.
3. Select `AI-Job-portal`.
4. Railway will automatically build using the repository `dockerfile`.
5. Go to the service **Variables** tab and add the environment variables listed above.
6. Under **Settings** → **Networking**, click **Generate Domain** to get your public URL.
7. *(Optional)* Add a PostgreSQL database service in Railway and set `DATABASE_URL` in your app variables to Railway's Postgres connection string for multi-instance scaling.

---

## 🖥️ Option 3: VPS Deployment (AWS EC2 / DigitalOcean / Linode / Ubuntu)

For full control, deploy on an Ubuntu Linux server using Docker & Nginx.

### 1. Connect to your VPS:
```bash
ssh user@your-server-ip
```

### 2. Install Docker & Docker Compose:
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y docker.io docker-compose git
sudo systemctl enable --now docker
```

### 3. Clone Repository & Setup Environment:
```bash
git clone https://github.com/your-username/AI-Job-portal.git
cd AI-Job-portal

# Create your .env file
cp env.example .env
nano .env   # Fill in your GEMINI_API_KEY, EMAIL_SENDER, etc.
```

### 4. Deploy with Docker Compose + Nginx:
```bash
# Build and launch containers in background
docker-compose -f docker-compose.prod.yml up -d --build
```

### 5. Verify Status:
```bash
docker-compose -f docker-compose.prod.yml ps
docker-compose -f docker-compose.prod.yml logs -f
```

### 6. Setup SSL / HTTPS with Let's Encrypt:
If you have a domain pointed to your server IP:
```bash
sudo apt install -y certbot python3-certbot-nginx
sudo certbot --nginx -d yourdomain.com -d www.yourdomain.com
```

---

## 🐳 Option 4: Local Production Testing with Docker

To test the production container on your local machine:

```powershell
# 1. Build the image
docker build -t ai-job-portal:latest .

# 2. Run the container
docker run -d -p 8000:8000 --env-file env.example --name job-portal-test ai-job-portal:latest

# 3. Check logs
docker logs -f job-portal-test

# 4. Access in browser
# http://localhost:8000
```

---

## 🔍 Pre-Flight Checklist Before Going Live

- [ ] `GEMINI_API_KEY` is valid and has quota.
- [ ] Gmail App Password (16 characters without spaces) is verified.
- [ ] In `dockerfile`, `$PORT` is dynamically supported (already configured).
- [ ] Database permissions: If using SQLite, verify the directory `/app/data` is writable.
- [ ] File uploads: Ensure `/app/resumes` has persistent storage attached.
