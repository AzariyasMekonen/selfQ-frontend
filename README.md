# SelfQ Landing Page

A $50,000-quality landing page for SelfQ — a transformative platform that helps individuals discover their inner self through guided self-reflection, introspection tools, and personal growth journeys.

## 🎨 Design Philosophy

**Brand Identity:**
- **Core Mission**: Helping individuals find their inner self — like a fish discovering it was always swimming in its true element
- **Tone**: Deeply human, philosophical, calm, premium, and empowering
- **Aesthetic**: Dark luxury meets soft spirituality — deep midnight blues, warm golds, soft glows, frosted glass, and sacred geometry
- **Philosophy**: Inspired by *The Alchemist* by Paulo Coelho — themes of transformation, destiny, and inner wisdom

## 🌊 Metaphors & Themes

1. **The Fish in Water**: Visual motifs of water ripples, fluid gradients, floating particles
2. **The Alchemist**: Alchemical symbols (ouroboros, sun/moon, philosopher's stone), transformative themes
3. **The Four Elements**: Air (intuition), Water (emotion), Fire (transformation), Earth (grounding)

## 🏗️ Structure

### Sections
1. **Hero**: Immersive full-screen experience with animated water surface and floating golden orb
2. **What is SelfQ?**: Split layout with alchemical symbols and poetic copy
3. **Features**: Four Elements of Transformation (Air, Water, Fire, Earth)
4. **Experience**: Horizontal carousel showcasing app UI
5. **Testimonials**: Floating glass cards with user stories
6. **Pricing**: Three tiers — The Seeker, The Alchemist, The Master
7. **Final CTA**: Powerful call-to-action with glowing orb
8. **Footer**: Minimalist, elegant with social links

## 🎨 Design System

### Colors
- **Space Black**: `#0A0A1A` (primary background)
- **Gold**: `#C9A84C` (accent, CTAs, highlights)
- **Violet**: `#6B5BFF` (secondary accent, glows)
- **Text Primary**: `#F0EDE8` (warm off-white)
- **Text Secondary**: `#8A8A9A` (muted grey)

### Typography
- **Serif**: Playfair Display (headings) — elegant, philosophical
- **Sans-serif**: Inter (body) — clean, modern, readable

### Effects
- Glass morphism with backdrop blur
- Water ripple animations
- Floating particle effects
- Custom animated cursor (desktop only)
- Smooth scroll interactions
- Glow and shimmer effects

## 🛠️ Technical Stack

- **React 18.3.1**
- **Tailwind CSS v4** (with custom theme)
- **Motion (Framer Motion)** for animations
- **Lucide React** for icons
- **Canvas API** for dynamic water effects
- **Vite** for build tooling

## 📱 Features

### Accessibility
- WCAG 2.1 AA compliant
- Proper ARIA labels
- Keyboard navigation support
- Semantic HTML structure

### Performance
- Lazy loading ready
- Optimized animations (60fps)
- Mobile-first responsive design
- Efficient canvas rendering

### Responsiveness
- Pixel-perfect on mobile, tablet, and desktop
- Custom cursor only on desktop
- Adaptive navigation
- Flexible grid layouts

## 🎯 Key Interactions

1. **Custom Cursor**: Glowing dot with trailing effect on desktop
2. **Scroll Navigation**: Floating nav bar appears after scrolling
3. **Water Ripples**: Canvas-based animation in hero section
4. **Card Hovers**: Glass morphism effects with glows
5. **Carousel**: Smooth transitions with spring physics
6. **Button Interactions**: Shimmer effects and scaling

## 🚀 Getting Started

```bash
# Install dependencies
npm install

# Run development server
npm run dev

# Build for production
npm run build
```

## 📂 Project Structure

```
src/
├── app/
│   ├── components/
│   │   ├── CustomCursor.tsx       # Animated cursor
│   │   ├── Navigation.tsx         # Floating nav bar
│   │   ├── HeroSection.tsx        # Hero with canvas
│   │   ├── WhatIsSection.tsx      # About section
│   │   ├── FeaturesSection.tsx    # Four Elements
│   │   ├── ExperienceSection.tsx  # Carousel
│   │   ├── TestimonialsSection.tsx # User stories
│   │   ├── PricingSection.tsx     # Pricing tiers
│   │   ├── FinalCTA.tsx           # Final call-to-action
│   │   └── Footer.tsx             # Footer
│   └── App.tsx                    # Main component
└── styles/
    ├── fonts.css                   # Font imports
    ├── theme.css                   # Design system & animations
    └── tailwind.css                # Tailwind config
```

## 🎨 Animation Details

### Canvas Water Effect
- Concentric ripples expanding from center
- Floating golden particles (50 particles)
- Responsive to window resize
- 60fps performance target

### Motion Animations
- Fade and slide-in on scroll
- Stagger delays for sequential reveals
- Spring physics for carousel
- Smooth scroll indicators

### CSS Animations
- `ripple`: Expanding circles (2s loop)
- `float`: Gentle up-down motion (6s loop)
- `glow`: Pulsing opacity (3s loop)
- `shimmer`: Gradient sweep effect (3s loop)

## 🌟 Premium Features

1. **Philosophical Depth**: Copy inspired by The Alchemist
2. **Sacred Geometry**: Alchemical symbols in visuals
3. **Intentional White Space**: Breathing room for contemplation
4. **Micro-interactions**: Every hover state tells a story
5. **Cohesive Narrative**: Each section builds on the last

## 📝 Copy Highlights

- *"You were never lost — you were always swimming in your truth."*
- *"Like a fish unaware it's in water — until it learns to breathe deeper."*
- *"The universe speaks — are you listening?"*
- *"Your treasure is not in the desert — it's within you."*

## 🎯 Conversion Optimization

- Clear value propositions
- Strategic CTA placement
- Social proof (testimonials)
- Tiered pricing with highlighted plan
- Urgency without pressure
- 14-day guarantee mentioned

## 🔮 Brand Voice

**Like**: Calm, wise, empowering, poetic
**Unlike**: Salesy, rushed, generic, technical

**Tone**: The page should feel like a meditation retreat meets a premium tech product — with the wisdom of an ancient alchemist.

---

**Built with intention for seekers of truth.**
