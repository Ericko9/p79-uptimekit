# 🚀 Panduan Deploy UptimeKit Gratis

Panduan lengkap untuk deploy aplikasi UptimeKit secara gratis menggunakan Railway (Backend) dan Vercel (Frontend).

---

## 📋 Persiapan Awal

### 1. Buat Akun (Gratis)
- **Railway**: https://railway.app (Sign up dengan GitHub)
- **Vercel**: https://vercel.com (Sign up dengan GitHub)

### 2. Push Code ke GitHub
```bash
cd c:\Kuliah\CODING\P79\host\uptimekit
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/USERNAME/uptimekit.git
git push -u origin main
```

---

## 🔧 OPSI 1: Deploy dengan Railway + Vercel (RECOMMENDED)

### A. Deploy Backend ke Railway

#### Langkah 1: Buat Project Baru
1. Login ke https://railway.app
2. Klik **"New Project"**
3. Pilih **"Deploy from GitHub repo"**
4. Pilih repository **uptimekit** Anda
5. Railway akan otomatis detect Node.js

#### Langkah 2: Konfigurasi Backend
1. Setelah project dibuat, klik project Anda
2. Klik tab **"Variables"**
3. Tambahkan environment variables:
   ```
   PORT=3000
   NODE_ENV=production
   FRONTEND_URL=https://your-app.vercel.app
   ```
   (Ganti `your-app.vercel.app` nanti setelah deploy frontend)

#### Langkah 3: Set Root Directory
1. Klik tab **"Settings"**
2. Scroll ke **"Root Directory"**
3. Set ke: `backend`
4. Klik **"Save Changes"**

#### Langkah 4: Deploy
1. Railway akan otomatis deploy
2. Tunggu hingga selesai (2-5 menit)
3. Klik **"Settings"** → **"Generate Domain"**
4. Copy URL backend Anda (contoh: `uptimekit-backend.up.railway.app`)

---

### B. Deploy Frontend ke Vercel

#### Langkah 1: Import Project
1. Login ke https://vercel.com
2. Klik **"Add New..."** → **"Project"**
3. Import repository GitHub **uptimekit**
4. Klik **"Import"**

#### Langkah 2: Konfigurasi Build
1. **Framework Preset**: Vite
2. **Root Directory**: `frontend`
3. **Build Command**: `npm run build`
4. **Output Directory**: `dist`

#### Langkah 3: Environment Variables
1. Klik **"Environment Variables"**
2. Tambahkan:
   ```
   Name: VITE_BACKEND_URL
   Value: https://uptimekit-backend.up.railway.app
   ```
   (Gunakan URL backend dari Railway yang sudah Anda copy)

#### Langkah 4: Deploy
1. Klik **"Deploy"**
2. Tunggu hingga selesai (2-5 menit)
3. Vercel akan memberikan URL (contoh: `uptimekit.vercel.app`)

---

### C. Update Backend CORS

#### Langkah 1: Update Railway Environment
1. Kembali ke Railway dashboard
2. Klik project backend Anda
3. Klik tab **"Variables"**
4. Edit `FRONTEND_URL` dengan URL Vercel Anda:
   ```
   FRONTEND_URL=https://uptimekit.vercel.app
   ```
5. Railway akan otomatis redeploy

---

## 🔧 OPSI 2: Deploy dengan Render + Netlify

### A. Deploy Backend ke Render

#### Langkah 1: Buat Web Service
1. Login ke https://render.com
2. Klik **"New +"** → **"Web Service"**
3. Connect repository GitHub Anda
4. Pilih repository **uptimekit**

#### Langkah 2: Konfigurasi
- **Name**: uptimekit-backend
- **Region**: Singapore (terdekat)
- **Branch**: main
- **Root Directory**: `backend`
- **Runtime**: Node
- **Build Command**: `npm install`
- **Start Command**: `npm start`
- **Instance Type**: Free

#### Langkah 3: Environment Variables
Tambahkan di bagian **"Environment"**:
```
PORT=3000
NODE_ENV=production
FRONTEND_URL=https://your-app.netlify.app
```

#### Langkah 4: Deploy
1. Klik **"Create Web Service"**
2. Tunggu deploy selesai (5-10 menit)
3. Copy URL backend (contoh: `uptimekit-backend.onrender.com`)

