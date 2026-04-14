---
name: cinematic-landing-builder
description: >
  Build cinematic, scroll-animated landing pages with a structured design interview process.
  This skill MANDATES gathering specific user inputs before writing any code — including video
  background source and processing, GSAP scroll animation selection, color palette, typography,
  section layout, and content direction. Use this skill whenever the user wants to build a
  cinematic landing page, dark-themed product site, restaurant website, portfolio showcase,
  scroll-animated brand page, video-background hero site, or any website referencing Awwwards,
  Locomotive Scroll, GSAP ScrollTrigger, or "cinematic web design." Also trigger when the user
  says "build a site like [X video]," "create a landing page with scroll animations," "add a video
  background," or asks for parallax/pinned/scrubbed scroll effects — even if they don't mention
  GSAP by name. If the existing cinematic-brand-landing skill is more appropriate (cultural motifs,
  Japanese/Nordic/Art Deco themes), use that instead.
---

# Cinematic Landing Page Builder

A structured, interview-driven skill for building cinematic scroll-animated landing pages.
Before writing a single line of code, this skill walks the user through a **mandatory design
interview** that captures every critical decision — especially around video backgrounds and
GSAP scroll animation types — so the final output matches their vision precisely.

## Why This Skill Exists

Most "build me a landing page" requests produce generic results because the agent guesses at
design decisions. This skill solves that by **requiring explicit inputs** before building. The
interview takes 2–3 minutes and saves 20+ minutes of revisions.

---

## Phase 1: Design Interview (MANDATORY)

