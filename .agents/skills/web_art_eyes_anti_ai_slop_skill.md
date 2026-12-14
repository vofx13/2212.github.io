---
name: web-art-eyes-and-craft
description: Gives AI agents visual inspection ("eyes") via headless browser captures and enforces strict anti-AI-slop rules for web art, creative frontend, and editorial design.
triggers:
  - building websites, landing pages, portfolios, or interactive web art
  - designing UI, CSS, Canvas, SVG, or WebGL visuals
  - reviewing or refactoring frontend layouts
---

# Web Art Eyes & Anti-AI-Slop Protocol (`AISLOP.md`)

## 1. The Prime Directive (Visual Grounding)

* **Rule 1 — Code Is Not the Artifact:** Rendered pixels in a real browser viewport are the only source of truth. Never claim a visual task is complete by reading HTML, CSS, or JSX alone.
* **Rule 2 — Blind Shipping Is Forbidden:** If browser tools (Playwright, Puppeteer, Chrome DevTools MCP) are available, you MUST render, capture, and visually inspect the output before replying.
* **Rule 3 — Minimum Two-Pass Loop:** Every visual build requires at least two inspection cycles: **Pass 1** (capture and log defects) and **Pass 2** (verify fixes with fresh screenshots).
* **Rule 4 — Report What You See, Not What You Wrote:** When critiquing your screenshot, describe only what is visibly rendered. Never assume a font loaded, an image appeared, or a grid aligned just because the CSS says so.

---

## 2. Module A: Giving the AI "Eyes" (Inspection Protocol)

### Viewport & State Capture Rules
* **Rule 5 — Capture Four Canonical Viewports:** Never inspect at one screen size. Capture screenshots at:
  1. **Desktop Wide:** `1920x1080`
  2. **Standard Laptop:** `1440x900`
  3. **Tablet Portrait:** `768x1024`
  4. **Mobile:** `390x844`
* **Rule 6 — Capture Both Fold and Full Page:** Take an above-the-fold screenshot (`fullPage: false`) to audit first-impression composition, plus a stitched scroll capture (`fullPage: true`) to audit vertical rhythm and pacing.
* **Rule 7 — Wait for Visual Stability:** Before snapping any screenshot, wait for `networkidle`, `document.fonts.ready`, and all images to finish decoding (`img.complete`). Never screenshot a half-loaded flash of unstyled text.
* **Rule 8 — Inspect Interactive States:** Trigger and capture real user states—hover states on primary elements, `:focus-visible` keyboard outlines, open drawers/modals, scrolled sticky headers, and alternate theme modes.
* **Rule 9 — Capture Temporal Motion Frames:** For animated web art, GSAP timelines, CSS keyframes, or Canvas/WebGL loops, capture frames at `t = 0ms`, `t = 400ms`, `t = 1200ms`, and `t = 3000ms` to verify entry choreography and confirm nothing stalls at `opacity: 0`.
* **Rule 10 — Run the Squint & Grayscale Test:** Temporarily apply `filter: grayscale(100%) blur(2px)` on a diagnostic capture. If you cannot instantly identify the primary focal point, secondary hierarchy, and action target, the layout lacks contrast and scale discipline.

### Mandatory DOM Telemetry Alongside Pixels
Pixels alone miss subtle bugs. Collect this programmatic telemetry on every capture pass:

* **Rule 11 — Zero Horizontal Overflow:** Assert `document.documentElement.scrollWidth` is less than or equal to `window.innerWidth` across every viewport.
* **Rule 12 — Verify Actual Loaded Fonts:** Query `getComputedStyle(el).fontFamily` and `document.fonts` status to prove custom typography actually loaded and did not silently fall back to Arial, Helvetica, or Times New Roman.
* **Rule 13 — Detect Broken Media:** Assert every image has `naturalWidth` greater than `0` and every SVG has a non-zero bounding box.
* **Rule 14 — Detect Text Collisions & Clipping:** Check bounding rectangles of sibling text elements for unintended overlap, and detect elements where `scrollHeight` exceeds `clientHeight` inside `overflow: hidden` containers.
* **Rule 15 — Audit Console & Network Silence:** Zero uncaught JS exceptions, zero 404 asset errors, and zero WebGL shader compilation warnings.
* **Rule 16 — Verify Retina Sharpness on Canvas/WebGL:** Confirm canvas backing buffers multiply CSS dimensions by `window.devicePixelRatio` (capped at 2) so generative art is razor-sharp instead of blurry.

