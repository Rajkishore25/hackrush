# 🚀 Render Deployment Guide - JobShield AI

## Complete Step-by-Step Deployment to Render

### Prerequisites
- GitHub account with your repository
- Render account (free at https://render.com)
- Groq API key (free at https://console.groq.com)

---

## 📋 STEP 1: Prepare Your Repository

Your repository is already configured with:
- ✅ `Procfile` - Tells Render how to start the app
- ✅ `render.yaml` - Blueprint for automatic setup
- ✅ Build scripts in `package.json`
- ✅ Production-ready server configuration

---

## 🗄️ STEP 2: Create PostgreSQL Database on Render

1. **Go to Render Dashboard**
   - Visit https://dashboard.render.com
   - Click "New +" button (top right)

2. **Select PostgreSQL**
   - Choose "PostgreSQL"
   - Fill in details:
     - **Name**: `jobshield-db`
     - **Database**: `jobshield`
     - **User**: `jobshield_user` (auto-generated)
     - **Region**: Oregon (US West) or closest to you
     - **Plan**: Free

3. **Create Database**
   - Click "Create Database"
   - Wait 1-2 minutes for provisioning
   - **IMPORTANT**: Copy the "Internal Database URL" (starts with `postgresql://`)
   - Save it for Step 4

---

## 🌐 STEP 3: Create Web Service

1. **Create New Web Service**
   - Click "New +" → "Web Service"

2. **Connect GitHub Repository**
   - Click "Connect account" if not connected
   - Search for: `Rajkishore25/hackrush`
   - Click "Connect"

3. **Configure Service**
   Fill in these settings:

   **Basic Settings:**
   - **Name**: `jobshield-ai` (or your preferred name)
   - **Region**: Same as database (Oregon recommended)
   - **Branch**: `main`
   - **Root Directory**: Leave empty
   - **Environment**: `Node`
   - **Build Command**: 
     ```
     npm install && npm run build
     ```
   - **Start Command**: 
     ```
     npm start
     ```

   **Instance Type:**
   - Select "Free" plan

4. **Click "Advanced"** (don't create yet!)

---

## 🔐 STEP 4: Add Environment Variables

In the "Environment Variables" section, add these:

### Required Variables:

```
DATABASE_URL
```
Value: Paste the Internal Database URL from Step 2

```
GROQ_API_KEY
```
Value: Your Groq API key from https://console.groq.com
(Format: `gsk_...`)

```
SESSION_SECRET
```
Value: Generate a random string (use: `openssl rand -base64 32` or any random 32+ character string)

```
NODE_ENV
```
Value: `production`

```
PORT
```
Value: `10000`

### Optional Variables (if you have OpenAI):

```
AI_INTEGRATIONS_OPENAI_API_KEY
```
Value: Your OpenAI API key (starts with `sk-`)

```
AI_INTEGRATIONS_OPENAI_BASE_URL
```
Value: `https://api.openai.com/v1`

---

## 🎯 STEP 5: Deploy

1. **Review Configuration**
   - Double-check all environment variables
   - Ensure build and start commands are correct

2. **Create Web Service**
   - Click "Create Web Service"
   - Render will start building your app

3. **Monitor Build Process**
   - Watch the logs in real-time
   - Build typically takes 3-5 minutes
   - Look for "Build successful" message

4. **Wait for Deployment**
   - After build, app will start automatically
   - Look for: "Your service is live 🎉"

---

## 🗃️ STEP 6: Initialize Database

After deployment completes:

1. **Open Shell**
   - Go to your web service dashboard
   - Click "Shell" tab (top right)
   - Wait for shell to connect

2. **Run Database Migration**
   ```bash
   npm run db:push
   ```
   - This creates all necessary tables
   - Wait for "✅ Done!" message

3. **Verify Tables Created**
   - Go to your PostgreSQL database dashboard
   - Click "Connect" → "External Connection"
   - Use a tool like pgAdmin or DBeaver to verify tables exist:
     - `users`
     - `scans`
     - `reports`

---

## ✅ STEP 7: Test Your Deployment

1. **Access Your App**
   - Your URL will be: `https://jobshield-ai.onrender.com`
   - (Replace `jobshield-ai` with your service name)

2. **Test Functionality**
   - Open the app in browser
   - Sign up / Log in
   - Create a test scan with sample fraud content
   - Verify risk analysis works
   - Generate a PDF report
   - Check dashboard shows scan history

3. **Sample Test Content**
   ```
   Subject: URGENT - Job Offer - Act Now!
   
   Dear Candidate,
   
   Congratulations! You've been selected for a Remote Data Entry position 
   paying $8,000/week with no experience required!
   
   To secure your position, please send a $500 wire transfer for equipment.
   
   Contact: hiring@gmail.com
   
   Act fast - only 2 positions left!
   ```
   
   Expected: HIGH or CRITICAL risk score

---

## 🔍 Troubleshooting

### Build Fails

**Error: "Module not found"**
- Solution: Check `package.json` has all dependencies
- Run locally: `npm install && npm run build`

**Error: "TypeScript compilation failed"**
- Solution: Check `tsconfig.json` is present
- Run locally: `npm run check`

### Deployment Fails

**Error: "Application failed to respond"**
- Check logs in Render dashboard
- Verify PORT is set to `10000`
- Ensure start command is `npm start`

**Error: "Database connection failed"**
- Verify DATABASE_URL is correct
- Use "Internal Database URL" not "External"
- Check database is in same region

### Runtime Errors

**Error: "GROQ_API_KEY not found"**
- Add GROQ_API_KEY in environment variables
- Get free key: https://console.groq.com
- Restart service after adding

**Error: "Session secret required"**
- Add SESSION_SECRET environment variable
- Generate: `openssl rand -base64 32`
- Restart service

**Error: "Tables don't exist"**
- Run `npm run db:push` in Shell
- Check database connection
- Verify migrations completed

---

## 📊 Monitoring & Logs

### View Logs
1. Go to your web service dashboard
2. Click "Logs" tab
3. Monitor real-time application logs
4. Look for errors or warnings

### Check Metrics
1. Click "Metrics" tab
2. View:
   - CPU usage
   - Memory usage
   - Request count
   - Response times

### Set Up Alerts
1. Go to "Settings" → "Notifications"
2. Add email for deployment failures
3. Enable health check alerts

---

## 🔄 Continuous Deployment

Render automatically deploys when you push to GitHub:

1. **Make Changes Locally**
   ```bash
   git add .
   git commit -m "Update feature"
   git push origin main
   ```

2. **Automatic Deployment**
   - Render detects the push
   - Starts new build automatically
   - Deploys if build succeeds
   - Rolls back if deployment fails

3. **Manual Deploy**
   - Go to service dashboard
   - Click "Manual Deploy" → "Deploy latest commit"

---

## 🎨 Custom Domain (Optional)

1. **Add Custom Domain**
   - Go to Settings → Custom Domain
   - Click "Add Custom Domain"
   - Enter your domain: `jobshield.yourdomain.com`

2. **Update DNS**
   - Add CNAME record in your DNS provider:
     ```
     Type: CNAME
     Name: jobshield
     Value: jobshield-ai.onrender.com
     ```

3. **Verify**
   - Wait for DNS propagation (5-30 minutes)
   - Render will auto-provision SSL certificate
   - Access via your custom domain

---

## 💰 Pricing

**Free Tier Includes:**
- 750 hours/month (enough for 24/7 uptime)
- 512MB RAM
- Shared CPU
- Automatic SSL
- Automatic deploys from GitHub

**Limitations:**
- Spins down after 15 minutes of inactivity
- First request after spin-down takes 30-60 seconds
- No custom domains on free tier (available on paid plans)

**Upgrade to Paid ($7/month):**
- No spin-down
- Faster response times
- Custom domains
- More resources

---

## 🛡️ Security Best Practices

1. **Environment Variables**
   - Never commit `.env` file
   - Use Render's environment variable manager
   - Rotate SESSION_SECRET periodically

2. **API Keys**
   - Keep GROQ_API_KEY private
   - Monitor usage at https://console.groq.com
   - Set up rate limiting if needed

3. **Database**
   - Use Internal Database URL (more secure)
   - Enable connection pooling
   - Regular backups (manual on free tier)

---

## 📈 Performance Optimization

1. **Enable Caching**
   - Add Redis for session storage (optional)
   - Cache AI responses for duplicate content

2. **Database Optimization**
   - Add indexes on frequently queried columns
   - Use connection pooling (already configured)

3. **Monitor Performance**
   - Check response times in Metrics
   - Optimize slow API endpoints
   - Consider upgrading if hitting limits

---

## 🆘 Getting Help

**Render Support:**
- Documentation: https://render.com/docs
- Community: https://community.render.com
- Status: https://status.render.com

**Project Issues:**
- GitHub Issues: https://github.com/Rajkishore25/hackrush/issues
- Check logs first
- Include error messages when reporting

---

## ✨ Post-Deployment Checklist

- [ ] App is accessible at Render URL
- [ ] Database tables created (`npm run db:push`)
- [ ] Can sign up / log in
- [ ] Scan analysis works
- [ ] PDF report generation works
- [ ] Dashboard displays scans
- [ ] No errors in logs
- [ ] Environment variables set correctly
- [ ] GROQ_API_KEY is valid
- [ ] Custom domain configured (optional)

---

## 🎉 Success!

Your JobShield AI app is now live and accessible worldwide!

**Your Live URL**: `https://jobshield-ai.onrender.com`

Share it, test it, and monitor it. Welcome to production! 🚀

