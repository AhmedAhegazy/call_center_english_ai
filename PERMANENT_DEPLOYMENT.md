# Permanent Production Deployment Guide

## Overview

This guide walks you through deploying the Call Center English AI Platform to a permanent production server using Render (recommended) or Railway.

---

## Option 1: Deploy to Render (Recommended)

Render is a modern cloud platform perfect for full-stack applications. It offers:
- Free tier with generous limits
- Automatic HTTPS/SSL
- PostgreSQL database included
- Easy deployment from GitHub or ZIP upload
- Automatic scaling

### Prerequisites

1. A Render account (free signup at https://render.com)
2. The deployment ZIP file
3. PostgreSQL database URL (Render provides this)
4. OpenAI API key (optional, for AI features)

### Step-by-Step Deployment

#### 1. Create Render Account

1. Go to https://render.com
2. Click "Sign Up"
3. Choose GitHub or Email signup
4. Verify your email

#### 2. Create Web Service

1. Click "New +" in the dashboard
2. Select "Web Service"
3. Choose deployment method:
   - **Option A:** Connect GitHub repository
   - **Option B:** Upload ZIP file directly

#### 3. Configure Service

**Service Name:** `call-center-english-ai`

**Environment:** `Node`

**Build Command:**
```bash
pnpm install && pnpm build
```

**Start Command:**
```bash
node --loader tsx/esm server/index.ts
```

#### 4. Set Environment Variables

In the "Environment" section, add:

```
DATABASE_URL=postgresql://[user]:[password]@[host]:[port]/[database]
JWT_SECRET=your-super-secret-key-change-this
OPENAI_API_KEY=sk-your-openai-api-key
NODE_ENV=production
VITE_API_URL=https://your-render-url.onrender.com
```

#### 5. Configure Database

1. Click "Create PostgreSQL"
2. Render will create a free PostgreSQL instance
3. Copy the connection string to `DATABASE_URL`

#### 6. Deploy

1. Click "Create Web Service"
2. Render will automatically:
   - Build your application
   - Run migrations
   - Start the server
   - Assign a public URL

3. Wait 5-10 minutes for deployment
4. Your app will be live at: `https://[service-name].onrender.com`

---

## Option 2: Deploy to Railway

Railway is another excellent option with similar features.

### Steps

1. Go to https://railway.app
2. Sign up with GitHub
3. Create new project
4. Add PostgreSQL plugin
5. Add Node.js service
6. Connect your repository or upload ZIP
7. Set environment variables
8. Deploy

---

## Option 3: Deploy to Heroku

Heroku requires a credit card but is very straightforward.

### Prerequisites

1. Heroku account
2. Heroku CLI installed
3. Git repository

### Steps

```bash
# Login to Heroku
heroku login

# Create app
heroku create call-center-english-ai

# Add PostgreSQL
heroku addons:create heroku-postgresql:hobby-dev

# Set environment variables
heroku config:set JWT_SECRET=your-secret-key
heroku config:set OPENAI_API_KEY=sk-your-key

# Deploy
git push heroku main
```

---

## Post-Deployment Setup

### 1. Run Database Migrations

After deployment, run:

```bash
# Via Render dashboard shell or SSH
pnpm db:push
```

### 2. Seed Initial Data

```bash
node seed-db.ts
```

This populates:
- 9 lessons for Module 1, Week 1
- 8 realistic call center scenarios
- Sample quizzes

### 3. Verify Deployment

1. Open your live URL
2. Create a test account
3. Log in
4. Verify all pages load
5. Test speaking practice (if backend is running)

---

## Environment Variables Explained

| Variable | Purpose | Example |
|----------|---------|---------|
| `DATABASE_URL` | PostgreSQL connection | `postgresql://user:pass@host/db` |
| `JWT_SECRET` | Session encryption key | `abc123xyz789` |
| `OPENAI_API_KEY` | OpenAI API access | `sk-...` |
| `NODE_ENV` | Environment mode | `production` |
| `VITE_API_URL` | Frontend API endpoint | `https://your-domain.com` |

---

## Custom Domain (Optional)

### Add Custom Domain to Render

1. In Render dashboard, go to your service
2. Click "Settings"
3. Scroll to "Custom Domains"
4. Add your domain (e.g., `english-ai.com`)
5. Update DNS records:
   - CNAME: `your-service.onrender.com`
6. Wait for SSL certificate (auto-generated)

### Add Custom Domain to Railway

1. In Railway dashboard, go to your project
2. Click "Settings"
3. Add custom domain
4. Update DNS records
5. Railway handles SSL automatically

---

## Monitoring & Maintenance

### Check Logs

**Render:**
- Dashboard → Logs tab
- Real-time error monitoring

**Railway:**
- Dashboard → Logs
- Historical log viewing

### Restart Service

**Render:**
- Dashboard → Manual Restart button

**Railway:**
- Dashboard → Redeploy button

### Database Backups

**Render:**
- Automatic daily backups
- 7-day retention

**Railway:**
- Automatic backups
- Manual backup option

---

## Troubleshooting

### Application won't start

Check logs for:
- Missing environment variables
- Database connection errors
- Port binding issues

### Database connection fails

Verify:
- DATABASE_URL is correct
- PostgreSQL is running
- Network access is allowed

### Frontend shows 404

Ensure:
- Build completed successfully
- dist/ folder exists
- VITE_API_URL is correct

### AI features not working

Check:
- OPENAI_API_KEY is set
- API key is valid
- Rate limits not exceeded

---

## Scaling & Performance

### As Your User Base Grows

1. **Upgrade database:** Render offers paid PostgreSQL tiers
2. **Upgrade compute:** Move from free to paid dyno
3. **Add caching:** Implement Redis for sessions
4. **CDN:** Add CloudFlare for static assets
5. **Load balancing:** Render handles this automatically

### Performance Optimization

1. Enable gzip compression (done by default)
2. Optimize database queries
3. Cache API responses
4. Use CDN for images
5. Monitor response times

---

## Security Checklist

- [ ] Change JWT_SECRET to a strong random value
- [ ] Use HTTPS (automatic on Render/Railway)
- [ ] Enable database SSL connections
- [ ] Set up firewall rules
- [ ] Regular security updates
- [ ] Monitor for suspicious activity
- [ ] Backup database regularly
- [ ] Use strong passwords

---

## Cost Estimation

### Render (Recommended)

| Component | Free Tier | Paid |
|-----------|-----------|------|
| Web Service | $0 (limited) | $7+/month |
| PostgreSQL | $0 (limited) | $15+/month |
| **Total** | **Free** | **$22+/month** |

### Railway

| Component | Free Tier | Paid |
|-----------|-----------|------|
| Compute | $5 credit/month | Pay as you go |
| PostgreSQL | Included | Included |
| **Total** | **Free** | **Variable** |

### Heroku

| Component | Free | Paid |
|-----------|------|------|
| Dyno | Discontinued | $7+/month |
| PostgreSQL | Discontinued | $9+/month |
| **Total** | **N/A** | **$16+/month** |

---

## Support & Resources

- **Render Docs:** https://render.com/docs
- **Railway Docs:** https://docs.railway.app
- **Heroku Docs:** https://devcenter.heroku.com
- **PostgreSQL Docs:** https://www.postgresql.org/docs

---

## Next Steps

1. Choose deployment platform (Render recommended)
2. Create account
3. Follow deployment steps
4. Set environment variables
5. Deploy
6. Test application
7. Share with students!

---

**Your application is ready for permanent deployment!** 🚀
