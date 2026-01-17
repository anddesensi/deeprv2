# Contributing to DEEPR Dot

Thank you for considering contributing to DEEPR Dot! 🎉

## 🐛 Found a Bug?

If you find a bug, please open an issue with:
- Clear description of the bug
- Steps to reproduce
- Expected vs actual behavior
- Screenshots if applicable
- Browser/device information

## 💡 Have a Feature Idea?

We welcome feature suggestions! Please open an issue with:
- Clear description of the feature
- Use case / problem it solves
- Mockups or examples if applicable

## 🔧 Want to Submit a Pull Request?

### Getting Started

1. **Fork the repository**
2. **Clone your fork**
```bash
git clone https://github.com/yourusername/deepr-dot.git
cd deepr-dot
```

3. **Create a feature branch**
```bash
git checkout -b feature/your-feature-name
```

4. **Make your changes**
   - Keep changes focused and atomic
   - Test on multiple browsers
   - Ensure mobile responsiveness
   - Maintain the minimal black & white aesthetic

5. **Test locally**
```bash
python3 -m http.server 8000
```

6. **Commit your changes**
```bash
git add .
git commit -m "feat: add your feature description"
```

Use conventional commits:
- `feat:` - New feature
- `fix:` - Bug fix
- `docs:` - Documentation changes
- `style:` - Code style changes (formatting, etc.)
- `refactor:` - Code refactoring
- `perf:` - Performance improvements
- `test:` - Adding tests
- `chore:` - Maintenance tasks

7. **Push to your fork**
```bash
git push origin feature/your-feature-name
```

8. **Open a Pull Request**
   - Describe what changes you made
   - Reference any related issues
   - Add screenshots for UI changes

## 📋 Code Guidelines

### HTML
- Semantic HTML5 elements
- Accessible markup (ARIA labels)
- Valid HTML (no unclosed tags)

### CSS
- Maintain black & white color scheme
- Use CSS custom properties
- Mobile-first responsive design
- Smooth transitions (respect `prefers-reduced-motion`)

### JavaScript
- Vanilla JavaScript only (no frameworks)
- ES6+ syntax
- Clear, descriptive variable names
- Comment complex logic
- Performance-conscious (use `requestAnimationFrame`)

### Design Principles
- **Minimal**: Less is more
- **Black & White**: No colors (except hover reveals)
- **Typography-focused**: Size and weight for hierarchy
- **Brutalist aesthetic**: Sharp edges, clean borders
- **Performant**: 60fps animations, fast load times

## ✅ Testing Checklist

Before submitting a PR, ensure:
- [ ] Works on Chrome, Firefox, Safari
- [ ] Mobile responsive (320px - 1920px)
- [ ] Animations are smooth (60fps)
- [ ] Respects `prefers-reduced-motion`
- [ ] No console errors
- [ ] Lighthouse score 95+
- [ ] All links work
- [ ] Hover effects function properly

## 🎨 Design Changes

For significant design changes:
1. Open an issue first to discuss
2. Provide mockups or examples
3. Ensure it maintains the minimal aesthetic
4. Get approval before starting work

## 📝 Documentation

- Update README.md if adding features
- Update DEPLOYMENT.md if changing deployment
- Add inline comments for complex code
- Keep documentation clear and concise

## 🤝 Code of Conduct

- Be respectful and inclusive
- Provide constructive feedback
- Help others learn and grow
- Focus on the work, not the person

## 🙏 Thank You!

Every contribution helps make DEEPR Dot better. We appreciate your time and effort!

---

Questions? Open an issue or reach out to the maintainers.
