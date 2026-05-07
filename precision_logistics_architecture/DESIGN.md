---
name: Precision Logistics Architecture
colors:
  surface: '#131315'
  surface-dim: '#131315'
  surface-bright: '#39393b'
  surface-container-lowest: '#0e0e10'
  surface-container-low: '#1c1b1d'
  surface-container: '#201f22'
  surface-container-high: '#2a2a2c'
  surface-container-highest: '#353437'
  on-surface: '#e5e1e4'
  on-surface-variant: '#c2c6d6'
  inverse-surface: '#e5e1e4'
  inverse-on-surface: '#313032'
  outline: '#8c909f'
  outline-variant: '#424754'
  surface-tint: '#adc6ff'
  primary: '#adc6ff'
  on-primary: '#002e6a'
  primary-container: '#4d8eff'
  on-primary-container: '#00285d'
  inverse-primary: '#005ac2'
  secondary: '#c6c6c7'
  on-secondary: '#2f3131'
  secondary-container: '#454747'
  on-secondary-container: '#b4b5b5'
  tertiary: '#ffb786'
  on-tertiary: '#502400'
  tertiary-container: '#df7412'
  on-tertiary-container: '#461f00'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#d8e2ff'
  primary-fixed-dim: '#adc6ff'
  on-primary-fixed: '#001a42'
  on-primary-fixed-variant: '#004395'
  secondary-fixed: '#e2e2e2'
  secondary-fixed-dim: '#c6c6c7'
  on-secondary-fixed: '#1a1c1c'
  on-secondary-fixed-variant: '#454747'
  tertiary-fixed: '#ffdcc6'
  tertiary-fixed-dim: '#ffb786'
  on-tertiary-fixed: '#311400'
  on-tertiary-fixed-variant: '#723600'
  background: '#131315'
  on-background: '#e5e1e4'
  surface-variant: '#353437'
typography:
  display:
    fontFamily: Inter
    fontSize: 36px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  h1:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.3'
    letterSpacing: -0.01em
  h2:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: '600'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  body-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: '1.5'
  label-md:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1'
    letterSpacing: 0.05em
  mono-data:
    fontFamily: ui-monospace
    fontSize: 13px
    fontWeight: '400'
    lineHeight: '1.4'
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 4px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 32px
  gutter: 20px
  margin: 24px
---

## Brand & Style

This design system is engineered for high-stakes enterprise logistics environments where clarity and speed of data consumption are paramount. The brand personality is clinical, authoritative, and high-performance. 

The design style utilizes a **Modern Corporate** approach with a focus on high-contrast accessibility. It avoids decorative clutter in favor of structural integrity and functional density. By utilizing a deep Zinc-950 base, the interface minimizes eye strain during extended monitoring sessions, while crisp white and corporate blue accents direct the user's attention to critical path actions and status changes.

## Colors

The palette is anchored in a monochromatic "Zinc" scale to establish a sophisticated dark environment. 

- **Background (Zinc-950):** The foundation of the application, providing a true-dark canvas.
- **Surface (Zinc-900):** Used for cards and containers to create a subtle lift from the background.
- **Primary (Blue-500):** A vibrant, high-vis blue used exclusively for primary actions, progress indicators, and active states.
- **Secondary (White):** Used for maximum legibility of primary headings and high-priority toggle states.
- **Borders (Zinc-800/700):** Critical for defining structure in a dark UI. Borders should be thin and consistent.
- **Success/Warning/Destruction:** Standard utility colors (Emerald, Amber, Rose) are desaturated slightly to prevent "vibration" against the dark background.

## Typography

This design system exclusively employs **Inter** for its neutral, systematic aesthetic and exceptional legibility in data-heavy contexts. 

- **Hierarchy:** Use White (Zinc-50) for headlines and Primary Blue for specific links. Secondary body text should drop to Zinc-400 to maintain visual hierarchy.
- **Logistics Data:** For tracking numbers, VINs, or coordinates, use a monospaced font-stack to ensure character alignment and readability.
- **Labels:** Small caps or uppercase with increased tracking should be used for table headers and section labels to distinguish them from interactive content.

## Layout & Spacing

The layout utilizes a **12-column fluid grid** with fixed gutters of 20px. 

- **Density:** As a logistics dashboard, the design system favors "Comfortable Density." White space is used as a structural tool to group related data without overwhelming the user.
- **Sidebar:** A fixed 64px (collapsed) to 240px (expanded) minimal sidebar sits on the left.
- **Consistency:** All component padding should follow the 4px base unit (e.g., 8px internal card padding, 16px external margin).

## Elevation & Depth

Depth is conveyed through **Tonal Layering** and **Low-Contrast Outlines** rather than heavy shadows.

- **Level 0:** Zinc-950 (Main canvas).
- **Level 1:** Zinc-900 (Cards and main containers).
- **Level 2:** Zinc-800 (Dropdowns, modals, and hovered states).
- **Outlines:** Every card and interactive element must have a 1px border. Use Zinc-800 for static elements and Zinc-700 or Primary Blue for interactive/active states.
- **Shadows:** Only used for floating elements like Modals and Tooltips. Shadows should be ultra-diffused: `0px 10px 30px rgba(0,0,0,0.5)`.

## Shapes

The shape language is **Soft (0.25rem)**. This provides a professional, "to-the-edge" feel that maximizes screen real estate while feeling modern.

- **Standard Radius:** 4px for buttons, inputs, and small chips.
- **Large Radius:** 8px for cards and major container sections.
- **Circular:** Used only for status pips or notification badges.

## Components

- **Buttons:** Primary buttons are Solid Blue with White text. Secondary buttons are Ghost-style with Zinc-800 borders and White text.
- **Cards:** Background is Zinc-900, border is 1px Zinc-800. Headers should have a subtle bottom-border to separate title from content.
- **Tables:** Rows must have 1px horizontal dividers (Zinc-800). No vertical dividers. Hover states should highlight the entire row in Zinc-800. Columns containing numbers should be right-aligned.
- **Sidebar:** Icons must be 1.5px or 2px stroke weight (thin). Active states are indicated by a 2px vertical blue line on the far left.
- **Dropdowns:** Use Zinc-800 backgrounds with Zinc-700 borders. Ensure high contrast between the dropdown surface and the card it sits upon.
- **Logistics Chips:** Status indicators (e.g., "In Transit", "Delayed") should use desaturated background tints with high-contrast text of the same hue.