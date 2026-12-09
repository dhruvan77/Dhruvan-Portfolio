---
name: Luminous Ivory & Daylight Spatial
colors:
  surface: '#f9f9f7'
  surface-dim: '#dadad8'
  surface-bright: '#f9f9f7'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f4f4f2'
  surface-container: '#eeeeec'
  surface-container-high: '#e8e8e6'
  surface-container-highest: '#e2e3e1'
  on-surface: '#1a1c1b'
  on-surface-variant: '#464555'
  inverse-surface: '#2f3130'
  inverse-on-surface: '#f1f1ef'
  outline: '#777587'
  outline-variant: '#c7c4d8'
  surface-tint: '#4d44e3'
  primary: '#3525cd'
  on-primary: '#ffffff'
  primary-container: '#4f46e5'
  on-primary-container: '#dad7ff'
  inverse-primary: '#c3c0ff'
  secondary: '#4648d4'
  on-secondary: '#ffffff'
  secondary-container: '#6063ee'
  on-secondary-container: '#fffbff'
  tertiary: '#313ba4'
  on-tertiary: '#ffffff'
  tertiary-container: '#4a55be'
  on-tertiary-container: '#d7d8ff'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#e2dfff'
  primary-fixed-dim: '#c3c0ff'
  on-primary-fixed: '#0f0069'
  on-primary-fixed-variant: '#3323cc'
  secondary-fixed: '#e1e0ff'
  secondary-fixed-dim: '#c0c1ff'
  on-secondary-fixed: '#07006c'
  on-secondary-fixed-variant: '#2f2ebe'
  tertiary-fixed: '#e0e0ff'
  tertiary-fixed-dim: '#bdc2ff'
  on-tertiary-fixed: '#000767'
  on-tertiary-fixed-variant: '#2f3aa3'
  background: '#f9f9f7'
  on-background: '#1a1c1b'
  surface-variant: '#e2e3e1'
typography:
  display-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 40px
    fontWeight: '600'
    lineHeight: 48px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 28px
    fontWeight: '600'
    lineHeight: 36px
    letterSpacing: -0.015em
  headline-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 22px
    fontWeight: '600'
    lineHeight: 30px
    letterSpacing: -0.01em
  headline-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 18px
    fontWeight: '600'
    lineHeight: 26px
    letterSpacing: -0.005em
  body-lg:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
    letterSpacing: -0.005em
  body-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 22px
  body-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '400'
    lineHeight: 18px
  label-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.01em
  label-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.02em
  label-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 11px
    fontWeight: '600'
    lineHeight: 14px
    letterSpacing: 0.03em
rounded:
  sm: 0.5rem
  DEFAULT: 1rem
  md: 1.5rem
  lg: 2rem
  xl: 3rem
  full: 9999px
spacing:
  gutter: 1.5rem
  gutter-sm: 1rem
  margin: 2rem
  margin-sm: 1.25rem
  space-xs: 0.25rem
  space-sm: 0.5rem
  space-md: 0.75rem
  space-lg: 1.25rem
  space-xl: 2rem
---

## Brand & Style
This design system defines an ethereal, ultra-premium spatial canvas tailored for rich interaction with four intelligent 3D characters (Milo, Pip, Nori, and Tavi). It departs entirely from aggressive, high-contrast, cyberpunk tropes, embracing an architectural philosophy inspired by serene Scandinavian modernism, sun-drenched ivory daylight, and pure tactile restraint.

The aesthetic fuses **Minimalism** with subtle **Frosted Glassmorphism** and soft ambient light. The UI acts as a calm, unobtrusive lens sitting lightly above a physical daylight-filled room. Elements appear weightless, floating with soft volumetric depth, pill silhouettes, and delicate translucent refractions. Negative space is abundant and deliberate, letting personality and voice interaction remain central while functional controls exist as tranquil, polished instruments.

## Colors
The palette is grounded in warm, breathable daylight neutrals accented by precise, luminous violet-blue tones.

- **Primary (`#4F46E5`) & Secondary (`#6366F1`)**: Used exclusively for live presence, voice reactivity pulses, speaking waveforms, active selections, and state highlights.
- **Tertiary (`#818CF8`)**: Reserved for delicate gradient ramps, glowing focal highlights, and focus halos around voice triggers.
- **Surface & Canvas Architecture**:
  - Base canvas: `#F8F8F6` (Warm Alabaster / Sun-warmed Ivory)
  - Surface elevations: Translucent milky white layers (`rgba(255, 255, 255, 0.72)` to `rgba(255, 255, 255, 0.94)`) combined with high-diffusion backdrop blurs.
  - Borders & Outlines: Whispering translucent borders (`rgba(255, 255, 255, 0.85)` top light-catch edge; `rgba(226, 226, 220, 0.45)` ambient seam).
- **Text & Semantics**:
  - Primary text: `#1E1F24` (Warm charcoal for comfortable reading contrast).
  - Secondary text: `#676A75` (Muted soft slate).
  - Subtle text: `#9A9DA8` (Metadata, timestamps, passive hints).

