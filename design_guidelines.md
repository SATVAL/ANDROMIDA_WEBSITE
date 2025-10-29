# Andromeda Team Website - Design Guidelines

## Design Approach

**Selected Approach**: Custom Astronomical Theme with Material Design Foundation

This scientific team website requires a unique visual identity that balances educational professionalism with astronomical wonder. Drawing inspiration from NASA, ESA, and scientific observatory websites while maintaining accessibility and information hierarchy.

**Key Design Principles**:
- Scientific authenticity with cosmic visual language
- Clear information hierarchy for educational content
- Bilingual support (Arabic/English) with RTL considerations
- Immersive yet functional astronomical aesthetics

---

## Core Design Elements

### A. Color Palette

**Dark Mode Primary** (entire site uses dark theme):
- Background: Deep space black (220 8% 8%)
- Surface elevated: Dark slate (220 12% 12%)
- Surface cards: (220 10% 16%)

**Accent Colors**:
- Primary cosmic blue: (220 85% 60%) - for CTAs, links, active states
- Nebula purple: (270 65% 55%) - for highlights, 3D text glow
- Star white: (0 0% 95%) - for primary text
- Muted gray: (220 10% 65%) - for secondary text

**Semantic Colors**:
- Success/badges: (150 60% 50%)
- Warning/notifications: (40 80% 60%)

### B. Typography

**Primary Font**: **Inter** (Google Fonts) - for UI, body text, Arabic text
- Clean, highly legible, excellent Arabic support
- Weights: 400 (regular), 500 (medium), 600 (semibold), 700 (bold)

**Display Font**: **Orbitron** (Google Fonts) - for 3D "ANDROMEDA" text, headings
- Futuristic, scientific feel
- Weights: 600, 700, 900 (for 3D text)

**Typography Scale**:
- Display (3D landing): text-7xl to text-9xl (Orbitron 900)
- H1: text-4xl md:text-5xl (Orbitron 700)
- H2: text-3xl md:text-4xl (Inter 700)
- H3: text-2xl (Inter 600)
- Body: text-base (Inter 400)
- Small: text-sm (Inter 400)

### C. Layout System

**Spacing Primitives**: Use Tailwind units of **2, 4, 6, 8, 12, 16, 20** for consistency
- Component padding: p-4, p-6, p-8
- Section spacing: py-12, py-16, py-20
- Element margins: m-2, m-4, m-8

**Container Strategy**:
- Max width: max-w-7xl for main content
- Sidebar: w-80 fixed width (collapsible)
- Content padding: px-4 md:px-6 lg:px-8

**Grid System**:
- Member listings: grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3
- Certificate galleries: grid grid-cols-2 md:grid-cols-3 gap-4
- Founder diagram: grid grid-cols-1 md:grid-cols-2

### D. Component Library

**Navigation (Collapsible Sidebar)**:
- Dark surface with subtle border-l border-cosmic-blue/20
- Menu items with hover state: hover:bg-white/5
- Active state: bg-cosmic-blue/10 with border-l-2 border-cosmic-blue
- Nested submenus indented with pl-6
- Toggle button: floating fixed top-4 right-4 with hamburger icon

**Cards (Certificates, Team Members, Competitions)**:
- Background: bg-surface-card
- Border: border border-white/10
- Rounded: rounded-lg
- Padding: p-6
- Hover: hover:border-cosmic-blue/30 transition

**Buttons**:
- Primary CTA: bg-cosmic-blue text-white px-6 py-3 rounded-full
- Secondary: border-2 border-cosmic-blue text-cosmic-blue backdrop-blur-sm (for use on images)
- Icon buttons: p-2 rounded-full hover:bg-white/10

**Welcome Screen (Pre-Entry)**:
- Full viewport hero with real Andromeda galaxy background image
- Content overlay with subtle gradient backdrop
- Educational text blocks: no borders, free-floating with generous spacing (space-y-8)
- Typography-focused with varying text sizes for hierarchy
- Entry button: large, glowing, positioned bottom-center

**3D Landing Page**:
- WebGL background with starfield/particle effects
- "ANDROMEDA" in 3D Orbitron 900 with nebula purple glow
- Tagline above in smaller Inter 500
- Minimal UI, focus on immersive entry experience

**Lists & Member Displays**:
- Clean table-like structure with borders
- Alternating row backgrounds: even:bg-white/5
- Member names with role badges (Ambassador, Finalist, etc.)
- Country flags or tags for international members

**Forms (Comments, Contact)**:
- Input fields: bg-surface-elevated border border-white/20 rounded px-4 py-3
- Focus state: border-cosmic-blue ring-1 ring-cosmic-blue/50
- Labels: text-sm text-gray above inputs
- Real name auto-display feature with user icon

**Authentication Modal**:
- Centered overlay with backdrop-blur
- Card with elevated shadow
- Email/password inputs with visibility toggle
- Clear error messaging

### E. Visual Effects

**Minimal Animation Strategy**:
- Sidebar slide: transition-transform duration-300
- Card hover: subtle scale(1.02) and border glow
- Button interactions: only opacity changes on hover
- Page transitions: simple fade (avoid excessive motion)

**3D Effects (WebGL/Three.js)**:
- 3D "ANDROMEDA" text with depth and lighting
- Particle starfield background (slow movement)
- Subtle camera rotation on mouse movement

**Astronomical Elements**:
- Constellation line patterns as subtle background decorations
- Star twinkle effects (CSS animation, very subtle)
- Gradient overlays mimicking nebula colors

---

## Images

**Required Images**:

1. **Welcome Screen Hero**: 
   - Real photograph of Andromeda Galaxy (M31)
   - Full viewport background, high resolution
   - Subtle gradient overlay for text readability
   - Source: NASA/ESA public domain archives

2. **Founder Biography**:
   - Uploadable portrait photo placeholder
   - Circular crop with border-2 border-cosmic-blue
   - Size: w-32 h-32 md:w-48 md:h-48

3. **Certificate Galleries**:
   - Placeholder slots for user-uploaded certificates
   - Thumbnail grid with lightbox expansion
   - Aspect ratio: 4:3 for certificates

4. **Background Patterns**:
   - Subtle starfield texture overlay (repeating)
   - Dark noise texture for depth

---

## Accessibility & Bilingual Support

**RTL Support**:
- Use dir="rtl" for Arabic, dir="ltr" for English
- Mirror sidebar position in RTL (left side)
- Flip icon directions appropriately

**Language Toggle**:
- Fixed top-right corner (opposite sidebar toggle)
- Flag icons or AR/EN text
- Persist selection in localStorage

**Contrast & Readability**:
- All text maintains 4.5:1 contrast minimum
- Interactive elements: 3:1 contrast for non-text
- Focus indicators: visible 2px cosmic-blue ring

---

## Section-Specific Guidelines

**Comments Section**:
- Card-based comments with user icon placeholder
- Auto-displayed real name in bold
- Timestamp in small gray text
- Comment box at top with "Post Comment" CTA

**Andromeda Magazine Placeholder**:
- Sidebar link with "Coming Soon" badge
- Simple card in main area with description
- Future article layout: featured image + title + excerpt

**Daily Quote (Inside Logo)**:
- Small text overlay within/near Andromeda logo
- Rotates daily based on UTC
- Fade transition between quotes
- Subtle background for legibility

**Organizational Diagram**:
- Two-column layout with connecting line/arrow
- Founder at top/center
- Boxes for Iraqi division (right) and Yemeni division (left)
- Use cards with team leader names and roles

This design creates a professional, scientifically-authentic experience that honors the team's astronomical focus while maintaining excellent usability and information architecture.