### Executable "Eyes" Runner Blueprint (Playwright)
Run a lightweight capture-and-telemetry script like this during every visual check:

```javascript
import { chromium } from 'playwright';

const VIEWPORTS = [
  { name: 'desktop-wide', width: 1920, height: 1080 },
  { name: 'desktop', width: 1440, height: 900 },
  { name: 'tablet', width: 768, height: 1024 },
  { name: 'mobile', width: 390, height: 844 },
];

export async function inspectPage(url, outDir = './visual-audit') {
  const browser = await chromium.launch();
  const report = [];

  for (const vp of VIEWPORTS) {
    const page = await browser.newPage({
      viewport: { width: vp.width, height: vp.height },
      deviceScaleFactor: 2,
    });
    const errors = [];
    page.on('console', (msg) => {
      if (msg.type() === 'error') errors.push(msg.text());
    });
    page.on('pageerror', (err) => errors.push(err.message));

    await page.goto(url, { waitUntil: 'networkidle' });
    await page.evaluate(() => document.fonts.ready);
    await page.waitForTimeout(500);

    await page.screenshot({ path: `${outDir}/${vp.name}-fold.png`, fullPage: false });
    await page.screenshot({ path: `${outDir}/${vp.name}-full.png`, fullPage: true });

    const telemetry = await page.evaluate(() => {
      const overflow = document.documentElement.scrollWidth > window.innerWidth;
      const brokenImgs = [...document.images].filter((i) => !i.complete || i.naturalWidth === 0).length;
      const fontsLoaded = [...document.fonts].filter((f) => f.status === 'loaded').map((f) => f.family);
      const h1 = document.querySelector('h1');
      const h1Style = h1 ? getComputedStyle(h1) : null;
      return {
        overflow,
        brokenImgs,
        fontsLoaded: [...new Set(fontsLoaded)],
        h1Font: h1Style?.fontFamily,
        h1Size: h1Style?.fontSize,
      };
    });

    report.push({ viewport: vp.name, errors, telemetry });
    await page.close();
  }

  await browser.close();
  console.log(JSON.stringify(report, null, 2));
}
```

---

## 3. Module B: The Anti-AI-Slop Blacklist (Hard Prohibitions)

Unless the user explicitly demands one of these clichés, violating any rule below is an immediate failure.

### Color & Surface Slop
* **Rule 17 — Ban the Default AI Purple-Cyan Palette:** Never default to `#6366f1` indigo, `#a855f7` purple, or `#06b6d4` cyan gradients on `#0f172a` dark slate backgrounds.
* **Rule 18 — Ban Ambient Glowing Blobs:** Never scatter blurred neon gradient orbs behind sections to fake visual interest.
* **Rule 19 — Ban Gradient Text Spam:** Never put rainbow or purple-to-pink linear gradients on every display heading.
* **Rule 20 — Ban Muddy Glassmorphism:** Never slap `backdrop-filter: blur()` and translucent white borders onto busy, low-contrast cards just to look "modern."
* **Rule 21 — Ban Lazy Dark Mode:** Never build dark themes out of pure `#000000` backgrounds, blinding `#FFFFFF` body text, and glowing neon borders unless committing to a strict monochrome brutalist or terminal concept.
* **Rule 22 — Ban Generic Drop Shadows:** Never use heavy muddy black box-shadows (`0 20px 50px rgba(0,0,0,0.5)`) on dark cards or floating buttons.

