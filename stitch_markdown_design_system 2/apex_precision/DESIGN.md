---
name: Apex Precision
colors:
  surface: '#fbf9fb'
  surface-dim: '#dbd9db'
  surface-bright: '#fbf9fb'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f5f3f5'
  surface-container: '#efedef'
  surface-container-high: '#eae7ea'
  surface-container-highest: '#e4e2e4'
  on-surface: '#1b1b1d'
  on-surface-variant: '#44474d'
  inverse-surface: '#303032'
  inverse-on-surface: '#f2f0f2'
  outline: '#75777e'
  outline-variant: '#c5c6cd'
  surface-tint: '#515f78'
  primary: '#000000'
  on-primary: '#ffffff'
  primary-container: '#0d1c32'
  on-primary-container: '#76849f'
  inverse-primary: '#b9c7e4'
  secondary: '#5c5f62'
  on-secondary: '#ffffff'
  secondary-container: '#dee0e4'
  on-secondary-container: '#606366'
  tertiary: '#000000'
  on-tertiary: '#ffffff'
  tertiary-container: '#2b1701'
  on-tertiary-container: '#9f7d5b'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d6e3ff'
  primary-fixed-dim: '#b9c7e4'
  on-primary-fixed: '#0d1c32'
  on-primary-fixed-variant: '#39475f'
  secondary-fixed: '#e0e2e6'
  secondary-fixed-dim: '#c4c7ca'
  on-secondary-fixed: '#191c1f'
  on-secondary-fixed-variant: '#44474a'
  tertiary-fixed: '#ffdcbd'
  tertiary-fixed-dim: '#e7bf99'
  on-tertiary-fixed: '#2b1701'
  on-tertiary-fixed-variant: '#5d4124'
  background: '#fbf9fb'
  on-background: '#1b1b1d'
  surface-variant: '#e4e2e4'
  deep-navy: '#0A192F'
  platinum-gray: '#94A3B8'
  summit-blue: '#007AFF'
  success-green: '#10B981'
  status-critical: '#EF4444'
typography:
  display-lg:
    fontFamily: Hanken Grotesk
    fontSize: 48px
    fontWeight: '800'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Hanken Grotesk
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-lg-mobile:
    fontFamily: Hanken Grotesk
    fontSize: 24px
    fontWeight: '700'
    lineHeight: '1.2'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-sm:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '500'
    lineHeight: '1'
    letterSpacing: 0.05em
  stats-number:
    fontFamily: Hanken Grotesk
    fontSize: 18px
    fontWeight: '600'
    lineHeight: '1'
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 8px
  container-max: 1280px
  gutter: 24px
  margin-mobile: 16px
  section-gap: 80px
---

## Brand & Style

The design system is engineered to evoke the precision of high-end computing hardware. Drawing from the concept of "The Highest Peak," the aesthetic focuses on verticality, clarity, and uncompromising performance.

The visual style is **Corporate / Modern** with a **Minimalist** edge. It utilizes expansive white space to create a "Crispy White" atmosphere that highlights product photography. Subtle geometric motifs—specifically 45-degree angles and sharp, ascending lines—serve as a nod to the summit concept without cluttering the interface. The experience should feel like a premium laboratory or a high-end architectural firm: organized, elite, and technically superior.

## Colors

This design system uses a high-contrast palette to drive user focus. 

- **Deep Tech Navy Blue:** Used for headers, primary navigation, and core brand elements to establish trust and stability.
- **Sleek Platinum Gray:** Employed for secondary surfaces, borders, and disabled states, providing a metallic, modern feel.
- **Crispy White:** The primary background color to ensure the highest possible readability and a clean "out-of-box" product feel.
- **Summit Blue:** An accent color reserved for interactive triggers and indicators of peak performance or "In Stock" status.

Color application should be disciplined. Use the Deep Navy for heavy structural elements and the Summit Blue sparingly for calls to action.

## Typography

The typography strategy balances high-end marketing with technical specifications. 

- **Hanken Grotesk** (Headlines): Chosen for its sharp, contemporary geometry. It feels engineered and authoritative. 
- **Inter** (Body): Used for catalog descriptions and long-form content to provide maximum legibility across all hardware.
- **JetBrains Mono** (Labels/Specs): A monospaced font used specifically for technical data, SKU numbers, and hardware specifications to reinforce the "High-Tech" nature of the brand.

Scale typography aggressively to create hierarchy. Large display type should be used for hero banners, while small, monospaced labels should be used for technical spec grids.

## Layout & Spacing

The layout follows a **Fixed Grid** philosophy on desktop to maintain a premium, composed look. A 12-column grid is used for the Shop page, where 3 columns are reserved for the "Advanced Filtering Sidebar" and 9 columns for the "Product Grid."

Spacing follows an 8px linear scale. Large section gaps (80px+) are used to separate product categories on the homepage, creating a sense of "Summit" airiness. On mobile, margins compress to 16px, and the sidebar filter transforms into a full-screen modal to preserve touch-target integrity.

## Elevation & Depth

This design system avoids heavy shadows, favoring **Low-contrast outlines** and **Tonal layers**. 

- **Surface Tiers:** Backgrounds are white (#FFFFFF). Cards and input fields use a 1px border of Sleek Platinum Gray (#E5E7EB).
- **Active States:** When an item is hovered (e.g., a product card), apply a very soft, ambient shadow (10% opacity Deep Navy) to simulate the element lifting slightly toward the user.
- **Filtering Sidebars:** Use a subtle background tint (#F8FAFC) to differentiate the utility area from the main product canvas.

## Shapes

The shape language is **Soft (Level 1)**. In the tech-hardware world, sharp edges represent precision, while slight rounding (4px-8px) represents refined manufacturing. 

- **Buttons & Inputs:** Use a 4px (0.25rem) radius.
- **Product Cards:** Use a 8px (0.5rem) radius for the container, but keep internal images sharp-edged to mimic the look of silicon components.
- **Summit Indicators:** Use 45-degree angled "clipped corners" on decorative elements to reinforce the peak motif.

## Components

### Add to Cart Buttons
High-contrast primary buttons. Use Deep Tech Navy backgrounds with white text. For "Buy Now" or featured conversion points, use a Summit Blue accent.

### Technical Spec Tables
Use a zebra-stripe pattern with alternating Sleek Platinum and White rows. Use **JetBrains Mono** for all data values to emphasize technical accuracy. Labels should be right-aligned; values should be left-aligned.

### Product Grids
Cards must have a uniform height. Prices are displayed in Hanken Grotesk Bold. Include a small "Spec Badge" (e.g., "RTX 4090") in the top corner of the card using the monospaced label style.

### Advanced Filtering Sidebar
Use "Accordions" for filter categories (Price, Brand, CPU). Use a Sleek Platinum slider for price ranges. Ensure checkboxes are square and use the Summit Blue for the "checked" state.

### Stock Status Indicators
A small dot icon next to the stock text. 
- **In Stock:** Success Green.
- **Low Stock:** Amber.
- **Out of Stock:** Status Critical Red.