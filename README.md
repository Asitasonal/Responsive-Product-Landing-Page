# PulseFlow — Modern SaaS Landing Page

A professional, fully-responsive React landing page built with Vite, featuring interactive components, smooth animations, and a modern design system. Perfect for SaaS product demos and assignment submissions.

## Features

- Responsive Design - Desktop, tablet, mobile optimized
- Scroll-Reveal Animations - Elements animate into view using IntersectionObserver
- Interactive Components - Sign-in modal, tab switcher, smooth transitions
- Text Animations - Gradient flow, headline drift, smooth typography
- Sticky Navigation - Smart navbar with scroll state detection
- Accessibility First - ARIA labels, reduced-motion support, semantic HTML
- Production Ready - Zero console errors, optimized build (64KB gzipped)

## Sections Included

1. Hero - Animated headline, CTA buttons, product preview card
2. Trust Strip - Company logos
3. Features - 6-card grid with staggered animations
4. How It Works - 3-step process with connecting line (Boatstep)
5. Stats Bar - Key metrics in gradient banner
6. Interactive Showcase - Tabbed content switcher
7. Testimonials - 3-card customer proof
8. CTA Section - Final call-to-action
9. Footer - Brand and link columns

---

## Prerequisites

- Node.js (v16+) - Download from nodejs.org
- npm (comes with Node.js)
- A code editor (VS Code recommended)

### Verify installation:
```bash
node --version
npm --version
```

---

## Quick Start

### 1. Navigate to project
```bash
cd Downloads/Landing_Page
```

### 2. Install dependencies
```bash
npm install
```

### 3. Start dev server
```bash
npm run dev
```

Open your browser: http://localhost:5173/

---

## Available Commands

Commands:
- npm run dev - Start dev server with hot reload
- npm run build - Create optimized production build
- npm run preview - Preview production build locally
- npm run lint - Check code quality
- npm run lint:fix - Auto-fix linting issues

---

## Project Structure

Landing_Page/
  src/
    components/
      LandingPage.jsx - Main page component
      LandingPage.css - All page styles
    assets/
      hero.png - Hero section image
    App.jsx
    main.jsx
    index.css - Global styles
  public/ - Static files
  dist/ - Production build (after npm run build)
  package.json
  vite.config.js
  eslint.config.js
  tailwind.config.js
  README.md

---

## How It Works

### Component Architecture

LandingPage.jsx exports a single React component that:
- Uses useState() for modal and tab state
- Uses useEffect() for scroll tracking and event listeners
- Includes custom useInView() hook for scroll-reveal animations
- Renders a complete landing page with 9+ sections

LandingPage.css contains:
- CSS custom properties (color variables)
- Responsive breakpoints (1080px, 760px, 480px)
- Keyframe animations (fade, drift, pulse, spin, etc.)
- Accessibility: prefers-reduced-motion support

### Key Hooks

```javascript
// Custom scroll-reveal hook
const [ref, visible] = useInView(threshold)
// Returns [ref to attach to element, boolean if in view]

// Built-in hooks
const [activeMode, setActiveMode] = useState('Operations')
// Tab switcher state

useEffect(() => {
  // Scroll listener for navbar transformation
}, [])
```

---

## Animations & Interactions

### Text Animations
- Headline Drift - Subtle floating on h1
- Gradient Flow - Animated color shift on key words
- Fade-Up on Scroll - Elements reveal as viewport enters

### Component Interactions
- Sign-in Modal - Form validation, loading state, success message
- Tab Switcher - Smooth content transitions
- Hover Effects - Card lifts, button transforms
- Scroll Tracking - Navbar changes on scroll

### Responsive Behavior
- Desktop (1180px+) - Multi-column, full layout
- Tablet (760-1080px) - 2-3 column grids
- Mobile (less than 760px) - Single column, touch-optimized

---

## Customization

### Change Hero Image
Replace src/assets/hero.png with your image. No code changes needed.

### Edit Text Content
Open src/components/LandingPage.jsx:
- Hero headline: around line 240
- Feature cards: around line 50
- Testimonials: around line 140
- Steps: around line 30

### Modify Colors
Open src/index.css or src/components/LandingPage.css and change the color values.

### Adjust Animation Speed
In src/components/LandingPage.css, change duration values like:
animation: headlineDrift 6s ease-in-out infinite;

---

## Browser Support

- Chrome and Edge 90+
- Firefox 88+
- Safari 14+
- Mobile browsers (iOS Safari, Chrome Mobile)

---

## Production Build & Deployment

### Create optimized build
```bash
npm run build
```

Output in dist/ folder:
- dist/index.html - Main page
- dist/assets/ - Bundled JS, CSS, and images
- Total size: about 202KB (gzipped: 64KB)

### Deploy to Netlify
1. Push to GitHub
2. Go to netlify.com
3. Connect your repo
4. Build command: npm run build
5. Publish directory: dist/

### Deploy to Vercel
1. Go to vercel.com
2. Import your GitHub repo
3. Auto-detects Vite setup
4. Deploy with one click

---

## Troubleshooting

### Port 5173 already in use
```bash
npm run dev -- --port 3000
```

### Dependencies not installed
```bash
rm -rf node_modules package-lock.json
npm install
```

### Changes not appearing
- Hard refresh: Ctrl+Shift+R (Windows) or Cmd+Shift+R (Mac)
- Restart dev server: npm run dev

### Build fails
```bash
npm run lint:fix
npm run build
```

---

## Pre-Submission Checklist

- npm run build passes with no errors
- npm run lint shows no issues
- Responsive on desktop, tablet, mobile
- All links work
- Sign-in modal opens and closes
- Tab switcher works
- Scroll animations trigger
- No console errors (F12)
- Test on actual mobile device

---

## Stack & Dependencies

- React 18+ - UI library
- Vite 5+ - Build tool and dev server
- ESLint - Code quality
- CSS 3 - Animations and responsive design
- Vanilla JS - No extra libraries needed

---

## Quick Help

Dev server won't start?
Check if Node.js is installed: node --version

Changes aren't showing?
Hard refresh the browser or restart npm run dev

Build failing?
Run npm run lint:fix first, then npm run build

---

## Learning Resources

- React Documentation - react.dev
- Vite Guide - vitejs.dev
- CSS Animations MDN - developer.mozilla.org/docs/Web/CSS/animation
- IntersectionObserver API - developer.mozilla.org/docs/Web/API/Intersection_Observer_API

---

## License

Open source — feel free to use for learning and projects.

---

Built with care for modern web development. Ready to ship!
