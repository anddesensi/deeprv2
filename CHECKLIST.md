# Pre-Deployment Checklist

Use this checklist before deploying to production.

## 📝 Content & Branding

- [ ] Update email addresses (`hello@deepr.com` → your email)
- [ ] Update brand name (if customizing)
- [ ] Review all copy for typos/grammar
- [ ] Customize animated text cycle words
- [ ] Update display card content
- [ ] Verify footer copyright year
- [ ] Add custom meta description
- [ ] Update page title

## 🔗 Links & URLs

- [ ] All `mailto:` links work
- [ ] Navigation links scroll correctly
- [ ] External links open properly
- [ ] Update repository URLs in docs
- [ ] Add custom domain (if using)

## 🎨 Design & Styling

- [ ] Animations smooth on desktop
- [ ] Animations smooth on mobile
- [ ] Display cards hover works
- [ ] Scroll animation functions
- [ ] Text cycle transitions properly
- [ ] Scroll indicator appears/fades
- [ ] Sticky header works
- [ ] All buttons styled correctly

## 📱 Responsive Testing

### Desktop
- [ ] 1920x1080 (Full HD)
- [ ] 1366x768 (Laptop)
- [ ] 1440x900 (MacBook)
- [ ] 2560x1440 (2K)

### Tablet
- [ ] 768x1024 (iPad)
- [ ] 834x1194 (iPad Pro)
- [ ] 1024x1366 (iPad Pro Large)

### Mobile
- [ ] 375x667 (iPhone SE)
- [ ] 390x844 (iPhone 13/14)
- [ ] 430x932 (iPhone 14 Pro Max)
- [ ] 360x640 (Android)

## 🌐 Browser Compatibility

- [ ] Chrome (latest)
- [ ] Firefox (latest)
- [ ] Safari (latest)
- [ ] Edge (latest)
- [ ] Mobile Safari (iOS)
- [ ] Chrome Mobile (Android)

## ⚡ Performance

- [ ] Page load < 2 seconds
- [ ] Lighthouse Performance 95+
- [ ] Lighthouse Accessibility 95+
- [ ] Lighthouse Best Practices 100
- [ ] Lighthouse SEO 100
- [ ] No console errors
- [ ] No 404 errors
- [ ] Images optimized (if any)
- [ ] Fonts loading properly

## ♿ Accessibility

- [ ] Keyboard navigation works
  - [ ] Tab through all links
  - [ ] Enter activates buttons
  - [ ] Esc closes modals (if any)
- [ ] `prefers-reduced-motion` respected
- [ ] ARIA labels present
- [ ] Alt text on images (if any)
- [ ] Color contrast WCAG AA
- [ ] Semantic HTML used
- [ ] Focus indicators visible

## 🔐 Security & Privacy

- [ ] HTTPS enabled (Vercel auto)
- [ ] Security headers configured
- [ ] No sensitive data exposed
- [ ] External links safe
- [ ] Privacy policy linked (if collecting data)

## 📊 SEO & Meta

- [ ] `<title>` tag set
- [ ] Meta description present
- [ ] Open Graph tags (optional)
- [ ] Twitter Card tags (optional)
- [ ] Favicon added (optional)
- [ ] Sitemap (optional)
- [ ] robots.txt (optional)

## 🧪 Testing

- [ ] All animations tested
- [ ] All links clicked
- [ ] All buttons clicked
- [ ] Scroll behavior tested
- [ ] Hover states tested
- [ ] Mobile gestures tested
- [ ] Form validation (if any)
- [ ] Error states handled

## 📦 Deployment

- [ ] Code committed to Git
- [ ] `.gitignore` configured
- [ ] Repository pushed to GitHub
- [ ] Vercel project created
- [ ] Domain configured (if custom)
- [ ] SSL certificate active
- [ ] Environment variables set (if any)
- [ ] Production URL works
- [ ] Preview deployments work

## 📈 Analytics (Optional)

- [ ] Analytics script added
- [ ] Goals/events configured
- [ ] Tracking tested
- [ ] Privacy compliant

## 📄 Documentation

- [ ] README.md updated
- [ ] DEPLOYMENT.md reviewed
- [ ] SETUP.md accurate
- [ ] Repository URLs correct
- [ ] Screenshots added (optional)
- [ ] Demo link works

## 🚀 Post-Deployment

- [ ] Test production URL
- [ ] Test custom domain (if set)
- [ ] Share with team for QA
- [ ] Monitor for errors
- [ ] Check analytics (if setup)
- [ ] Announce launch! 🎉

## ⚠️ Common Issues

### Animations not working
```javascript
// Check browser console for errors
// Verify Three.js CDN loaded
// Clear cache and hard refresh
```

### Vercel deployment fails
```bash
# Check vercel.json syntax
# Verify all files committed
# Review deployment logs
vercel logs <deployment-url>
```

### Mobile layout broken
```css
/* Check responsive media queries */
/* Test with DevTools device toolbar */
/* Verify viewport meta tag */
```

### Performance slow
```bash
# Run Lighthouse audit
# Check network waterfall
# Optimize images
# Minify code (if needed)
```

## 📞 Support

Issues? Check:
1. [Troubleshooting in SETUP.md](SETUP.md#-troubleshooting)
2. [GitHub Issues](https://github.com/yourusername/deepr-dot/issues)
3. [Vercel Support](https://vercel.com/support)

---

✅ **All checked?** Ready to deploy! 🚀

```bash
vercel --prod
```
