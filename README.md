# DEEPR Dot Landing Page

![DEEPR Dot](https://img.shields.io/badge/DEEPR-Dot-black?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)
[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/yourusername/deepr-dot)

A minimal, black and white landing page for the DEEPR Dot learning device with advanced animations.

**[⚡ Quick Start](QUICKSTART.md) • [📖 Deployment Guide](DEPLOYMENT.md) • [📋 Checklist](CHECKLIST.md)**

> **New to deployment?** Start with [QUICKSTART.md](QUICKSTART.md) for a 5-minute guide!

## ✨ Features

### Animated Text Cycle
Hero headline cycles through key learning concepts:
- Active recall → Voice drills → Repetition → Feedback → Practice → Mastery
- Blur + fade + slide transitions
- Dynamic width adjustment (no layout shift)
- Vanilla JavaScript implementation

### Interactive 3D Canvas
- Real-time Three.js rendering with matte sphere
- Mouse-reactive tilt and rotation
- Subtle wireframe overlay effect
- Scroll-based camera movement

### Stacked Display Cards (Aceternity-inspired)
Interactive feature cards with stunning hover effects:
- **Grayscale by default**, full color on hover
- **Stacked layout** using CSS Grid
- **Smooth transitions** with blur overlay fade
- **Hover lift animations** - each card moves independently
- Three feature cards showcasing core Deepr capabilities

### Container Scroll Animation
The hero section features a smooth scroll animation:
- **Scale transformation**: Content scales down from 100% to 75%
- **3D rotation**: Subtle rotateX effect (up to 15°)
- **Opacity fade**: Gradually fades out as you scroll
- **Blur effect**: Adds 4px blur for depth
- **Sticky positioning**: Content stays in viewport during scroll

### Minimal Black & White Design
- Pure black (#000) background
- White text with opacity variations
- Clean 1px borders
- No gradients or colors—pure contrast
- Brutalist aesthetic with editorial feel
- Typography-focused layout

### Performance Optimizations
- RequestAnimationFrame for smooth 60fps animations
- Throttled scroll events
- `will-change` CSS properties
- GPU-accelerated transforms
- Minimal repaints/reflows

## 🎯 Component Highlights

### 1. Animated Text Cycle
```javascript
// Cycles through learning concepts with blur/fade/slide
const words = [
  'active recall',
  'voice drills', 
  'repetition',
  'feedback',
  'practice',
  'mastery'
];
```

### 2. Stacked Display Cards
Three interactive cards that:
- Start grayscale with overlay
- Full color + lift on hover
- Stacked using `grid-area: stack`
- Different z-index and transforms for depth

Card 1: Active Recall (top, lifts -40px)
Card 2: Voice Drills (middle, offset right)
Card 3: Smart Scheduling (bottom, offset further)

### 3. Scroll Animation
Hero section transforms as you scroll:
- Scales down from 100% to 75%
- Rotates in 3D (rotateX up to 15°)
- Fades + blurs for depth
- Sticky positioning during scroll
- Respects `prefers-reduced-motion`

## 🚀 Quick Start

### Local Development

```bash
# Clone the repository
git clone https://github.com/yourusername/deepr-dot.git
cd deepr-dot

# Serve locally
python3 -m http.server 8000
# or
npm run dev

# Open in browser
open http://localhost:8000
```

### Deploy to Vercel

```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel

# Deploy to production
vercel --prod
```

**[📖 Full Deployment Guide →](DEPLOYMENT.md)**

## 🎨 Customization

### Customize Animated Text Words

Edit the words array in the JavaScript:

```javascript
const words = [
  'active recall',
  'voice drills',
  'repetition',
  'feedback',
  'practice',
  'mastery'
];
// Change interval (default: 3000ms)
new AnimatedTextCycle(cycleElement, words, 3000);
```

### Customize Display Cards

Edit the card content in HTML:

```html
<div class="display-card card-1">
  <div class="card-icon">
    <!-- Your SVG icon -->
  </div>
  <div class="card-content">
    <h3 class="card-title">Your Title</h3>
    <p class="card-description">Your description</p>
    <span class="card-date">Your label</span>
  </div>
</div>
```

Adjust hover transforms in CSS:

```css
.card-1:hover {
  transform: translateY(-40px);  /* Lift amount */
}
```

### Adjust Scroll Animation

```javascript
// Scale, rotation, opacity, blur amounts
const scale = 1 - (progress * 0.25);
const rotateX = progress * 15;
const opacity = 1 - (progress * 0.7);
const blur = progress * 4;
```

### Color Scheme

The design is intentionally minimal black & white:

```css
:root{
  --bg: #000000;                    /* Pure black */
  --text: #ffffff;                  /* Pure white */
  --text-muted: rgba(255,255,255,0.6);
  --text-subtle: rgba(255,255,255,0.4);
  --border: rgba(255,255,255,0.12);
}
```

## 📱 Responsive Design

- **Desktop**: Full two-column hero, wide stacked cards
- **Tablet**: Adjusted card offsets, single column hero
- **Mobile**: Reduced card spacing, optimized touch targets

## 🎬 Animation Timeline

1. **Page Load**: Text cycle begins
2. **Hero Interaction**: Mouse-reactive 3D canvas
3. **Text Cycle**: Words change every 3 seconds with blur/fade/slide
4. **Scroll Start**: Container scroll animation begins
5. **100px Scrolled**: Scroll indicator fades out
6. **Continue Scrolling**: Progressive transformation of hero
7. **Display Cards**: Hover to reveal color and lift effect

## 📁 Project Structure

```
deepr-dot/
├── .github/
│   ├── workflows/deploy.yml         # CI/CD automation
│   ├── ISSUE_TEMPLATE/              # Issue templates
│   └── PULL_REQUEST_TEMPLATE.md     # PR template
├── index.html                       # Main landing page
├── vercel.json                      # Vercel configuration
├── package.json                     # Project metadata
├── .gitignore                       # Git ignore rules
├── .editorconfig                    # Editor config
├── LICENSE                          # MIT License
├── README.md                        # This file
├── DEPLOYMENT.md                    # Deploy guide
├── SETUP.md                         # Setup guide
├── CONTRIBUTING.md                  # Contribution guide
└── CHECKLIST.md                     # Pre-deploy checklist
```

## 🔧 Technical Stack

- **HTML5**: Semantic markup
- **CSS3**: Grid, transforms, filters, custom properties
- **JavaScript (ES6+)**: Classes, modules
- **Three.js**: 3D rendering (removed in latest version)
- **Pure Vanilla**: No frameworks or dependencies
- **Zero build step**: Direct deployment

## 📊 Performance

- **Minimal payload**: Single HTML file
- **60fps animations**: GPU-accelerated transforms
- **Optimized JavaScript**: RequestAnimationFrame throttling
- **CSS-driven**: Most effects use CSS transitions
- **Lighthouse Score**: 95+ (Performance)

## 🌐 Browser Support

- Chrome/Edge: ✅ 90+
- Firefox: ✅ 88+
- Safari: ✅ 14+
- Mobile Safari: ✅ 14+

## 📝 Key Features

### Minimal Design Principles
1. **Pure black & white**: No colors, just contrast
2. **Clean borders**: 1px `rgba(255,255,255,0.12)`
3. **Typography-first**: Size and weight for hierarchy
4. **Brutalist aesthetic**: Sharp edges, no rounded corners
5. **Editorial feel**: Like a high-end product launch

### Component Architecture
- **Animated Text Cycle**: `AnimatedTextCycle` class
- **Display Cards**: CSS Grid with `grid-area: stack`
- **Scroll Animation**: Throttled scroll event handler
- **3D Canvas**: Three.js with minimal lighting

## 🎓 Learning the Code

Key sections:
1. **Animated Text Cycle**: Lines ~180-240 (JavaScript class)
2. **Display Cards**: Lines ~120-200 (CSS)
3. **Scroll Animation**: Lines ~245-310 (JavaScript)
4. **Three.js Setup**: Lines ~320-400 (3D canvas)
5. **Responsive**: Lines ~230-260 (Media queries)

## 🚧 Page Structure

```
Header (Sticky nav)
  └─ Brand + Navigation + CTA button

Hero Section (Scroll animated)
  ├─ Kicker tag
  ├─ Headline with animated text cycle
  ├─ Description
  ├─ CTA buttons
  └─ 3D Canvas card

Features Section
  ├─ Stacked display cards (3 cards)
  │   ├─ Active Recall
  │   ├─ Voice Drills
  │   └─ Smart Scheduling
  └─ Footer
```

---

Built with ❤️ for DEEPR • Privacy-first learning • Minimal by design
