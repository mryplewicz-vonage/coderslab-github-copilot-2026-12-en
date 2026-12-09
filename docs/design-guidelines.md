# Design Guidelines

Design system extracted from [coderslab.com/en](https://coderslab.com/en) via live browser inspection.

- **Machine-readable tokens:** [design-tokens.json](../assets/design-tokens.json)
- **Visual reference screenshot:** [homepage.png](../assets/homepage.png)
- **Brand assets:** [logo.svg](../assets/logo.svg), [favicon.svg](../assets/favicon.svg)

---

## 1. Visual Identity & Principles

The interface pairs a **high-contrast dark charcoal header (`#2a3030`)** with **crisp white content surfaces (`#ffffff`)** and **warm brand gold (`#faba20`)** for primary calls to action and highlights. Interactive controls favor **pill-shaped radii (`25px`–`40px`)** while content containers use **soft `10px` rounded corners** with subtle `1px` neutral borders rather than heavy drop shadows.

---

## 2. Color Palette

### Brand & Accent

| Token | Hex / Value | Usage |
| --- | --- | --- |
| `color.brand.primary` | `#faba20` | Primary CTA button fill, active borders, key highlights |
| `color.brand.primaryHover` | `#f7b52f` | Hover/active state for primary gold elements |
| `color.brand.primaryWordmark` | `#ffa81d` | Brand wordmark amber accent |
| `color.brand.dark` | `#2a3030` | Header, dark secondary CTAs, primary text |
| `color.brand.darkHeader` | `rgba(42, 48, 48, 0.98)` | Sticky top navigation bar background |
| `color.brand.accentInfo` | `#69ccea` | Secondary informational highlight |

### Surfaces & Text

| Token | Hex / Value | Usage |
| --- | --- | --- |
| `color.surface.page` | `#ffffff` | Default page and card background |
| `color.surface.subtle` | `#f3f3f3` | Alternating subtle section background |
| `color.text.primary` | `#2a3030` | Headings and primary body copy on light surfaces |
| `color.text.secondary` | `#4d4d4f` | Supporting copy and form input text |
| `color.text.muted` | `#606060` | Captions, metadata, helper text |
| `color.text.inverse` | `#ffffff` | Text on `#2a3030` headers, buttons, and hero banners |

### Borders

| Token | Hex / Value | Usage |
| --- | --- | --- |
| `color.border.subtle` | `#eeeeee` | Card borders |
| `color.border.default` | `#ebebeb` | Dividers and section separators |
| `color.border.input` | `#d7d7d7` | Default input borders |
| `color.border.accent` | `#faba20` | Highlighted buttons, carousel arrows, active states |
| `color.border.inverse` | `#ffffff` | Outline button border on dark backgrounds |

### Accessibility Note
- Use `#2a3030` text on `#faba20` primary CTA buttons (high contrast). Avoid white text on `#faba20` for body/small labels; reserve `#2a3030` on gold for WCAG AA compliance.
- Use `#ffffff` text on `#2a3030` header and dark CTA surfaces.

---

## 3. Typography

- **Headings & UI controls:** `Ubuntu, sans-serif` (weights `400`, `500`, `600`, `700`)
- **Body copy & inputs:** `"Open Sans", sans-serif` (weight `400`, base `16px`)

| Role | Font Family | Size | Weight | Line Height |
| --- | --- | --- | --- | --- |
| Hero / H1 / H2 | `Ubuntu` | `36px` | `500` | `1.1` |
| H3 | `Ubuntu` | `24px` | `600` | `1.1` |
| H4 | `Ubuntu` | `20px` | `700` | `1.1` |
| Body | `Open Sans` | `16px` | `400` | `1.5` |
| Nav link | `Ubuntu` | `14px` | `400` | `1.4` |
| Primary CTA | `Ubuntu` | `18px` | `600` | `1.2` |
| Small / Outline CTA | `Ubuntu` | `14px` | `400` | `1.2` |
| Form input | `Open Sans` | `14px` | `400` | `1.4` |

---

## 4. Spacing, Radii & Elevation

- **Base spacing scale:** `4px`, `8px`, `16px`, `24px`, `32px`, `40px`
- **Header height:** `51px`
- **Section padding:** `40px` horizontal / `20px–40px` vertical
- **Border radii:**
  - Cards: `10px` (`10px 10px 0 0` for top media headers)
  - Form inputs: `25px` (pill inputs)
  - Buttons: `40px` (pill CTAs)
  - Circular icon controls: `50%`
- **Shadows:** Flat by default (`none`) with `1px solid #eeeeee` borders; use `0 0 90px 0 rgba(0, 0, 0, 0.16)` sparingly for floating modals/overlays.

---

## 5. Core Components

### Top Navigation Bar
- Full-width dark bar (`rgba(42, 48, 48, 0.98)`), height `51px`.
- Brand logo aligned left (`120px × 30px`), white `Ubuntu 14px` navigation links in the center/left, and an outline pill CTA (`1px solid #ffffff`, radius `40px`, height `31px`) aligned right.

### Buttons
- **Primary CTA:** Background `#faba20`, text `#2a3030`, border `1.6px solid #faba20`, radius `40px`, padding `12px 30px`, min-height `50px`, `Ubuntu 18px 600`.
- **Secondary Dark CTA:** Background `#2a3030`, text `#ffffff`, radius `40px`, padding `12px 40px`, min-height `50px`, `Ubuntu 18px 600`.
- **Outline Light CTA (on dark surfaces):** Transparent background, text `#ffffff`, border `1px solid #ffffff`, radius `40px`, padding `0 20px`, min-height `31px`, `Ubuntu 14px 400`.

### Cards
- White background (`#ffffff`), `1px solid #eeeeee` border, `10px` border radius, no default drop shadow.

### Form Inputs
- White background (`#ffffff`), text `#4d4d4f`, `1px solid #d7d7d7` border, `25px` pill border radius, padding `12px 12px 12px 24px`, `14px` font size, min-height `37px`.
- Focus ring should use `#faba20` or `#2a3030` outline for keyboard accessibility.