## Typography
Typography is paired to provide human warmth, modern digital clarity, and seamless legibility.

- **Plus Jakarta Sans** is leveraged for display titles, companion identity tags, button labels, and system status indicators. Its gentle geometric curves mirror the friendly, approachable demeanor of the characters.
- **Inter** provides effortless mechanical clarity for spoken dialogue bubbles, interaction logs, transcriptions, and continuous reading.
- Rhythmic line-heights prevent dense visual tension, supporting the airy, spacious atmosphere of the virtual room.

## Layout & Spacing
The layout adheres to a contextual, float-overlay grid designed to accommodate spatial characters and real-time conversation overlays without masking the scene.

- **Main Viewport Shell**: Left floating vertical rail (navigation & settings), top-right context pill (live ambient status), and a bottom-centered floating voice orb stage.
- **Companion Viewport**: An uncluttered spatial area occupying 70-80% of horizontal viewport width, retaining clear sightlines across all companion figures.
- **Dynamic Anchoring**: Character dialogue bubbles anchor dynamically above the active speaker with upward or downward pointer nudges, keeping speech direct and personal.
- **Responsive Adaptations**:
  - **Desktop / Wide Tablet**: Left-docked glass pill rail, free-floating conversational dialogue cards, bottom voice orb.
  - **Mobile**: The rail transitions to a bottom segmented dock; dialogue bubbles collapse to a top-anchored conversational stream card to preserve character visibility.

## Elevation & Depth
Elevation is rendered through soft natural daylight physics rather than heavy dark drop shadows or structural black strokes:

- **Backdrop Diffusion**: Surfaces use 16px to 32px backdrop Gaussian blurs with high-translucency white washes (`rgba(255, 255, 255, 0.75)` to `rgba(255, 255, 255, 0.90)`).
- **Sunlight Ambient Shadow**: Long, soft, warm-tinted shadows replicating natural sunlight filtering into a pristine room:
  - Low Elevation (Buttons, Status Badges): `0 4px 16px -2px rgba(80, 75, 70, 0.04), 0 2px 6px -1px rgba(80, 75, 70, 0.02)`
  - Medium Elevation (Speech Bubbles, Rails, Dock): `0 12px 32px -4px rgba(80, 75, 70, 0.06), 0 4px 12px -2px rgba(80, 75, 70, 0.03)`
  - Active Voice Node (Hero Mic): Multi-layer radial indigo bloom with `0 0 36px 6px rgba(99, 102, 241, 0.22), 0 16px 40px -4px rgba(79, 70, 229, 0.18)`
- **Glass Rim Lights**: Hairline 1px border using linear gradient (`rgba(255, 255, 255, 0.9)` at top-left fading to `rgba(215, 215, 210, 0.25)` at bottom-right), simulating an overhead daylight highlight.

## Shapes
The design embraces complete pill-shaped harmony (`roundedness: 3`). All interactive overlays, status monitors, voice inputs, and speech bubbles adopt hyper-smooth continuous radii (`9999px` / full pill on atomic elements, `24px` to `32px` on composite dialogue cards). 

Corners never present harsh intersections; sharp geometric right angles are strictly eliminated to complement organic human conversation and character warmth.

## Components

### Speech Dialogue Bubbles
- Translucent milky white card (`rgba(255, 255, 255, 0.88)`, `backdrop-filter: blur(24px)`).
- Border: 1px subtle white glass reflection.
- Left content: Circular 36px companion avatar thumbnail with soft ring badge.
- Center content: Speaker name in `label-lg` (`Plus Jakarta Sans`), dialogue body in `body-md` (`Inter`).
- Right content: Mini dynamic audio frequency visualizer bars pulsing with primary `#4F46E5`.

### Center Voice Action Sphere ("Tap to Speak")
- Large circular trigger button (68px diameter) wrapped in a translucent glass nesting saucer (104px diameter).
- Center core: Vibrant gradient fill (`#6366F1` to `#4F46E5`) with a crisp white microphone glyph.
- Ambient wave: Concentric micro-rings animating with listening amplitude.
- Base text: Subdued `label-md` "Tap to Speak" floating centered below the halo.

### Floating Navigation Rail
- Vertical pill container pinned with safe margin to screen edge.
- Subtle frosted surface with 1px luminous edge.
- System icons (Home, History, Settings) rendered in warm charcoal (`#45474F`), transitioning to an enclosed circular indigo tint on active hover or selection.

### Status & Presence Badges
- Compact horizontal pill capsules.
- Real-time animated audio wave icon on the left, followed by concise state label ("Listening...", "Pip thinking...").
- Right-side glowing micro-dot indicating connection health.

### Character Selector Dock
- Compact bottom-left floating horizontal glass bar holding 32px circular portrait chips of Milo, Pip, Nori, and Tavi.
- Active speaker chip receives a refined 2px `#6366F1` outline with a gentle elevated scale (`scale-105`).