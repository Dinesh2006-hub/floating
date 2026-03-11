# GSAP ScrollTrigger & Lenis Parallax Skill Guide

This guide breaks down the core concepts and minimal code required to build a high-performance, smooth parallax website where a fixed element (like an image) animates across different scroll sections.

## 1. Core Libraries
You need three main libraries to achieve this effect:
- **GSAP (GreenSock Animation Platform):** The core animation engine.
- **ScrollTrigger (GSAP Plugin):** Ties GSAP animations to the scroll position.
- **Lenis:** A lightweight, robust smooth scrolling library.

```html
<!-- Include in the <head> of your document -->
<script src="https://unpkg.com/@studio-freight/lenis@1.0.42/dist/lenis.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.5/gsap.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.5/ScrollTrigger.min.js"></script>
```

---

## 2. HTML Structure: The "Fixed vs Relative" Concept
The secret to the "flowing item" effect is separating the animated item from the document flow. 
- The flowing item sits inside a `fixed` container.
- The rest of the website consists of `relative` scrolling sections.

```html
<!-- The Fixed Container (Stays on screen always) -->
<div class="fixed-container">
    <img src="your-image.png" id="animated-item" alt="Flowing Item">
</div>

<!-- The Scrolable Sections (Move naturally) -->
<section class="section" id="hero">...</section>
<section class="section" id="about">...</section>
<section class="section" id="ingredients">...</section>
```

---

## 3. CSS Setup: Performance & Layers
CSS is crucial for establishing the layout priorities and preparing elements for hardware acceleration.

```css
/* 1. Setup Lenis Requirements */
html.lenis { height: auto; }
.lenis.lenis-smooth { scroll-behavior: auto; }
.lenis.lenis-stopped { overflow: hidden; }

/* 2. Lock the Fixed Container */
.fixed-container {
    position: fixed;
    top: 0;
    left: 0;
    width: 100vw;
    height: 100vh;
    pointer-events: none; /* Crucial: Lets clicks pass through to sections below */
    z-index: 10;          /* Keep it above normal content */
    display: flex;
    justify-content: center;
    align-items: center;  /* Center the item initially */
}

/* 3. Hardware Accelerate the Animated Item */
#animated-item {
    will-change: transform; /* Tells browser to prepare GPU for movement */
    /* Add initial sizes here */
}

/* 4. Section Sizing */
.section {
    position: relative;
    min-height: 100vh; /* Ensure sections are tall enough to scroll */
    z-index: 1;        /* Below the fixed container */
}
```

---

## 4. JavaScript: Tying it all together

### A. Initialize Lenis (Smooth Scroll)
```javascript
const lenis = new Lenis({
    duration: 1.2,
    easing: (t) => Math.min(1, 1.001 - Math.pow(2, -10 * t)),
    smooth: true
});

// Sync Lenis with GSAP ScrollTrigger
lenis.on('scroll', ScrollTrigger.update);
gsap.ticker.add((time) => { lenis.raf(time * 1000); });
gsap.ticker.lagSmoothing(0);
```

### B. Setup Master Timeline
By attaching a GSAP timeline to the `body` (or a main wrapper), you link the entire scroll depth to the animation progress.

```javascript
gsap.registerPlugin(ScrollTrigger);

// 1. Initial State
gsap.set("#animated-item", { x: 0, y: 0, rotation: 0, scale: 1 });

// 2. Create the Timeline linked to scroll
const tl = gsap.timeline({
    scrollTrigger: {
        trigger: "body",
        start: "top top",
        end: "bottom bottom",
        scrub: 1, // '1' means 1 second lag for smoothness. Use 'true' for instant sync.
    }
});

// 3. Define the Animation Steps (Keyframes)
// Use relative viewport units (vw, vh) so it scales on all screens.
tl.to("#animated-item", {
    x: "30vw",        // Move right
    rotation: 45,     // Spin
    scale: 0.8,       // Shrink slightly
    ease: "power2.inOut"
})
.to("#animated-item", {
    x: "-30vw",       // Move left
    rotation: -45,    // Spin back
    scale: 1,         // Grow back
    ease: "power2.inOut"
})
.to("#animated-item", {
    x: "0vw",         // Back to center
    y: "5vh",
    rotation: 360,    // Full spin
    scale: 1.5,       // Grow large
    ease: "power1.inOut"
});
```

### C. (Optional) Entrance Animations
For extra polish, animate the text blocks as they enter the viewport.

```javascript
gsap.utils.toArray('.section-content').forEach((block) => {
    gsap.from(block, {
        scrollTrigger: {
            trigger: block,
            start: "top 80%", // Start animating when top of block hits 80% down viewport
            end: "top 30%",   // Finish animating when top hits 30%
            scrub: true,
        },
        y: 100,
        opacity: 0,
    });
});
```

---

## Pro-Tips for Production
1. **Responsive Adjustments:** Use `gsap.matchMedia()` if you need completely different animation paths for Mobile vs. Desktop.
2. **Performance:** Only animate `transform` (x, y, scale, rotation) and `opacity`. Animating margins, widths, or top/left causes expensive browser re-layouts.
3. **Lighting/Shadows:** Apply `filter: drop-shadow(...)` to the fixed image so its shadow dynamically overlays the different colored sections below it.
