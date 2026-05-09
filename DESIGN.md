---
name: Titanium Interface
colors:
  surface: '#131313'
  surface-dim: '#131313'
  surface-bright: '#393939'
  surface-container-lowest: '#0e0e0e'
  surface-container-low: '#1b1b1b'
  surface-container: '#1f1f1f'
  surface-container-high: '#2a2a2a'
  surface-container-highest: '#353535'
  on-surface: '#e2e2e2'
  on-surface-variant: '#e6beb2'
  inverse-surface: '#e2e2e2'
  inverse-on-surface: '#303030'
  outline: '#ac897e'
  outline-variant: '#5c4037'
  surface-tint: '#ffb59e'
  primary: '#ffb59e'
  on-primary: '#5e1700'
  primary-container: '#ff5717'
  on-primary-container: '#521300'
  inverse-primary: '#ad3300'
  secondary: '#c7c6c6'
  on-secondary: '#2f3131'
  secondary-container: '#484949'
  on-secondary-container: '#b8b8b8'
  tertiary: '#c6c6c7'
  on-tertiary: '#2f3131'
  tertiary-container: '#909191'
  on-tertiary-container: '#282a2a'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#ffdbd0'
  primary-fixed-dim: '#ffb59e'
  on-primary-fixed: '#3a0b00'
  on-primary-fixed-variant: '#842500'
  secondary-fixed: '#e3e2e2'
  secondary-fixed-dim: '#c7c6c6'
  on-secondary-fixed: '#1a1c1c'
  on-secondary-fixed-variant: '#464747'
  tertiary-fixed: '#e2e2e2'
  tertiary-fixed-dim: '#c6c6c7'
  on-tertiary-fixed: '#1a1c1c'
  on-tertiary-fixed-variant: '#454747'
  background: '#131313'
  on-background: '#e2e2e2'
  surface-variant: '#353535'
typography:
  display-xl:
    fontFamily: Space Grotesk
    fontSize: 80px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Space Grotesk
    fontSize: 40px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: 0.02em
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
    letterSpacing: 0.01em
  data-mono:
    fontFamily: Space Grotesk
    fontSize: 14px
    fontWeight: '500'
    lineHeight: '1.4'
    letterSpacing: 0.1em
  label-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1'
    letterSpacing: 0.05em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 4px
  gutter: 24px
  margin: 64px
  container-max: 1440px
---

## Brand & Style
This design system centers on a high-tech, utilitarian aesthetic inspired by aerospace instrumentation and professional diving equipment. The brand personality is rugged yet sophisticated, emphasizing precision, durability, and extreme performance. 

The visual style blends **Minimalism** with **Glassmorphism**, using deep black voids to let hardware and data visualizations pop. It utilizes "Aircraft Panel" elements—such as subtle hair-line borders, monospaced data readouts, and tactile-inspired controls—to evoke the feeling of a mission-critical dashboard. The emotional response should be one of absolute reliability and futuristic luxury.

## Colors
The palette is strictly functional. **Deep Black (#000000)** serves as the infinite canvas, ensuring maximum contrast for the OLED-inspired display. **International Orange (#FF4F00)** is reserved exclusively for primary actions, critical data points, and hardware-linked UI elements, serving as a high-visibility beacon. 

**Titanium Grey (#A6A6A6)** is used for secondary information and structural lines, mimicking the watch's physical casing. **Pure White (#FFFFFF)** is used for primary headers to ensure legibility. Gradients are used sparingly, primarily as subtle "inner glows" on glass cards to simulate depth and light refraction on a sapphire crystal surface.

## Typography
Typography reflects a balance between modern tech and technical readouts. **Space Grotesk** provides a geometric, futuristic feel for headlines and data labels, where its slightly wider stance feels intentional and engineered. **Inter** handles body copy and long-form descriptions to ensure maximum readability against the high-contrast background. All labels and technical data should utilize uppercase styling and increased letter spacing to mimic the look of engraved serial numbers or cockpit dials.

## Layout & Spacing
The layout follows a **Fixed Grid** model based on a 12-column system. It prioritizes wide horizontal margins to maintain a minimalist, "premium" feel. Spacing is governed by a 4px base unit, ensuring all elements align with mathematical precision. 

Content blocks are arranged in high-contrast clusters, leaving significant negative space between sections to emphasize the "floating" nature of the glass components. Data displays should use a modular grid, with tight internal spacing (8px-12px) to keep related metrics grouped like a cockpit instrument cluster.

## Elevation & Depth
Depth is achieved through **Glassmorphism** and light-based hierarchy rather than traditional shadows.
- **Level 1 (Base):** Deep Black background.
- **Level 2 (Cards):** Semi-transparent black (15-20% opacity) with a 20px-40px backdrop blur. Borders are 1px thick, using a gradient of Titanium Grey to create a "top-down" lighting effect.
- **Level 3 (Interactive):** Active states use an **International Orange glow**. This is an outer shadow with 0px offset and a 15px-25px blur, simulating an emissive light source.
- **Level 4 (Overlays):** Floating elements use high-contrast white hairlines (10% opacity) to define edges against the black void.

## Shapes
The shape language mirrors the Apple Watch Ultra hardware—predominantly "Squircle" (smoothly rounded rectangles). Primary cards and buttons use a **1.5rem (24px)** radius for a modern, friendly-yet-technical feel. Small data chips and secondary buttons use a **0.5rem (8px)** radius to look like physical keys on a device. All lines and stroke weights should be consistent at 1px or 1.5px to maintain the "precision instrument" aesthetic.

## Components

### Buttons & CTAs
- **Primary Button:** Solid International Orange background, black text. On hover, apply an orange outer glow and scale slightly (1.02x).
- **Secondary Button:** Transparent background with a 1.5px Titanium Grey border. Text is White.
- **Tertiary/Ghost:** Monospaced label with a small orange dot icon to the left.

### Cards
- **Feature Cards:** Use the glassmorphism style (backdrop blur, subtle border). Headlines inside cards should be Space Grotesk.
- **Data Displays:** Small, modular boxes with a thin grid-line separator. Values are displayed in high-contrast White or Orange.

### Navigation & Progress
- **Global Nav:** Minimalist, floating bar at the top with a heavy backdrop blur.
- **Circular Progress:** Modeled after the watch's Activity rings, using thin 2px strokes and International Orange for the active segment.

### Micro-Interactions
- Elements should "click" into place with high-speed, low-damping transitions (cubic-bezier 0.2, 1, 0.3, 1). 
- Hovering over data points should trigger a subtle brightness increase or a faint "radar pulse" effect.