---

### B. Deploy Frontend ke Netlify

#### Langkah 1: Import Project
1. Login ke https://netlify.com
2. Klik **"Add new site"** → **"Import an existing project"**
3. Pilih **"Deploy with GitHub"**
4. Pilih repository **uptimekit**

#### Langkah 2: Build Settings
- **Base directory**: `frontend`
- **Build command**: `npm run build`
- **Publish directory**: `frontend/dist`

#### Langkah 3: Environment Variables
1. Klik **"Site settings"** → **"Environment variables"**
2. Klik **"Add a variable"**
3. Tambahkan:
   ```
   Key: VITE_BACKEND_URL
   Value: https://uptimekit-backend.onrender.com
   ```

#### Langkah 4: Deploy
1. Klik **"Deploy site"**
2. Tunggu hingga selesai
3. Copy URL Netlify Anda

#### Langkah 5: Update Backend CORS
1. Kembali ke Render dashboard
2. Update environment variable `FRONTEND_URL` dengan URL Netlify
3. Render akan otomatis redeploy

---

## ✅ Verifikasi Deployment

### Test Backend
```bash
curl https://your-backend-url.up.railway.app/api/monitors
```

### Test Frontend
1. Buka URL frontend di browser
2. Coba tambah monitor baru
3. Pastikan data tersimpan dan monitoring berjalan

---

## 🎯 Tips & Troubleshooting

### ❌ Error: CORS Policy
**Solusi**: Pastikan `FRONTEND_URL` di backend environment variables sudah benar (tanpa trailing slash)

### ❌ Error: Cannot connect to backend
**Solusi**: 
1. Periksa `VITE_BACKEND_URL` di frontend environment variables
2. Pastikan backend sudah running (cek Railway/Render logs)

### ❌ Railway/Render sleep setelah 15 menit
**Solusi**: 
- Railway Free: 500 jam/bulan (cukup untuk 1 project 24/7)
- Render Free: Sleep setelah 15 menit tidak ada traffic
- Gunakan UptimeRobot.com untuk ping backend setiap 5 menit (gratis)

### 📊 Monitoring Limits
- **Railway Free**: 500 jam/bulan, 512MB RAM
- **Render Free**: 750 jam/bulan, sleep setelah inaktif
- **Vercel Free**: Unlimited deployments, 100GB bandwidth/bulan
- **Netlify Free**: Unlimited deployments, 100GB bandwidth/bulan

---

## 🔄 Update Aplikasi

### Auto Deploy (Recommended)
Setiap kali push ke GitHub, Railway/Render dan Vercel/Netlify akan otomatis redeploy.

```bash
git add .
git commit -m "Update feature"
git push
```

### Manual Redeploy
- **Railway**: Klik "Deploy" di dashboard
- **Render**: Klik "Manual Deploy" → "Deploy latest commit"
- **Vercel**: Klik "Redeploy" di dashboard
- **Netlify**: Klik "Trigger deploy"

---

## 🆓 Alternatif Platform Gratis Lainnya

### Backend:
- **Fly.io**: 3 VMs gratis, 256MB RAM
- **Cyclic**: Unlimited apps (serverless)
- **Glitch**: Always-on dengan boost

### Frontend:
- **Cloudflare Pages**: Unlimited bandwidth
- **GitHub Pages**: Untuk static sites
- **Surge.sh**: Simple deployment

---

## 📝 Catatan Penting

1. **Database SQLite**: Railway/Render menggunakan ephemeral storage, data akan hilang saat redeploy. Untuk production, pertimbangkan:
   - Railway PostgreSQL (gratis 1GB)
   - Supabase PostgreSQL (gratis 500MB)
   - PlanetScale MySQL (gratis 5GB)

2. **Custom Domain**: 
   - Vercel/Netlify: Gratis custom domain
   - Railway/Render: Perlu upgrade untuk custom domain

3. **HTTPS**: Semua platform sudah include SSL gratis

---

## 🎉 Selesai!

Aplikasi UptimeKit Anda sekarang sudah live dan bisa diakses dari mana saja!

**Backend**: https://your-backend.up.railway.app
**Frontend**: https://your-app.vercel.app

Selamat! 🚀
