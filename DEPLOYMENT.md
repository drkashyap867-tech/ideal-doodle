# 🚀 Deployment Guide - Ideal Doodle

This guide will walk you through deploying your Ideal Doodle application to GitHub and Cloudflare Pages.

## 📋 Prerequisites

- ✅ GitHub account
- ✅ Cloudflare account (free tier available)
- ✅ Node.js 18+ installed
- ✅ Git configured locally

## 🔧 Step 1: Prepare Your Local Repository

### 1.1 Check Git Status
```bash
git status
```

### 1.2 Add All Changes
```bash
git add .
```

### 1.3 Commit Changes
```bash
git commit -m "feat: prepare for deployment - add README, .gitignore, and build scripts"
```

### 1.4 Push to GitHub
```bash
git push origin main
```

## 🌐 Step 2: GitHub Repository Setup

### 2.1 Verify Repository
- Go to: https://github.com/drkashyap867-tech/ideal-doodle
- Ensure all files are uploaded
- Check that README.md displays correctly

### 2.2 Repository Settings
1. Go to **Settings** tab
2. Scroll to **Pages** section
3. Note: We'll use Cloudflare Pages instead of GitHub Pages

## ☁️ Step 3: Cloudflare Pages Setup

### 3.1 Access Cloudflare
1. Go to: https://dash.cloudflare.com/
2. Sign in to your account
3. Click **Pages** from the sidebar

### 3.2 Create New Project
1. Click **Create a project**
2. Choose **Connect to Git**
3. Select your GitHub account
4. Select the `ideal-doodle` repository
5. Click **Begin setup**

### 3.3 Configure Build Settings
```
Project name: ideal-doodle
Production branch: main
Framework preset: None (or Vite if available)
Build command: npm run build:frontend
Build output directory: frontend/dist
Root directory: (leave empty)
```

### 3.4 Environment Variables
Add these environment variables in Cloudflare:

**Production:**
```
NODE_ENV=production
VITE_API_URL=https://your-backend-domain.com
```

**Preview:**
```
NODE_ENV=staging
VITE_API_URL=https://your-backend-domain.com
```

### 3.5 Deploy
1. Click **Save and Deploy**
2. Wait for build to complete
3. Note your deployment URL (e.g., `https://ideal-doodle.pages.dev`)

## 🔗 Step 4: Backend Deployment (Optional)

### 4.1 Railway (Recommended for Backend)
1. Go to: https://railway.app/
2. Connect your GitHub account
3. Create new project from `ideal-doodle` repository
4. Set root directory to `backend`
5. Add environment variables:
   ```
   PORT=4000
   FRONTEND_URL=https://your-cloudflare-domain.pages.dev
   GOOGLE_CLIENT_ID=your_google_client_id
   GOOGLE_CLIENT_SECRET=your_google_client_secret
   SESSION_SECRET=your_session_secret
   ```

### 4.2 Update Frontend API URL
After backend deployment, update your Cloudflare environment variables:
```
VITE_API_URL=https://your-railway-backend.railway.app
```

## 🧪 Step 5: Testing Deployment

### 5.1 Frontend Test
1. Visit your Cloudflare Pages URL
2. Test all pages: Dashboard, Colleges, Cutoffs, Analytics, About
3. Test Google Sign-In (if backend is deployed)
4. Test responsive design on mobile

### 5.2 Backend Test (if deployed)
1. Test API endpoints: `/api/colleges`
2. Test authentication: `/api/auth/google`
3. Verify CORS is working

## 🔄 Step 6: Continuous Deployment

### 6.1 Automatic Deployments
- Every push to `main` branch will trigger a new deployment
- Preview deployments are created for pull requests
- You can rollback to previous deployments if needed

### 6.2 Custom Domains (Optional)
1. In Cloudflare Pages, go to **Custom domains**
2. Add your domain (e.g., `idealdoodle.com`)
3. Update DNS records as instructed

## 🚨 Troubleshooting

### Common Issues:

#### Build Fails
- Check build logs in Cloudflare
- Ensure all dependencies are in `package.json`
- Verify Node.js version compatibility

#### 404 Errors on Routes
- Ensure `wrangler.toml` has SPA redirects
- Check that `historyApiFallback: true` is in Vite config

#### API Calls Fail
- Verify `VITE_API_URL` environment variable
- Check CORS configuration in backend
- Ensure backend is accessible from Cloudflare

#### Authentication Issues
- Verify Google OAuth credentials
- Check callback URLs in Google Console
- Ensure session secrets are set

## 📊 Monitoring & Analytics

### 6.1 Cloudflare Analytics
- Built-in analytics in Cloudflare Pages
- Page views, visitors, performance metrics

### 6.2 Performance Monitoring
- Core Web Vitals tracking
- Lighthouse scores
- Real User Monitoring (RUM)

## 🔐 Security Considerations

### 6.1 Environment Variables
- Never commit `.env` files
- Use Cloudflare's environment variable system
- Rotate secrets regularly

### 6.2 CORS Configuration
- Limit allowed origins in production
- Use HTTPS for all communications
- Implement rate limiting if needed

## 📱 Post-Deployment Checklist

- [ ] Frontend loads without errors
- [ ] All pages are accessible
- [ ] Google Sign-In works (if backend deployed)
- [ ] Search and filtering work
- [ ] Responsive design works on mobile
- [ ] Performance is acceptable
- [ ] Analytics are tracking correctly
- [ ] Custom domain works (if configured)

## 🎯 Next Steps

After successful deployment:

1. **Share the URL** with stakeholders
2. **Collect user feedback** and iterate
3. **Monitor performance** and optimize
4. **Continue development** on new features
5. **Set up monitoring** and error tracking

## 📞 Support

If you encounter issues:

1. Check Cloudflare Pages documentation
2. Review build logs for errors
3. Test locally to isolate issues
4. Check GitHub issues for similar problems

---

**🎉 Congratulations! Your Ideal Doodle application is now live on the web!**
