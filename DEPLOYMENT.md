# DEEPR Dot - Deployment Guide

## 🚀 Quick Deploy to Vercel

### Method 1: Deploy with Vercel CLI (Recommended)

1. **Install Vercel CLI**
```bash
npm i -g vercel
```

2. **Login to Vercel**
```bash
vercel login
```

3. **Deploy**
```bash
cd deepr-dot
vercel
```

4. **Deploy to Production**
```bash
vercel --prod
```

### Method 2: Deploy via GitHub + Vercel Dashboard

1. **Push to GitHub**
```bash
# Initialize git if not already done
git init

# Add all files
git add .

# Commit
git commit -m "Initial commit: DEEPR Dot landing page"

# Add your GitHub remote (replace with your repo URL)
git remote add origin https://github.com/yourusername/deepr-dot.git

# Push to GitHub
git branch -M main
git push -u origin main
```

2. **Connect to Vercel**
- Go to [vercel.com](https://vercel.com)
- Click "New Project"
- Import your GitHub repository
- Vercel will auto-detect the configuration
- Click "Deploy"

### Method 3: One-Click Deploy

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/yourusername/deepr-dot)

## ⚙️ Configuration

The project includes a `vercel.json` file with optimized settings:

- **Static file serving**: Optimized for single-page HTML
- **Security headers**: X-Content-Type-Options, X-Frame-Options, X-XSS-Protection
- **Caching**: Aggressive caching for static assets (1 year)
- **Routes**: Proper routing for all paths

## 🔧 Environment Setup

No environment variables needed! This is a static HTML site.

## 📁 Project Structure

```
deepr-dot/
├── index.html          # Main landing page
├── vercel.json         # Vercel configuration
├── package.json        # Project metadata
├── .gitignore          # Git ignore rules
├── README.md           # Project documentation
└── DEPLOYMENT.md       # This file
```

## 🌐 Custom Domain

After deployment, add a custom domain:

1. Go to your Vercel project dashboard
2. Click "Settings" → "Domains"
3. Add your domain (e.g., `deepr.com`)
4. Follow DNS configuration instructions
5. Vercel automatically provisions SSL

## 🔄 Automatic Deployments

Once connected to GitHub:
- **Every push to `main`** → Production deployment
- **Every pull request** → Preview deployment
- **Each commit** gets a unique preview URL

## 📊 Performance

Expected Lighthouse scores:
- **Performance**: 95+
- **Accessibility**: 95+
- **Best Practices**: 100
- **SEO**: 100

## 🛠️ Local Development

```bash
# Python 3
python3 -m http.server 8000

# Or using npm script
npm run dev

# Then visit
open http://localhost:8000
```

## 📝 Pre-Deployment Checklist

- [ ] Update email in CTA buttons (`mailto:hello@deepr.com`)
- [ ] Replace placeholder text/content
- [ ] Test all links and buttons
- [ ] Verify mobile responsiveness
- [ ] Check browser compatibility
- [ ] Update meta tags (title, description)
- [ ] Add favicon if needed
- [ ] Test scroll animations
- [ ] Verify display cards hover effects

## 🐛 Troubleshooting

### Build Failed
- Check `vercel.json` syntax
- Verify all files are committed

### 404 Errors
- Ensure `index.html` is in root directory
- Check routes in `vercel.json`

### Animations Not Working
- Clear browser cache
- Check JavaScript console for errors
- Verify Three.js CDN is accessible

## 📱 Mobile Testing

Test on:
- iOS Safari
- Android Chrome
- Various screen sizes (320px - 1920px)

## 🔐 Security

The deployment includes:
- Content Security headers
- XSS protection
- Frame protection
- HTTPS by default (Vercel)

## 📈 Analytics (Optional)

Add Vercel Analytics:
```bash
vercel --prod --with-analytics
```

Or add your own analytics in `index.html`:
```html
<!-- Google Analytics, Plausible, etc. -->
```

## 🎉 Success!

Your site is now live! 🚀

- **Production URL**: `https://deepr-dot.vercel.app`
- **Custom Domain**: `https://yourdomain.com`
- **Deployment Time**: ~30 seconds

## 📞 Support

- [Vercel Documentation](https://vercel.com/docs)
- [Vercel Community](https://github.com/vercel/vercel/discussions)

---

Built with ❤️ for DEEPR • Deployed on Vercel