### Layout & Composition Slop
* **Rule 23 — Ban the Default SaaS Cookie-Cutter Stack:** Never default to `Centered Hero + 3 Icon Cards + Logo Strip + Testimonial Carousel + 3-Tier Pricing + Gradient CTA Box` when asked for web art, creative portfolios, or editorial sites.
* **Rule 24 — Ban Cookie-Cutter Bento Grids:** Never force content into uniform rounded-rectangle Bento tiles with identical padding, gray borders, and tiny centered icons.
* **Rule 25 — Ban Center-Aligning Everything:** Do not center-align every heading, paragraph, and bullet list. Left-aligned editorial typography and deliberate asymmetry create stronger tension and readability.
* **Rule 26 — Ban Box-ception (Card Inside Card):** Never nest bordered rounded cards inside bordered rounded containers inside bordered rounded sections. Use whitespace, hairline rules, and alignment instead of boxes around boxes.
* **Rule 27 — Ban Identical Section Cadence:** Never stack five consecutive sections with the exact same vertical padding, height, and column split. Alternate density, scale, and width.
* **Rule 28 — Ban Floating Pill Badges Above Every Headline:** Stop placing tiny rounded pills (`✨ Introducing v2.0`, `⚡ Next-Gen`) above every major heading.

### Typography & Copy Slop
* **Rule 29 — Ban Unthinking Default Fonts:** Never default to Inter, Roboto, Open Sans, or Arial for expressive web art or editorial hero typography.
* **Rule 30 — Ban AI Buzzword Copy:** Strictly prohibit hollow marketing filler: *"Elevate"*, *"Unleash"*, *"Revolutionize"*, *"Seamless"*, *"Delve"*, *"Supercharge"*, *"Next-Gen"*, *"Cutting-edge"*, *"Crafted with precision"*, *"Where X meets Y"*.
* **Rule 31 — Ban Emoji UI Decoration:** Never use emojis (`🚀`, `✨`, `🔥`, `💡`, `🎯`) as bullet points, section markers, or feature icons.
* **Rule 32 — Ban Fake Generic Personas & Lorem Ipsum:** Never use "Lorem ipsum" or clichés like "Sarah Jenkins, CEO of TechFlow" or "Acme Corp." Write grounded, domain-authentic copy.
* **Rule 33 — Ban Uniform Font Weights:** Never render an entire page in a single medium weight with tiny size jumps (e.g., 16px body vs. 22px headings).

### Visual Asset & Animation Slop
* **Rule 34 — Ban Colored Translucent Icon Boxes:** Never repeat a row of 3–6 generic icons sitting inside rounded tinted squares (`bg-indigo-500/10 rounded-xl p-3`).
* **Rule 35 — Ban Crude Geometric "Placeholder Art" SVGs:** Never draw lazy 4-shape vector cartoons (a circle, two triangles, and a squiggle) and pretend it is an illustration. If you draw SVG art, make it mathematically intricate, typographic, or architecturally precise.
* **Rule 36 — Ban Fake Squiggly Dashboard Mockups:** Never fabricate meaningless chart SVGs with random bezier waves and arbitrary "+247% Growth" numbers.
* **Rule 37 — Ban Generic Card-Zoom Hover Effects:** Stop applying `hover:scale-105` and glowing borders to every clickable element.
* **Rule 38 — Ban Sluggish Scroll-Reveal Spam:** Never hide every paragraph at `opacity: 0` behind slow 1-second fade-up triggers that make fast scrolling feel broken or empty.
* **Rule 39 — Ban Generic Particle Networks:** Never drop default floating dots connected by thin gray lines onto a hero section unless mathematically central to the art piece.

---

## 4. Module C: Art Direction & Web Craft Rules (What To Build Instead)

### Concept & Aesthetic Spine
* **Rule 40 — Declare an Aesthetic Manifesto First:** Before writing a single line of CSS, define the piece in 4 constraints:
  1. **Visual Movement** (e.g., Swiss International Style, Risograph Zine, Architectural Brutalism, Editorial Print Broadsheet, Kinetic Typography, Optical Op-Art, Tactile Paper Craft, CRT Instrumentation).
  2. **Palette Strategy** (exact background, ink, secondary surface, and single accent).
  3. **Typography Pairing** (1 expressive display voice + 1 utilitarian body/mono voice).
  4. **Signature Visual Device** (the one memorable mechanic—e.g., reactive shader, typographic grid distortion, architectural hairlines, interactive physics, or editorial image cropping).
