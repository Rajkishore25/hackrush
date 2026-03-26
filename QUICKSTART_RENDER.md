# ⚡ Quick Start - Deploy to Render in 10 Minutes

## 🎯 What You'll Deploy
A fully functional AI-powered fraud detection system that:
- Analyzes job offers, emails, and messages for scams
- Provides risk scores (0-100) and detailed analysis
- Generates PDF forensic reports
- Tracks scan history in a dashboard

---

## 📦 What's Already Configured

Your repository includes:
- ✅ Full-stack TypeScript application (React + Express)
- ✅ PostgreSQL database schema
- ✅ AI integration (Groq API - FREE)
- ✅ PDF report generation
- ✅ User authentication
- ✅ Production build scripts
- ✅ Render deployment files (`Procfile`, `render.yaml`)

---

## 🚀 Deploy in 5 Steps

### Step 1: Get Groq API Key (2 minutes)
1. Go to https://console.groq.com
2. Sign up (free, no credit card)
3. Click "API Keys" → "Create API Key"
4. Copy the key (starts with `gsk_`)

### Step 2: Create Render Account (1 minute)
1. Go to https://render.com/register
2. Sign up with GitHub
3. Authorize Render to access your repositories

### Step 3: Deploy Database (2 minutes)
1. Click "New +" → "PostgreSQL"
2. Name: `jobshield-db`
3. Plan: Free
4. Click "Create Database"
5. **Copy the "Internal Database URL"** (you'll need this)

### Step 4: Deploy Web Service (3 minutes)
1. Click "New +" → "Web Service"
2. Connect repository: `Rajkishore25/hackrush`
3. Configure:
   - **Name**: `jobshield-ai`
   - **Build Command**: `npm install && npm run build`
   - **Start Command**: `npm start`
   - **Plan**: Free

4. Add Environment Variables:
   ```
   DATABASE_URL = <paste Internal Database URL from Step 3>
   GROQ_API_KEY = <paste your Groq key from Step 1>
   SESSION_SECRET = <any random 32+ character string>
   NODE_ENV = production
   PORT = 10000
   ```

5. Click "Create Web Service"

### Step 5: Initialize Database (2 minutes)
1. Wait for deployment to complete (3-5 minutes)
2. Go to your web service → "Shell" tab
3. Run: `npm run db:push`
4. Wait for "✅ Done!"

---

## ✅ You're Live!

Your app is now accessible at:
```
https://jobshield-ai.onrender.com
```
(Replace `jobshield-ai` with your service name)

---

## 🧪 Test It

1. Open your app URL
2. Sign up with any email
3. Try analyzing this sample fraud content:

```
URGENT JOB OFFER!

Congratulations! You've been selected for a Work From Home position 
paying $5,000/week with NO experience needed!

To start immediately, send $300 via wire transfer for training materials.

Contact: jobs@gmail.com

Only 3 spots left - ACT NOW!
```

Expected Result: **HIGH or CRITICAL risk score** with red flags detected

---

## 🎨 What You Get

**Features:**
- AI-powered scam detection
- Risk scoring (Low, Moderate, High, Critical)
- Red flag identification
- Company verification
- Salary plausibility analysis
- PDF report generation
- Scan history dashboard
- User authentication

**Tech Stack:**
- Frontend: React + TypeScript + Tailwind CSS
- Backend: Node.js + Express
- Database: PostgreSQL
- AI: Groq (Llama 3.3 70B) - FREE
- Hosting: Render - FREE

---

## 💡 Tips

**Free Tier Limitations:**
- App spins down after 15 min of inactivity
- First request after spin-down takes 30-60 seconds
- 750 hours/month (enough for 24/7)

**To Keep It Always On:**
- Upgrade to paid plan ($7/month)
- Or use a service like UptimeRobot to ping every 10 minutes

**API Limits:**
- Groq free tier: Rate limited but generous
- Falls back to mock analysis if API fails
- No credit card required

---

## 🔧 Troubleshooting

**Build fails?**
- Check logs in Render dashboard
- Verify all dependencies in package.json

**Can't connect to database?**
- Use "Internal Database URL" not "External"
- Verify DATABASE_URL is set correctly

**AI not working?**
- Check GROQ_API_KEY is valid
- Test at https://console.groq.com
- App will use mock analysis as fallback

**Tables don't exist?**
- Run `npm run db:push` in Shell
- Check database connection

---

## 📚 Full Documentation

For detailed deployment guide, see: [RENDER_DEPLOYMENT.md](./RENDER_DEPLOYMENT.md)

For project overview, see: [README.md](./README.md)

---

## 🆘 Need Help?

1. Check Render logs first
2. Verify all environment variables
3. Test database connection
4. Open GitHub issue with error details

---

## 🎉 Next Steps

- [ ] Test all features
- [ ] Customize branding
- [ ] Add custom domain (optional)
- [ ] Set up monitoring
- [ ] Share with users
- [ ] Monitor Groq API usage

**Congratulations! You've deployed a production AI application! 🚀**
