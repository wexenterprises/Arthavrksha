# Design System Specification

## 1. Overview & Creative North Star: "The Monolith Editorial"
The North Star for this design system is **"The Monolith Editorial."** In the world of high-stakes financial services, noise is the enemy. We reject the "dashboard-itis" of cluttered fintech apps. Instead, we embrace a layout strategy that feels like a premium financial broadsheet: authoritative, spacious, and singular.

By utilizing **intentional asymmetry** and **massive white space (negative space)**, we create a "Monolithic" focal point on every screen. This isn't just minimalism—it's strategic isolation. We break the "template" look by avoiding the standard 12-column rigid grid; instead, we use high-contrast typography scales and varying surface tones to guide the eye toward a single, high-converting action.

---

## 2. Color Palette & Tonal Depth
Our palette is rooted in institutional stability. We use deep charcoal for authority and a "Rich Green" for kinetic energy.

### Core Tokens
- **Primary (Deep Charcoal):** `#1A1A2E` (The "ink" of the system)
- **Secondary (Rich Green):** `#2ECC71` (The "action" of the system)
- **Neutral (Off-White):** `#F8F9FA` (The "paper" of the system)

### The "No-Line" Rule
**Explicit Instruction:** Do not use 1px solid borders for sectioning. 
Structure is defined through background shifts, not lines. To separate a section, transition from `surface` (`#f8f9fa`) to `surface-container-low` (`#f3f4f5`). This creates an "architectural" boundary that feels sophisticated and expensive, rather than "boxed in."

### Surface Hierarchy & Nesting
Treat the UI as a series of stacked, premium paper sheets:
1.  **Base Layer:** `surface` (#f8f9fa) – The default canvas.
2.  **Sectioning:** `surface-container-low` (#f3f4f5) – To distinguish large content blocks.
3.  **Interaction Layer:** `surface-container-lowest` (#ffffff) – Reserved for primary cards or input areas to give them a natural "lift" against the off-white background.

---

## 3. Typography: The Voice of Authority
We use **Inter** exclusively. It is a typeface designed for clarity at small sizes and impact at large scales.

### Headline Strategy
All headlines (`display-lg` through `headline-sm`) must use **Bold or Semibold** weights with a **tight letter-spacing** (`-0.02em` to `-0.04em`). This "tightening" creates a dense, institutional block of text that commands attention.

### Body Strategy
`body-lg` and `body-md` use **Regular** weight with a **comfortable line-height** (minimum 1.6). This contrast between the "tight" headline and "airy" body text is the hallmark of premium editorial design.

| Level | Size | Weight | Tracking | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Display-LG** | 3.5rem | Bold | -0.04em | High-impact hero statements |
| **Headline-MD** | 1.75rem | Semibold | -0.02em | Section headers |
| **Body-LG** | 1rem | Regular | Normal | Primary reading / Financial data |
| **Label-MD** | 0.75rem | Medium | +0.02em | Metadata / Secondary caps |

---

## 4. Elevation & Depth: Tonal Layering
We move beyond shadows to achieve depth. This system relies on **Tonal Layering**.

*   **The Layering Principle:** Place a card with `surface-container-lowest` (#ffffff) onto a background of `surface` (#f8f9fa). The 2% shift in brightness is enough to signal hierarchy without visual clutter.
*   **The "Ghost Border" Fallback:** If a container requires further definition (e.g., in high-density data tables), use a `outline-variant` (#c8c5cd) at **15% opacity**. It should be felt, not seen.
*   **Ambient Shadows:** For floating elements (Modals/Dropdowns), use a shadow color tinted with the primary charcoal: `rgba(26, 26, 46, 0.06)` with a `48px` blur and `0px` spread. This mimics soft, natural studio lighting.

---

## 5. Components

### Buttons (The Kinetic Engine)
*   **Primary:** Solid `#2ECC71` (Secondary). Square corners with `DEFAULT` (0.25rem) radius. Text is `on-secondary` (#ffffff). No gradients.
*   **Secondary:** Solid `#1A1A2E` (Primary). Used for secondary actions that still require institutional weight.
*   **Tertiary:** Ghost style. Text-only using `primary` (#1A1A2E) with a subtle `surface-variant` hover state.

### Input Fields
*   **Style:** Minimalist underline or subtle background shift. 
*   **Default:** `surface-container-highest` (#e1e3e4) background with `md` (0.375rem) rounding.
*   **Focus State:** A 2px solid `primary` (#1A1A2E) bottom border. We avoid the "glowing blue" focus rings of generic systems.

### Cards & Lists
*   **Rule:** Forbid the use of divider lines. 
*   **Execution:** Use `spacing-8` (2.75rem) to separate list items or use alternating background shades (`surface` vs `surface-container-low`). This forces the designer to use white space as a functional tool.

### Specialized Financial Components
*   **Data Strips:** High-density rows for portfolio viewing. Use `body-md` for labels and `title-md` (Semibold) for values.
*   **Status Indicators:** Use small, solid circles of `#2ECC71` (Success) or `#ba1a1a` (Error). No icons—just pure color and typography.

---

## 6. Do’s and Don’ts

### Do:
*   **Do** use asymmetrical layouts (e.g., a 4-column text block offset against an 8-column empty space).
*   **Do** maximize the `spacing-24` (8.5rem) token for top/bottom padding on hero sections.
*   **Do** use "All Caps" for `label-sm` with slight letter-spacing for a legal/institutional feel.

### Don’t:
*   **Don’t** use decorative icons. Icons must only be used if they are functional (e.g., a "Close" 'X' or "Back" arrow).
*   **Don’t** use shadows to define cards; use background color shifts (`surface-container` tiers).
*   **Don’t** use "Fintech Blue." We stick to the Deep Charcoal and Rich Green to differentiate from the commodity market.
*   **Don't** use 100% black. Always use `primary` (#1A1A2E) to maintain the premium, "ink-like" quality.