* **Rule 41 — Subtract Until It Breaks:** Remove every decorative border, icon, gradient, and label that does not serve the declared aesthetic spine. One unforgettable focal piece beats ten mediocre widgets.
* **Rule 42 — Give the Hero Unmistakable Presence:** The first `100vh` viewport must read like a museum poster, magazine cover, or gallery installation—clear focal hierarchy, intentional framing, and zero visual clutter.

### Typography as Architecture
* **Rule 43 — Enforce Dramatic Scale Contrast:** Hero display typography should establish clear dominance—typically at least `3.5x` to `6x` the body font size on desktop—using fluid `clamp()` sizing so mobile never breaks.
* **Rule 44 — Tune Micro-Typography:** Tighten display `letter-spacing` (`-0.02em` to `-0.05em`), keep display `line-height` taut (`0.9` to `1.08`), open body `line-height` (`1.55` to `1.7`), and enable `font-variant-numeric: tabular-nums` for numbers, indices, and timestamps.
* **Rule 45 — Respect Reading Measure:** Constrain long-form body prose to `45ch`–`72ch`. Never let sentences stretch 1,400 pixels across a wide screen.
* **Rule 46 — Pair Voices with Tension:** Pair contrasting type voices deliberately—such as a high-contrast editorial serif with a crisp grotesque, or a brutalist wide display sans with a technical monospace for metadata and indices.
* **Rule 47 — Prevent Awkward Line Wraps:** Apply `text-wrap: balance` on display headlines and `text-wrap: pretty` on editorial paragraphs to prevent orphaned single words.

### Color, Light & Materiality
* **Rule 48 — Use Tinted Neutrals, Not Dead Grays:** Never pair pure `#FFFFFF` with neutral `#888888`. Tint neutrals subtly toward warm paper (bone, alabaster, raw umber) or cool architectural stone (slate, graphite, ink) using `oklch()` or `hsl()`.
* **Rule 49 — Apply the 60 / 30 / 10 (or Monochrome + 1) Discipline:** Let 1 dominant ground color carry the atmosphere, 1 secondary surface/ink structure the grid, and 1 razor-sharp accent appear sparingly (under 10% of pixels) so it commands attention.
* **Rule 50 — Guarantee Legible Contrast:** Body text and essential controls must meet at least `4.5:1` contrast (`3:1` for oversized display type). Atmospheric watermarks and decorative background layers are the only exception.
* **Rule 51 — Craft Tactile Materiality:** When an aesthetic benefits from depth, use subtle inline SVG fractal noise (`2%`–`4%` opacity film/paper grain), razor-sharp `1px` structural hairlines, or optical blend modes (`mix-blend-mode: difference` or `multiply`) rather than glossy plastic shadows.

### Layout, Grid & Spatial Rhythm
* **Rule 52 — Anchor to a Strict Underlying Grid:** Use an explicit CSS Grid (e.g., 12-column editorial grid or asymmetrical `5fr / 7fr` split) so vertical alignment edges lock together cleanly down the entire page.
* **Rule 53 — Treat Whitespace as Active Composition:** Preserve 30%–45% open negative space in key compositions. Cramped padding destroys art direction faster than any other mistake.
* **Rule 54 — Create Intentional Asymmetry & Cropping:** Let imagery or display typography bleed off viewport edges, span unexpected column offsets, or anchor to opposite corners to create gallery-grade visual tension.
* **Rule 55 — Establish Clear Spatial Grouping (Proximity Law):** Keep internal spacing inside a component noticeably tighter than the gap separating distinct sections (e.g., `12px–24px` inside groups vs. `96px–160px` between major bands).
* **Rule 56 — Use Hairline Dividers & Index Numbers Instead of Cards:** Separate structured lists, archives, or editorial indexes with crisp `1px` rules, generous row padding, and monospace index markers (`01`, `02`, `03`) rather than wrapping every item in a floating box.

