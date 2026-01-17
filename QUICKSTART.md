# 🚀 Quick Start - Deploy in 5 Minutes

Get DEEPR Dot live on Vercel in under 5 minutes.

## ⚡ Fastest Path to Deployment

### Step 1: Push to GitHub (2 minutes)

```bash
# Navigate to project
cd deepr-dot

# Initialize git (if not already)
git init

# Stage all files
git add .

# Commit
git commit -m "Initial commit: DEEPR Dot landing page"

# Create repo on GitHub, then:
git remote add origin https://github.com/YOUR_USERNAME/deepr-dot.git
git branch -M main
git push -u origin main
```

### Step 2: Deploy to Vercel (2 minutes)

**Option A: Via Dashboard (Easiest)**
1. Go to [vercel.com/new](https://vercel.com/new)
2. Click "Import Git Repository"
3. Select your `deepr-dot` repo
4. Click "Deploy" (no configuration needed!)
5. Done! 🎉

**Option B: Via CLI**
```bash
# Install Vercel CLI
npm i -g vercel

# Login
vercel login

# Deploy
vercel --prod
```

### Step 3: Verify (1 minute)

✅ Visit your deployment URL
✅ Test animations and hover effects
✅ Check mobile responsiveness
✅ Done!

## 🎯 What You Get

Your site is now:
- ✅ Live on the internet
- ✅ HTTPS enabled (automatic SSL)
- ✅ Global CDN (fast everywhere)
- ✅ Auto-deploys on every Git push
- ✅ Preview deployments for PRs
- ✅ Performance optimized

## 🔗 URLs You'll Receive

- **Production**: `https://deepr-dot.vercel.app`
- **Custom Domain**: (add in Vercel dashboard)
- **Preview URLs**: Unique URL for each PR

## 🎨 Customize Before Deploying (Optional)

### 1. Update Email (30 seconds)
```html
<!-- Line ~267 in index.html -->
<a href="mailto:YOUR_EMAIL@example.com">Get in touch</a>
```

### 2. Change Animated Words (1 minute)
```javascript
// Line ~170 in index.html
const words = [
  'your word 1',
  'your word 2',
  'your word 3',
  // ...
];
```

### 3. Update Card Content (2 minutes)
```html
<!-- Lines ~310-380 in index.html -->
<h3 class="card-title">Your Feature</h3>
<p class="card-description">Your description</p>
```

## 📱 Test Locally First (Optional)

```bash
# Start local server
python3 -m http.server 8000

# Open browser
open http://localhost:8000

# Test:
# ✅ Animations work
# ✅ Cards reveal on hover
# ✅ Text cycles through words
# ✅ Scroll animation smooth
# ✅ Mobile responsive
```

## 🔄 Update & Redeploy

```bash
# Make changes to index.html
# ...

# Commit and push
git add .
git commit -m "Update content"
git push

# Vercel auto-deploys!
# Check deployment status at vercel.com
```

## 🌐 Add Custom Domain

1. Buy domain (Namecheap, Google Domains, etc.)
2. In Vercel dashboard: Settings → Domains
3. Add domain: `yourdomain.com`
4. Update DNS (Vercel provides instructions)
5. Wait 24-48 hours for DNS propagation
6. Done! Site live at your domain

## 📊 Monitor Performance

```bash
# Run Lighthouse audit
# Chrome DevTools → Lighthouse → Generate Report

# Expected scores:
# Performance: 95+
# Accessibility: 95+
# Best Practices: 100
# SEO: 100
```

## 🐛 Troubleshooting

### "Repository not found"
- Verify you pushed to GitHub
- Check repository URL is correct
- Ensure repo is public (or grant Vercel access)

### "Deployment failed"
- Check Vercel deployment logs
- Verify `index.html` exists in root
- Ensure `vercel.json` is valid JSON

### "Site looks broken"
- Clear browser cache (Cmd+Shift+R)
- Check browser console for errors
- Test in incognito mode
- Verify all files were pushed to Git

### "Animations not working"
- Check JavaScript console
- Verify Three.js CDN loaded
- Test on different browser

## 🆘 Need Help?

1. **Check logs**: `vercel logs <deployment-url>`
2. **GitHub Issues**: [Report a bug](https://github.com/yourusername/deepr-dot/issues)
3. **Vercel Support**: [docs.vercel.com](https://vercel.com/docs)
4. **Read full guide**: [DEPLOYMENT.md](DEPLOYMENT.md)

## 📚 Next Steps

- [ ] Add custom domain
- [ ] Set up analytics (optional)
- [ ] Customize content
- [ ] Share with users
- [ ] Monitor performance
- [ ] Iterate based on feedback

## 🎉 Success!

Your DEEPR Dot landing page is live!

**Share your deployment:**
- Tweet: "Just deployed my minimal landing page! 🚀"
- LinkedIn: Show off your work
- Portfolio: Add to your projects

---

## 📖 Learn More

- **Full Deployment Guide**: [DEPLOYMENT.md](DEPLOYMENT.md)
- **Setup Instructions**: [SETUP.md](SETUP.md)
- **Pre-Deploy Checklist**: [CHECKLIST.md](CHECKLIST.md)
- **Contribution Guide**: [CONTRIBUTING.md](CONTRIBUTING.md)

---

Built with ❤️ for DEEPR • Deployed on Vercel in < 5 minutes