**Do NOT start building until all inputs are collected.** Present the interview as a clean,
numbered questionnaire. If the user provides some answers upfront (e.g., "I want a restaurant
site with a video background"), fill in what you can and ask only for the remaining items.

### Question 1 — Brand & Business

| Field | Required | Prompt to User |
|-------|----------|----------------|
| Brand/Project Name | Yes | "What is the brand or project name?" |
| Industry/Type | Yes | "What type of business is this? (restaurant, SaaS, portfolio, product, real estate, agency, etc.)" |
| One-line tagline | No | "Got a tagline or headline in mind, or should I craft one?" |
| Existing URL/Reference | No | "Any existing website or reference URL you want me to match?" |

### Question 2 — Video Background

This is a **critical input** — video backgrounds define the entire hero experience.

| Field | Required | Prompt to User |
|-------|----------|----------------|
| Video Source | Yes | "Do you have a video file, or should I use a stock video? If you have one, share the file path or URL." |
| Video Subject | Yes | "What should the video show? (food prep, product demo, landscape, cityscape, abstract, people, etc.)" |
| Video Orientation | Yes | "Landscape (16:9) or portrait (9:16)? Default is landscape." |
| Video Treatment | No | "Do you want any post-processing? Options: crop watermark, trim duration, adjust speed, add color grade, extract poster frame." |
| Overlay Style | No | "What overlay style? Options: dark fade (recommended for text readability), gradient bottom, vignette, color tint, none." |
| Video Loop Behavior | No | "Should the video loop seamlessly? (default: yes)" |
| Autoplay on Mobile | No | "Mobile autoplay may not work on all browsers — should I add a static fallback image?" |

**Video Processing Reference** (use when user provides a video file):

If the user provides a video that needs processing (e.g., watermark removal, cropping, resizing),
use ffmpeg:

```bash
# Inspect video
ffprobe -v quiet -print_format json -show_format -show_streams input.mp4

# Extract a frame to detect watermark position
ffmpeg -ss 00:00:03 -i input.mp4 -frames:v 1 -f image2 /tmp/frame.png

# Crop watermark from bottom (adjust pixels as needed)
ffmpeg -i input.mp4 -filter_complex "crop=iw:ih-62:0:0" -c:v libx264 -crf 23 -c:a aac output.mp4

# Resize to 16:9 720p
ffmpeg -i input.mp4 -vf "scale=1280:720:force_original_aspect_ratio=decrease,pad=1280:720:(ow-iw)/2:(oh-ih)/2" -c:v libx264 -crf 23 -c:a aac output.mp4

# Extract poster frame
ffmpeg -ss 00:00:01 -i input.mp4 -frames:v 1 -q:v 2 poster.jpg
```

**Video Hero Implementation Pattern:**

```tsx
<section className="relative min-h-screen flex flex-col items-center justify-center overflow-hidden">
  <div className="absolute inset-0 z-0">
    <video autoPlay loop muted playsInline
      className="absolute inset-0 w-full h-full object-cover scale-110">
      <source src="/hero-bg.mp4" type="video/mp4" />
    </video>
    {/* Dark overlay for text readability */}
    <div className="absolute inset-0"
      style={{ background: 'linear-gradient(180deg, rgba(0,0,0,0.6) 0%, rgba(0,0,0,0.35) 40%, rgba(0,0,0,0.6) 70%, rgba(0,0,0,0.92) 100%)' }}
    />
    {/* Optional warm/brand color tint */}
    <div className="absolute inset-0 mix-blend-overlay"
      style={{ background: 'radial-gradient(ellipse at 30% 20%, rgba(245,158,11,0.12) 0%, transparent 60%)' }}
    />
  </div>
  {/* Hero content goes here */}
</section>
```

### Question 3 — GSAP Scroll Animations

This is the **animation architecture** decision. Present the user with a **menu of animation
types** and let them pick which ones they want. This prevents over-building or under-building.

Present the user with this selection:

```
Which scroll animations do you want? Pick any combination:

PINNED SECTIONS (section stays fixed while content animates through it):
  [ ] Scroll-pinned hero  — Hero stays visible as you scroll, content fades/transforms
  [ ] Horizontal scroll    — Vertical scroll drives horizontal card/product carousel
  [ ] Vertical video scrub — Scroll controls video playback position (frame-by-frame)

REVEAL ANIMATIONS (elements animate into view as you scroll to them):
  [ ] Fade-up on scroll    — Elements fade in + slide up when entering viewport
  [ ] Staggered cards      — Multiple cards animate in sequence (not all at once)
  [ ] Text reveal scrub    — Heading text fills/masks in as you scroll past it
  [ ] Parallax layers      — Background moves slower than foreground (depth effect)

SCROLL-DRIVEN COUNTERS & PROGRESS:
  [ ] Counting numbers     — Stats count up from 0 when they enter the viewport
  [ ] Progress bars        — Skill/capability bars fill based on scroll position
  [ ] Scroll progress bar  — Thin bar at top of page showing overall scroll progress

INTERACTIVE:
  [ ] Smooth scrolling     — Lenis/locomotive smooth scroll (buttery feel)
  [ ] Magnetic buttons     — Buttons subtly follow cursor on hover
  [ ] Spotlight cards      — Radial gradient spotlight follows mouse on cards
  [ ] Image scale on hover — Images zoom slightly when hovering their container

Or just say "none" for a clean, animation-free page.
```

**GSAP Animation Implementation Reference:**

```tsx
import gsap from "gsap";
import { ScrollTrigger } from "gsap/ScrollTrigger";
if (typeof window !== "undefined") gsap.registerPlugin(ScrollTrigger);

// FADE-UP ON SCROLL — most common, lightweight
gsap.fromTo(el, {
  opacity: 0, y: 40
}, {
  opacity: 1, y: 0,
  duration: 0.8,
  ease: "power2.out",
  scrollTrigger: {
    trigger: el,
    start: "top 85%",
    toggleActions: "play none none none"
  }
});

// STAGGERED CARDS — animate group sequentially
gsap.fromTo(".card", {
  opacity: 0, y: 50
}, {
  opacity: 1, y: 0,
  duration: 0.6,
  stagger: 0.15,
  ease: "power2.out",
  scrollTrigger: {
    trigger: ".cards-container",
    start: "top 80%"
  }
});

// TEXT REVEAL SCRUB — gradient text fills on scroll
gsap.fromTo(textFill, {
  clipPath: "inset(100% 0 0 0)"
}, {
  clipPath: "inset(0% 0 0 0)",
  ease: "none",
  scrollTrigger: {
    trigger: textFill,
    start: "top 80%",
    end: "top 40%",
    scrub: 0.5
  }
});

// PINNED SECTION — stays fixed while inner content animates
gsap.to(pinnedContent, {
  opacity: 0,
  scale: 0.8,
  scrollTrigger: {
    trigger: pinnedSection,
    start: "top top",
    end: "+=1500",
    pin: true,
    scrub: 1
  }
});

// COUNTING NUMBER ANIMATION
function animateCounter(el: HTMLElement, target: number, suffix = "") {
  const counter = { val: 0 };
  gsap.to(counter, {
    val: target,
    duration: 2,
    ease: "power2.out",
    onUpdate: () => {
      el.textContent = Math.round(counter.val) + suffix;
    },
    scrollTrigger: {
      trigger: el,
      start: "top 85%",
      toggleActions: "play none none none"
    }
  });
}

// CLEANUP — always kill ScrollTriggers on unmount
useEffect(() => {
  return () => {
    ScrollTrigger.getAll().forEach(t => t.kill());
  };
}, []);
```

**Lenis Smooth Scrolling (when selected):**

```tsx
import Lenis from "@studio-freight/lenis";

useEffect(() => {
  const lenis = new Lenis({
    duration: 1.2,
    easing: (t) => Math.min(1, 1.001 - Math.pow(2, -10 * t)),
    touchMultiplier: 2,
  });
  function raf(time: number) {
    lenis.raf(time);
    requestAnimationFrame(raf);
  }
  requestAnimationFrame(raf);
  return () => lenis.destroy();
}, []);
```

### Question 4 — Color Palette

| Field | Required | Prompt to User |
|-------|----------|----------------|
| Theme | Yes | "Dark theme (default for cinematic) or light theme?" |
| Primary Accent | No | "Pick a primary accent color, or describe the vibe (warm gold, cool blue, neon green, etc.)." |
| Secondary Accent | No | "Any secondary accent? Default is a muted complementary tone." |
| Existing Brand Colors | No | "Do you have brand colors (hex values) I should use?" |

**Default Cinematic Palettes** (offer these as quick-start options):

```
Warm Luxury:   bg #0a0a08 | text #fffbeb | accent #f59e0b (amber/gold)
Cool Night:    bg #0a0c10 | text #e2e8f0 | accent #3b82f6 (blue)
Neon Edge:     bg #0a0a0a | text #f0fdf4 | accent #22d3ee (cyan)
Crimson Dark:  bg #0c0808 | text #fef2f2 | accent #ef4444 (red)
Forest Deep:   bg #080c08 | text #ecfdf5 | accent #10b981 (emerald)
Royal Purple:  bg #0c0810 | text #f3e8ff | accent #a855f7 (purple)
```

**Color Rules:**
- Never use pure `#000000` — always a tinted near-black (warm, cool, etc.)
- Never use pure `#FFFFFF` for body text — use warm off-white
- Max 2 accent colors; one dominant, one sparing
- All borders: `rgba(255,255,255,0.05)` to `rgba(255,255,255,0.08)`

### Question 5 — Typography

| Field | Required | Prompt to User |
|-------|----------|----------------|
| Heading Font | No | "Font preference for headings? (bold modern, elegant serif, handwritten, etc.)" |
| Body Font | No | "Font for body text? (clean sans-serif, modern geometric, etc.)" |
| Font Feel | No | "Describe the typography vibe in one word: (editorial, tech, playful, luxury, minimal)" |

**Default Font Pairings** (offer as quick-start):

```
Editorial:  Cormorant Garamond (italic display) + Inter (body)
Modern:     Space Grotesk (headings) + Inter (body)
Tech:       JetBrains Mono (accent) + Inter (body)
Luxury:     Playfair Display (headings) + Outfit (body)
Minimal:    Geist (headings) + Geist (body)
```

### Question 6 — Sections & Content

| Field | Required | Prompt to User |
|-------|----------|----------------|
| Sections | Yes | "Which sections do you need? Default set: Hero, About/Story, Features/Services, Product/Menu, CTA, Footer. Add or remove as needed." |
| Content Direction | No | "Should I write all the copy, or do you have specific text for each section?" |
| Navigation | No | "Do you want a sticky navigation bar?" |
| Social Links | No | "Any social media links or icons to include?" |

**Available Section Templates:**

| Section | Description | Best For |
|---------|-------------|----------|
| Hero with Video | Fullscreen video background + headline + CTA | All cinematic sites |
| Hero with Parallax | Scroll-zoom image background | Product launches, portfolios |
| About/Story | Origin story, mission, timeline | Restaurants, brands, agencies |
| Features (cards) | 2-4 feature cards with icons | SaaS, services, products |
| Menu/Catalog Grid | 3-column product/menu listing | Restaurants, e-commerce |
| Testimonials | Quote cards with author info | Service businesses |
| Stats/Numbers | Animated counting statistics | Any credibility-building page |
| Gallery/Showcase | Image grid or horizontal scroll gallery | Portfolios, photography, products |
| Pricing | Pricing tiers table | SaaS, services |
| FAQ | Accordion-style Q&A | Any informational site |
| Team | Team member cards with photos | Agencies, startups |
| Contact | Contact form or info block | All business sites |
| CTA Banner | Large call-to-action with button | All sites |
| Footer | Multi-column links + copyright | All sites |

### Question 7 — Output Format

| Field | Required | Prompt to User |
|-------|----------|----------------|
| Framework | Yes | "Next.js (default) or standalone HTML? Standalone HTML is a single file, no build step needed." |
| Deployment | No | "Where are you deploying? (Vercel, Netlify, GitHub Pages, custom server, or just local preview)" |

---

## Phase 2: Design Summary

After collecting all inputs, present a **design summary** for the user to confirm before building:

```
╔══════════════════════════════════════════════════════╗
║  DESIGN SUMMARY: [Brand Name]                        ║
╠══════════════════════════════════════════════════════╣
║  Type:     [industry]                                 ║
║  Theme:    [dark/light] — [palette name]               ║
║                                                      ║
║  VIDEO BACKGROUND:                                   ║
║  - Source: [user file / stock]                        ║
║  - Subject: [description]                             ║
║  - Treatment: [none / crop / trim / resize]           ║
║  - Overlay: [style]                                   ║
║                                                      ║
║  ANIMATIONS:                                         ║
║  - [List of selected GSAP animations]                 ║
║                                                      ║
║  SECTIONS:                                           ║
║  1. Hero — [video/parallax]                           ║
║  2. [Section name]                                    ║
║  3. [Section name]                                    ║
║  ...                                                 ║
║                                                      ║
║  TYPOGRAPHY:                                         ║
║  - Headings: [font]                                   ║
║  - Body: [font]                                       ║
║                                                      ║
║  OUTPUT: [Next.js / Standalone HTML]                  ║
╚══════════════════════════════════════════════════════╝

Does this look right? I'll start building now.
```

**Do not proceed to Phase 3 until the user confirms or adjusts the summary.**

---

## Phase 3: Build

### Build Order

1. **Video processing** (if needed) — ffmpeg crop/trim/resize before anything else
2. **Project setup** — Next.js or create standalone HTML
3. **Global styles** — CSS variables, scrollbar, noise texture, gradient-text utility
4. **Hero section** — video background + overlay + headline + CTA buttons
5. **Content sections** — in the order specified by the user
6. **Animations** — GSAP ScrollTrigger for selected animation types
7. **Responsive** — mobile breakpoints, hamburger menu if needed
8. **Polish** — smooth scroll (if selected), hover effects, custom scrollbar
9. **Lint check** — always run `bun run lint` before delivering

### Standalone HTML Output

If the user chose standalone HTML, produce a single `.html` file with:
- All CSS inlined in a `<style>` block (no Tailwind CDN — write pure CSS)
- Lucide icons replaced with inline SVGs
- Google Fonts loaded via CDN `<link>` tag
- Video referenced as a relative path (`hero-bg.mp4` in the same directory)
- All animations implemented in a `<script>` block at the bottom
- `clamp()` for responsive font sizing
- Media queries for layout breakpoints at 640px and 768px

Save to `/home/z/my-project/download/` alongside any video assets.

### Next.js Output

If the user chose Next.js, use the existing project structure:
- `src/app/page.tsx` — main page (can consolidate all components or split into files)
- `src/app/globals.css` — global styles
- `src/app/layout.tsx` — metadata and font loading
- Assets in `public/` directory

Always run `bun run lint` and ensure zero errors before delivering.

---

## Animation Quick Reference

When the user selects animations, use this mapping to implement them:

| Animation | GSAP Method | Trigger |
|-----------|-------------|---------|
| Fade-up | `gsap.fromTo()` with `opacity + y` | `start: "top 85%"` |
| Staggered cards | `gsap.fromTo()` with `stagger: 0.15` | `start: "top 80%"` |
| Text reveal scrub | `clipPath: inset()` with `scrub: 0.5` | `start: "top 80%", end: "top 40%"` |
| Parallax layers | `gsap.to()` with `yPercent` at different speeds | `scrub: true` |
| Pinned section | `gsap.to()` with `pin: true` | `end: "+=1500"` |
| Counting numbers | `gsap.to()` counter with `onUpdate` | `start: "top 85%"` |
| Progress bars | `gsap.to()` `scaleX` with `scrub` | `end: "top top"` |
| Scroll progress | `gsap.to()` on a fixed bar, `scrub` linked to body | `start: "top top", end: "bottom bottom"` |
| Horizontal scroll | `gsap.to()` `xPercent` on inner container | `pin: true, scrub: 1` |
| Magnetic button | `mousemove` event + `translate` via ref | CSS hover trigger |
| Spotlight cards | `mousemove` → CSS custom props `--mx, --my` | CSS hover trigger |

### Performance Rules

- Always register ScrollTrigger: `gsap.registerPlugin(ScrollTrigger)`
- Always clean up on unmount: `ScrollTrigger.getAll().forEach(t => t.kill())`
- Use `toggleActions: "play none none none"` for one-shot reveals (better performance than scrub)
- Use `scrub: true` or `scrub: 0.5` only for animations that need to track scroll position
- Prefer CSS transitions for hover effects over GSAP — save GSAP for scroll-driven animations
- Add `will-change: transform` sparingly (only on actively animated elements) to avoid GPU memory issues

---

## Common Patterns

### Gradient Text Utility

```css
.gradient-text {
  background: linear-gradient(135deg, #fbbf24, #f59e0b, #a855f7);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}
```

### Custom Scrollbar

```css
::-webkit-scrollbar { width: 6px; }
::-webkit-scrollbar-track { background: #0a0a08; }
::-webkit-scrollbar-thumb { background: rgba(180,130,70,0.3); border-radius: 3px; }
```

### Noise Texture Overlay

```css
body::before {
  content: "";
  position: fixed;
  inset: 0;
  background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 512 512' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.65' numOctaves='5' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='512' height='512' filter='url(%23n)' opacity='0.035'/%3E%3C/svg%3E");
  pointer-events: none;
  z-index: 9999;
}
```

### Universal Easing

Use `cubic-bezier(0.16, 1, 0.3, 1)` for all interactive CSS transitions — it has a subtle
organic overshoot that feels physical rather than digital.

---

## Checklist Before Delivery

- [ ] All interview questions answered
- [ ] Design summary confirmed by user
- [ ] Video processed (if needed) and placed in correct directory
- [ ] All selected GSAP animations implemented
- [ ] ScrollTrigger cleanup on unmount
- [ ] Responsive at mobile/tablet/desktop breakpoints
- [ ] Lint passes with zero errors
- [ ] Files saved to `/home/z/my-project/download/` (standalone HTML) or project directory (Next.js)