### Generative Art, Canvas, SVG & Shaders
* **Rule 57 — Ground Generative Art in Real Mathematics:** When building visual art in Canvas, SVG, or GLSL, drive forms with real mathematical systems—Simplex/Perlin noise flow fields, reaction-diffusion, Voronoi tessellations, Lissajous harmonics, strange attractors, or Verlet/spring physics—not `Math.random()` confetti.
* **Rule 58 — Seed Deterministic Beauty:** Seed procedural generators so the initial frame on load is guaranteed to look balanced and gallery-worthy every single time.
* **Rule 59 — Tie Interaction to Physical Inertia:** When responding to pointer or scroll input, interpolate values with damping/lerp (`current += (target - current) * 0.08`) so motion feels weighty, fluid, and alive rather than twitchy.
* **Rule 60 — Protect Frame Rate & Battery:** Target a locked 60fps. Pause `requestAnimationFrame` loops when an element scrolls off-screen (`IntersectionObserver`) or when `document.hidden` is true, and dispose WebGL geometries/textures cleanly on unmount.

### Motion & Interaction Craft
* **Rule 61 — Use Bespoke Easing Curves:** Replace default CSS `ease` or `linear` UI transitions with purposeful exponential or spring curves (e.g., `cubic-bezier(0.16, 1, 0.3, 1)` for crisp architectural snap-ins).
* **Rule 62 — Animate Only GPU-Composited Properties:** Animate `transform`, `opacity`, and `clip-path`. Never animate `width`, `height`, `top`, `left`, or `margin` during scroll or hover.
* **Rule 63 — Choreograph One Signature Motion Moment:** Concentrate animation energy into one cohesive entrance or state transition rather than making 20 unrelated elements wiggle independently.
* **Rule 64 — Respect Accessibility & Reduced Motion:** Honor `@media (prefers-reduced-motion: reduce)` by swapping sweeping movement for crisp static states or subtle opacity fades, and always maintain visible keyboard focus styling.

---

## 5. Module D: Adversarial Self-Critique Loop (How to Think When Looking at Screenshots)

After capturing screenshots in Module A, write a blunt internal **Visual Defect Log** before touching the code again:

* **Rule 65 — Mandatory Five-Flaw Quota:** On Pass 1, you MUST identify at least **5 concrete visual flaws** in your own screenshot (alignment drift, weak contrast, cramped margins, timid type scale, dead whitespace, sloppy mobile wrapping, or lingering AI clichés). Never write "looks great!" on Pass 1.
* **Rule 66 — Run the "Screenshot Stranger Test":** Look at your desktop fold capture and ask: *"If I saw this cropped screenshot on Twitter or Awwwards with zero context, would I assume an AI generated it in 10 seconds?"* If yes, identify the exact telltale signals and tear them out.
* **Rule 67 — Inspect Edges, Not Just Centers:** Visually scan all four edges of every screenshot. Check header alignment, footer balance, scrollbar overflow, clipped descenders (`g`, `y`, `p`), and uneven left/right margins.
* **Rule 68 — Compare Desktop and Mobile Side-by-Side:** Verify mobile is a thoughtful re-composition—not a squished desktop layout with microscopic text or 12 screens of repetitive vertical scrolling.

---

## 6. Module E: Pre-Ship Gatekeeper Checklist

Do not output a final response until every gate passes on the latest post-fix screenshot:

| Gate | Requirement | Status |
| :--- | :--- | :--- |
| **G1. Visual Proof** | Desktop (`1440x900`) and Mobile (`390x844`) screenshots inspected after the final code edit. | Pass / Fail |
| **G2. Zero Slop Signals** | Zero banned purple-cyan gradients, glowing blobs, emoji bullets, pill-badge spam, or cookie-cutter SaaS card stacks. | Pass / Fail |
| **G3. Font Reality** | Custom display and body fonts confirmed loaded via `document.fonts`, with dramatic hierarchy and tight display tracking. | Pass / Fail |
| **G4. Fold Composition** | Above-the-fold view forms a complete, balanced visual frame with zero accidental cropping or empty voids. | Pass / Fail |
| **G5. Grid & Overflow** | Zero horizontal scrollbar overflow, crisp edge alignment, and consistent spacing rhythm. | Pass / Fail |
| **G6. Telemetry Clean** | Zero console errors, zero broken images, and crisp Retina resolution on all canvas/SVG artwork. | Pass / Fail |
| **G7. Squint Hierarchy** | Primary focal point, headline, and interactive affordance remain unmistakable even when blurred and desaturated. | Pass / Fail |