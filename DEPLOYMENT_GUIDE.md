# Deploy Cloud Computing Flashcards to Google Cloud App Engine (FREE)

## 📋 Prerequisites
1. Google Cloud account (free tier: https://cloud.google.com/free)
2. Node.js installed (https://nodejs.org/)
3. Google Cloud SDK installed (https://cloud.google.com/sdk/docs/install)

---

## 🚀 Step-by-Step Deployment Guide

### Step 1: Setup Google Cloud Project
```bash
# Login to Google Cloud
gcloud auth login

# Create a new project (replace 'my-flashcards-app' with your project ID)
gcloud projects create my-flashcards-app --name="Cloud Flashcards"

# Set the project as active
gcloud config set project my-flashcards-app

# Enable App Engine (choose a region when prompted - us-central is usually free tier)
gcloud app create
```

### Step 2: Prepare Your App Locally
```bash
# Navigate to your project folder
cd /path/to/your/flashcards/folder

# Install dependencies
npm install

# Build the production version
npm run build
```

This creates a `build/` folder with optimized production files.

### Step 3: Deploy to Google App Engine
```bash
# Deploy the app (this uploads your build folder)
gcloud app deploy

# When prompted, type 'Y' to continue
```

The deployment takes 2-5 minutes. Once done, you'll get a URL like:
`https://my-flashcards-app.uc.r.appspot.com`

### Step 4: View Your Live App
```bash
# Open the app in your browser
gcloud app browse
```

---

## 💰 Cost Breakdown (FREE TIER)

Google App Engine FREE tier includes:
- **28 instance hours per day** (enough for low-traffic sites)
- **1 GB storage**
- **1 GB outbound data per day**

Your flashcard app is a static site and will **stay within free tier** unless you get massive traffic.

---

## 🔄 How to Update Your App

When you make changes:

```bash
# 1. Make your code changes
# 2. Rebuild
npm run build

# 3. Redeploy
gcloud app deploy
```

---

## 📁 Project Structure

```
your-project/
├── src/
│   ├── index.js                      # Entry point
│   └── CloudComputingFlashcards.jsx  # Main component
├── public/
│   └── index.html                    # HTML template
├── build/                             # Generated after 'npm run build' (DO NOT EDIT)
├── package.json                       # Dependencies
├── app.yaml                           # App Engine config
└── .gcloudignore                      # Files to exclude from deployment
```

---

## 🛠️ Troubleshooting

### Issue: "App Engine application does not exist"
**Solution:** Run `gcloud app create` to initialize App Engine in your project.

### Issue: "Billing must be enabled"
**Solution:** 
1. Go to https://console.cloud.google.com/billing
2. Link a billing account (you won't be charged on free tier)

### Issue: Build fails
**Solution:**
```bash
# Delete node_modules and reinstall
rm -rf node_modules package-lock.json
npm install
npm run build
```

### Issue: Want to use a custom domain?
1. Go to App Engine → Settings → Custom domains
2. Follow the wizard to add your domain
3. Update DNS records as instructed

---

## 🎯 Alternative: Deploy to Netlify or Vercel (Even Easier!)

If you want an even simpler option:

### Netlify (Recommended for beginners)
1. Go to https://www.netlify.com/
2. Sign up with GitHub
3. Drag & drop your `build` folder
4. Done! You get a free URL like `https://your-app.netlify.app`

### Vercel
1. Go to https://vercel.com/
2. Install Vercel CLI: `npm i -g vercel`
3. Run: `vercel` in your project folder
4. Follow prompts

---

## 📊 Monitoring Your App

View logs and metrics:
```bash
# View recent logs
gcloud app logs tail -s default

# Open Cloud Console
gcloud app open-console
```

---

## 🗑️ How to Delete/Stop the App

```bash
# Disable the app (stops serving but keeps project)
gcloud app versions stop [VERSION_ID]

# Delete the entire project
gcloud projects delete my-flashcards-app
```

---

## ✅ Final Checklist

- [ ] Google Cloud account created
- [ ] Billing enabled (required even for free tier)
- [ ] gcloud CLI installed and logged in
- [ ] Project created: `gcloud projects create`
- [ ] App Engine enabled: `gcloud app create`
- [ ] Dependencies installed: `npm install`
- [ ] Build created: `npm run build`
- [ ] App deployed: `gcloud app deploy`
- [ ] App tested: `gcloud app browse`

---

**Your app should now be live! 🎉**

Share your URL with friends or add it to your resume as a portfolio project.
