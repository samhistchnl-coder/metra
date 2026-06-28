---
name: MediLink
colors:
  surface: '#f8f9ff'
  surface-dim: '#ccdbf3'
  surface-bright: '#f8f9ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#eff4ff'
  surface-container: '#e6eeff'
  surface-container-high: '#dce9ff'
  surface-container-highest: '#d5e3fc'
  on-surface: '#0d1c2e'
  on-surface-variant: '#434655'
  inverse-surface: '#233144'
  inverse-on-surface: '#eaf1ff'
  outline: '#737686'
  outline-variant: '#c3c5d7'
  surface-tint: '#0352dd'
  primary: '#004bcc'
  on-primary: '#ffffff'
  primary-container: '#2a64ee'
  on-primary-container: '#f2f2ff'
  inverse-primary: '#b4c5ff'
  secondary: '#006c53'
  on-secondary: '#ffffff'
  secondary-container: '#74f6cd'
  on-secondary-container: '#007057'
  tertiary: '#535759'
  on-tertiary: '#ffffff'
  tertiary-container: '#6c6f71'
  on-tertiary-container: '#f1f3f5'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dbe1ff'
  primary-fixed-dim: '#b4c5ff'
  on-primary-fixed: '#00174c'
  on-primary-fixed-variant: '#003daa'
  secondary-fixed: '#77f9cf'
  secondary-fixed-dim: '#57dcb4'
  on-secondary-fixed: '#002117'
  on-secondary-fixed-variant: '#00513e'
  tertiary-fixed: '#e0e3e5'
  tertiary-fixed-dim: '#c4c7c9'
  on-tertiary-fixed: '#191c1e'
  on-tertiary-fixed-variant: '#444749'
  background: '#f8f9ff'
  on-background: '#0d1c2e'
  surface-variant: '#d5e3fc'
typography:
  display-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  headline-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
  body-lg:
    fontFamily: Atkinson Hyperlegible Next
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Atkinson Hyperlegible Next
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-md:
    fontFamily: Atkinson Hyperlegible Next
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.01em
  label-sm:
    fontFamily: Atkinson Hyperlegible Next
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
  headline-lg-mobile:
    fontFamily: Plus Jakarta Sans
    fontSize: 22px
    fontWeight: '600'
    lineHeight: 28px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 8px
  xs: 4px
  sm: 12px
  md: 16px
  lg: 24px
  xl: 32px
  container-margin-mobile: 16px
  container-margin-desktop: 40px
  gutter: 16px
---

## Brand & Style

The brand identity focuses on reliability, clinical precision, and compassionate care. It is designed for patients and caregivers who require a stress-free experience when managing complex medication schedules. The aesthetic follows a **Corporate / Modern** approach with subtle **Minimalist** influences, ensuring that the interface never feels overwhelming.

The emotional response should be one of "quiet confidence"—the UI acts as a silent partner in health. By utilizing soft edges and a spacious layout, the design system removes the "hospital" sterility and replaces it with a welcoming, digital-health environment. High legibility and clear visual hierarchy are prioritized to ensure the app is accessible to users with varying levels of digital literacy and physical ability.

## Colors

The palette is rooted in "Healing Blues" and "Vitality Greens." 
- **Primary (Blue):** Used for primary actions and brand presence. It conveys trust and stability.
- **Secondary (Mint):** Used for "Success" states, completion indicators, and health-positive feedback.
- **Tertiary (Soft Blue-Gray):** Used for background surfaces and card containers to reduce eye strain.
- **Neutral:** A range of warm grays used for body text and secondary information.
- **Semantic Colors:** Rose is reserved for missed doses or critical alerts, while Amber is used for low-stock reminders.

The default mode is **Light**, providing a clean, paper-like canvas that feels clinical yet fresh. Dark mode support should focus on maintaining high contrast ratios (minimum 4.5:1) for accessibility.

## Typography

This design system uses a dual-font strategy to balance personality with extreme readability.
- **Plus Jakarta Sans** is used for headlines. Its soft, rounded terminals feel approachable and modern, softening the professional tone.
- **Atkinson Hyperlegible Next** is used for all functional text, body copy, and labels. It is specifically designed to increase character recognition, which is critical when reading medication names and dosages.

**Accessibility Note:** Never go below 12px for any text. For users with vision impairments, ensure that body text maintains a generous line height (minimum 1.5x) to prevent "crowding" of information.

## Layout & Spacing

The layout follows a **Fluid Grid** model optimized for touch-first interaction. 
- **Mobile (Default):** A 4-column grid with 16px margins. Content is primarily stacked in cards.
- **Tablet/Desktop:** A 12-column grid. On larger screens, the layout shifts to a multi-pane view (e.g., Schedule on the left, Med Details on the right) to avoid excessively long line lengths.

We utilize an 8pt linear scale for all spacing. To ensure accessibility for elderly users or those with motor impairments, all interactive elements (buttons, toggles, list items) must maintain a minimum touch target of **44x44dp**. Generous white space between cards helps visually separate different times of day in the medication schedule.

## Elevation & Depth

Visual hierarchy is established through **Tonal Layers** and soft **Ambient Shadows**. 
- **Level 0 (Background):** Solid `#F8FAFC`. 
- **Level 1 (Cards):** Pure white `#FFFFFF` with a very soft, diffused shadow (10% opacity, 12px blur, 4px Y-offset). This "lifts" the medication cards off the canvas.
- **Level 2 (Modals/Popovers):** Higher elevation with a 15% opacity shadow and a 1px soft gray border (`#E2E8F0`) to ensure clear boundaries.

We avoid heavy blacks or harsh lines. The depth should feel "airy" and light, guiding the user's eye to the most important task: taking their medication.

## Shapes

The design system utilizes **Rounded** corners (`0.5rem` / `8px` base) to create a friendly, non-threatening environment. 
- **Cards & Inputs:** 8px radius.
- **Buttons:** 12px or fully rounded (pill-shaped) to distinguish them as primary interactive elements.
- **Icons:** Encapsulated in rounded-glass circles to denote status or category.

The rounded language extends to progress bars and pill-tracking indicators, reinforcing the "soft healthcare" aesthetic.

## Components

### Buttons
Primary buttons use the Primary Blue with white text. Secondary buttons use a light tint of the primary color with blue text. Large, clear labels are mandatory.

### Medication Cards
The central component of the design system. Includes:
- **Title:** Bold medication name.
- **Dosage:** Secondary gray text.
- **Iconography:** A distinct pill shape or color-coded glyph to help with visual identification.
- **Action:** A large "Mark as Taken" button or checkbox.

### Chips & Status Indicators
Used for "Morning", "Afternoon", and "Evening" filters. These use high-contrast text on a subtle background tint (e.g., Mint Green for "Taken").

### Input Fields
Large, accessible touch targets with 16px padding. Labels are always visible above the field (not as floating placeholders) to assist cognitive mapping.

### Progress Trackers
A horizontal pill-based progress bar at the top of the "Today" view, showing the percentage of daily medications completed.

### Navigation
A bottom navigation bar for PWA/Mobile users with clearly labeled icons (Home, Meds, Reports, Profile). On desktop, this shifts to a sidebar.