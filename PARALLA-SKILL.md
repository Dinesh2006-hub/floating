# Parallax & Smooth Image Flow Skills Guide

This document outlines the core skills, techniques, and tools required to build a highly performant, smooth-flowing website with engaging parallax effects.

## 1. Core Technologies & Libraries

### GSAP (GreenSock Animation Platform)
*   **Why**: The industry standard for performant, complex web animations. It prevents layout thrashing better than vanilla CSS/JS in complex scenarios.
*   **Key Plugin - ScrollTrigger**: The absolute best tool for tying animations (like parallax) to the scroll position. It handles intersection observations and math calculations highly efficiently.

### Smooth Scrolling Library (Lenis)
*   **Why**: Native browser scrolling can feel clunky when attached to heavy parallax effects. Smooth scrolling hijacks the native scroll (or uses native mechanisms with a spring physics layer) to create a buttery smooth feeling that makes parallax effects look premium.
*   **Recommendation**: **Lenis** (by Studio Freight) is currently the modern standard for performant smooth scrolling because it uses the native scrollbar and is extremely lightweight.

## 2. Technical Concepts & Implementation Skills

### Hardware Acceleration & CSS Transforms
*   **Never animate `top`, `bottom`, `left`, `right`, or `margin`** for parallax. This triggers expensive layout recalculations.
*   **Always use `transform: translate3d(x, y, z)` or `transform: translateY(y)`**. This pushes the animation to the GPU (Hardware Acceleration).
*   **`will-change: transform`**: Use this CSS property on elements that will be parallaxed to tell the browser to prepare the element for hardware acceleration *before* the animation starts. (Use sparingly, only on elements currently in viewport).

### The Math of Parallax
*   Parallax occurs when background or foreground elements move at a different speed than the scroll object.
*   **Formula**: `Element Y Position = Scroll Position * Speed Multiplier`.
    *   Multiplier < 1: Moves slower than scroll (feels further away).
    *   Multiplier > 1: Moves faster than scroll (feels closer).

### RequestAnimationFrame (rAF)
*   If you ever need to build a custom parallax without GSAP, you *must* use `window.requestAnimationFrame()`.
*   Tying position updates directly to the `scroll` event listener causes jank because scroll events fire faster than the browser can paint. `rAF` ensures your updates sync with the monitor's refresh rate.

## 3. Best Practices & Performance Optimization

### Image Optimization
*   Smooth parallax relies on the browser not struggling to render the images themselves.
*   Use modern formats: `WebP` or `AVIF`.
*   Ensure proper sizing and use `srcset` for responsive images.

### Layout Thrashing Prevention
*   Avoid reading layout properties (like `offsetHeight`, `getBoundingClientRect()`) and writing to the layout (changing `style.transform`) in the same DOM frame without batching them. GSAP handles this automatically, but if writing custom JS, this is critical.

### Z-Index Management
*   Plan your depth layers meticulously.
    *   `z-index: -1` (Backgrounds, slowest parallax)
    *   `z-index: 1` (Midground content, normal scroll)
    *   `z-index: 2` (Foreground elements, fastest parallax)

## 4. Implementation Example (GSAP + ScrollTrigger + Lenis)

```javascript
/* === Parallax implementation example === */
// Assuming using ES Modules and standard bundler setup

import Lenis from '@studio-freight/lenis'
import { gsap } from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'

gsap.registerPlugin(ScrollTrigger)

// 1. Initialize Smooth Scrolling
const lenis = new Lenis({
  duration: 1.2,
  easing: (t) => Math.min(1, 1.001 - Math.pow(2, -10 * t)), 
})

function raf(time) {
  lenis.raf(time)
  requestAnimationFrame(raf)
}
requestAnimationFrame(raf)

// 2. Sync GSAP ScrollTrigger with Lenis
lenis.on('scroll', ScrollTrigger.update)
gsap.ticker.add((time) => { lenis.raf(time * 1000) })
gsap.ticker.lagSmoothing(0)

// 3. Create the Parallax Effect
gsap.utils.toArray('.parallax-image').forEach((image) => {
  gsap.to(image, {
    yPercent: 30, // Moves the image 30% down relative to its container
    ease: "none",
    scrollTrigger: {
      trigger: image.parentElement,
      start: "top bottom", // When top of container hits bottom of screen
      end: "bottom top",   // When bottom of container hits top of screen
      scrub: true,         // Ties animation directly to scrollbar
    }
  });
});
```

## Summary Checklist for Smooth Image Flow

- [ ] I am using **Lenis** (or similar) to hijack the native scroll for a smooth feeling.
- [ ] I am using **GSAP ScrollTrigger** for highly optimized scroll-based intersection observations and math.
- [ ] I am **exclusively** animating the `transform` property (`translateY`, `translate3d`, `scale`) for parallax movement.
- [ ] I am **NOT** animating `top`, `margin-top`, etc.
- [ ] My images are optimized (`WebP`/`AVIF`) and compressed so rendering them doesn't lag the GPU.
- [ ] Elements to be animated use `will-change: transform` intelligently.
