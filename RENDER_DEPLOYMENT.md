# 🚀 Free Backend Deployment on Render

This guide will help you deploy your Ideal Doodle backend to Render for **FREE**!

## 🌐 **Step 1: Go to Render**

1. Visit: https://render.com/
2. Click **"Sign Up"** (use GitHub for easy setup)
3. Complete the signup process

## 🔗 **Step 2: Connect Your Repository**

1. Click **"New +"** button
2. Select **"Web Service"**
3. Connect your GitHub account
4. Select the `ideal-doodle` repository
5. Set **Root Directory** to: `backend`

## ⚙️ **Step 3: Configure Your Service**

### **Basic Settings:**
- **Name:** `ideal-doodle-backend`
- **Environment:** `Node`
- **Region:** Choose closest to your users
- **Branch:** `main`

### **Build & Deploy:**
- **Build Command:** `npm install`
- **Start Command:** `npm start`

## 🔐 **Step 4: Set Environment Variables**

Click **"Environment"** tab and add these variables:

### **Required Variables:**
```
NODE_ENV=production
PORT=10000
FRONTEND_URL=https://8681b2a1.ideal-doodle.pages.dev
```

### **Google OAuth Variables (set these manually):**
```
GOOGLE_CLIENT_ID=your_google_client_id_here
GOOGLE_CLIENT_SECRET=your_google_client_secret_here
SESSION_SECRET=your_random_session_secret_here
```

## 🚀 **Step 5: Deploy**

1. Click **"Create Web Service"**
2. Wait for build to complete (2-3 minutes)
3. Your backend will be live at: `https://your-app-name.onrender.com`

## 🔄 **Step 6: Update Frontend**

After successful deployment, update your Cloudflare Pages environment variable:

1. Go to Cloudflare Pages dashboard
2. Select your `ideal-doodle` project
3. Go to **Settings** → **Environment variables**
4. Update `VITE_API_URL` to your Render backend URL

## 🧪 **Step 7: Test Everything**

1. **Test Backend:** Visit your Render URL + `/api/colleges`
2. **Test Frontend:** Visit your Cloudflare Pages URL
3. **Test Colleges Page:** Should now load college data
4. **Test Google Sign-In:** Should work with backend

## 💰 **Cost: FREE!**

- **Free Tier:** 750 hours/month
- **Auto-sleep:** After 15 minutes of inactivity
- **Wake up:** Automatically when someone visits
- **No credit card required**

## 🚨 **Important Notes:**

1. **First request** after sleep takes 10-15 seconds
2. **Subsequent requests** are fast
3. **Database:** SQLite files are stored locally (will reset on redeploy)
4. **For production:** Consider migrating to PostgreSQL (Render supports it)

## 🎯 **Expected Result:**

- ✅ Backend API working
- ✅ Colleges page loading data
- ✅ Google Sign-In functional
- ✅ All API endpoints accessible
- ✅ Frontend-backend communication working

---

**🎉 Your backend will be completely free and functional!**
