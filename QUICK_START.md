# ⚡ Quick Start - Deploy UptimeKit dalam 10 Menit

## 🎯 Cara Tercepat (Railway + Vercel)

### 1️⃣ Persiapan (2 menit)
```bash
# Push ke GitHub
cd c:\Kuliah\CODING\P79\host\uptimekit
git init
git add .
git commit -m "Ready to deploy"
git remote add origin https://github.com/USERNAME/uptimekit.git
git push -u origin main
```

### 2️⃣ Deploy Backend - Railway (3 menit)
1. Buka https://railway.app → Login dengan GitHub
2. **New Project** → **Deploy from GitHub repo** → Pilih `uptimekit`
3. Klik project → **Settings** → **Root Directory** = `backend`
4. **Variables** → Tambahkan:
   - `PORT` = `3000`
   - `NODE_ENV` = `production`
   - `FRONTEND_URL` = `https://temp.com` (update nanti)
5. **Settings** → **Generate Domain** → Copy URL

### 3️⃣ Deploy Frontend - Vercel (3 menit)
1. Buka https://vercel.com → Login dengan GitHub
2. **Add New** → **Project** → Import `uptimekit`
3. **Root Directory** = `frontend`
4. **Environment Variables**:
   - `VITE_BACKEND_URL` = `https://[URL-RAILWAY-ANDA]`
5. **Deploy** → Copy URL Vercel

### 4️⃣ Update CORS (2 menit)
1. Kembali ke Railway → **Variables**
2. Edit `FRONTEND_URL` = `https://[URL-VERCEL-ANDA]`
3. Tunggu redeploy otomatis

### ✅ SELESAI!
Buka URL Vercel Anda dan mulai monitoring! 🎉

---

## 📌 Troubleshooting Cepat

**Backend tidak bisa diakses?**
→ Cek Railway logs, pastikan build success

**Frontend tidak connect?**
→ Periksa `VITE_BACKEND_URL` di Vercel environment variables

**CORS error?**
→ Update `FRONTEND_URL` di Railway dengan URL Vercel yang benar

---

Lihat `DEPLOYMENT_GUIDE.md` untuk panduan lengkap dan alternatif platform.
