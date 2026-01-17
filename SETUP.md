# Setup Guide

Complete guide to set up and deploy DEEPR Dot landing page.

## 📦 Project Structure

```
deepr-dot/
├── .github/
│   ├── workflows/
│   │   └── deploy.yml              # GitHub Actions CI/CD
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md           # Bug report template
│   │   └── feature_request.md      # Feature request template
│   └── PULL_REQUEST_TEMPLATE.md    # PR template
├── index.html                      # Main landing page (699 lines)
├── vercel.json                     # Vercel configuration
├── package.json                    # Project metadata
├── .gitignore                      # Git ignore rules
├── .editorconfig                   # Editor configuration
├── LICENSE                         # MIT License
├── README.md                       # Project overview
├── DEPLOYMENT.md                   # Deployment guide
├── CONTRIBUTING.md                 # Contribution guidelines
└── SETUP.md                        # This file
```

## 🚀 Initial Setup

### 1. Clone or Fork the Repository

**Option A: Clone directly**
```bash
git clone https://github.com/yourusername/deepr-dot.git
cd deepr-dot
```

**Option B: Fork first (recommended for contributions)**
1. Click "Fork" on GitHub
2. Clone your fork:
```bash
git clone https://github.com/YOUR_USERNAME/deepr-dot.git
cd deepr-dot
```

### 2. Project Dependencies

This is a **zero-dependency** static site. No npm install needed!

The only external dependency is Three.js, loaded via CDN in the HTML.

### 3. Local Development

**Python (recommended)**
```bash
python3 -m http.server 8000
```

**Node.js (http-server)**
```bash
npx http-server -p 8000
```

**PHP**
```bash
php -S localhost:8000
```

**VS Code Live Server**
- Install "Live Server" extension
- Right-click `index.html` → "Open with Live Server"

Then visit: `http://localhost:8000`

## 🔧 Configuration

### Update Contact Information

In `index.html`, find and replace:
```html
<!-- Line ~267 and ~276 -->
<a class="btn primary" href="mailto:hello@deepr.com">Get in touch</a>
```

Change `hello@deepr.com` to your email.

### Update Repository URLs

In `package.json`:
```json
"repository": {
  "url": "https://github.com/YOUR_USERNAME/deepr-dot.git"
}
```

In `README.md`, update the deploy button:
```markdown
[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/YOUR_USERNAME/deepr-dot)
```

### Customize Text Content

Edit these sections in `index.html`:

**Animated Text Cycle (Line ~170)**
```javascript
const words = [
  'active recall',  // Change these
  'voice drills',
  'repetition',
  // ...
];
```

**Hero Section (Line ~260-280)**
```html
<h1>Learn through <span class="animated-text" id="cycleText"></span></h1>
<p class="sub">Your custom description here</p>
```

**Display Cards (Line ~310-380)**
```html
<h3 class="card-title">Your Feature</h3>
<p class="card-description">Your description</p>
```

## 🌐 Deploy to Vercel

### Method 1: Vercel CLI (Quick)

```bash
# Install CLI
npm i -g vercel

# Login
vercel login

# Deploy to preview
vercel

# Deploy to production
vercel --prod
```

### Method 2: GitHub Integration (Automatic)

1. Push code to GitHub
2. Go to [vercel.com/new](https://vercel.com/new)
3. Import your repository
4. Click "Deploy"
5. Done! Auto-deploys on every push to `main`

### Method 3: GitHub Actions (Advanced)

The project includes a workflow at `.github/workflows/deploy.yml`.

**Setup required secrets in GitHub:**
1. Go to your repo → Settings → Secrets and variables → Actions
2. Add three secrets:
   - `VERCEL_TOKEN` (from vercel.com/account/tokens)
   - `VERCEL_ORG_ID` (from .vercel/project.json after first deploy)
   - `VERCEL_PROJECT_ID` (from .vercel/project.json)

Now every push to `main` auto-deploys!

## 🎨 Customization

### Change Color Scheme

Currently minimal black & white. To modify:

```css
/* In <style> section of index.html */
:root{
  --bg: #000000;                      /* Background */
  --text: #ffffff;                    /* Text */
  --text-muted: rgba(255,255,255,0.6);
  --text-subtle: rgba(255,255,255,0.4);
  --border: rgba(255,255,255,0.12);
}
```

### Adjust Animations

**Text Cycle Speed (Line ~173)**
```javascript
new AnimatedTextCycle(cycleElement, words, 3000); // 3000ms = 3 seconds
```

**Scroll Animation (Line ~200-230)**
```javascript
const scale = 1 - (progress * 0.25);    // Scale amount
const rotateX = progress * 15;           // Rotation degrees
const opacity = 1 - (progress * 0.7);    // Fade amount
const blur = progress * 4;               // Blur intensity
```

**Card Hover Effects (Line ~120-180 in CSS)**
```css
.card-1:hover {
  transform: translateY(-40px);  /* Lift amount */
}
```

### Add More Display Cards

Duplicate the card structure:
```html
<div class="display-card card-4">
  <div class="card-icon">
    <!-- Your SVG icon -->
  </div>
  <div class="card-content">
    <h3 class="card-title">New Feature</h3>
    <p class="card-description">Description here</p>
    <span class="card-date">Label</span>
  </div>
</div>
```

Add corresponding CSS:
```css
.card-4{
  transform: translate(144px, 120px);
  z-index: 0;
}
.card-4:hover{
  transform: translate(144px, 80px);
}
```

## 🧪 Testing

### Browser Testing
- Chrome 90+ ✅
- Firefox 88+ ✅
- Safari 14+ ✅
- Edge 90+ ✅

### Responsive Testing
```bash
# Chrome DevTools
# Open DevTools → Device Toolbar (Cmd+Shift+M)
# Test: 320px, 375px, 768px, 1024px, 1920px
```

### Performance Testing
```bash
# Lighthouse in Chrome DevTools
# Run audit for: Performance, Accessibility, Best Practices, SEO
# Target scores: 95+
```

### Accessibility Testing
- Keyboard navigation (Tab, Enter, Space)
- Screen reader compatibility
- `prefers-reduced-motion` support
- Color contrast (WCAG AA)

## 🐛 Troubleshooting

### Animations not working
- Clear browser cache (Cmd+Shift+R)
- Check JavaScript console for errors
- Verify Three.js CDN is accessible
- Test in incognito mode

### Scroll animation issues
- Check `reduceMotion` settings
- Verify scroll container exists
- Test scroll position calculations

### Display cards not stacking
- Verify `grid-area: stack` is applied
- Check z-index values
- Inspect transform values

### Vercel deployment fails
- Verify `vercel.json` syntax
- Check all files are committed
- Ensure `index.html` is in root
- Review Vercel deployment logs

## 📚 Additional Resources

- [Vercel Documentation](https://vercel.com/docs)
- [Three.js Documentation](https://threejs.org/docs/)
- [MDN Web Docs](https://developer.mozilla.org/)
- [Web.dev - Performance](https://web.dev/performance/)

## 🆘 Need Help?

1. Check existing [GitHub Issues](https://github.com/yourusername/deepr-dot/issues)
2. Open a new issue with details
3. Join discussions in the repo
4. Read [CONTRIBUTING.md](CONTRIBUTING.md)

---

**Ready to deploy?** → [DEPLOYMENT.md](DEPLOYMENT.md)

**Want to contribute?** → [CONTRIBUTING.md](CONTRIBUTING.md)

Built with ❤️ for DEEPR • Privacy-first learning
