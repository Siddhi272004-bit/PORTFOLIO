# Design System Strategy: The Cinematic Developer Editorial

## 1. Overview & Creative North Star
**Creative North Star: The Technical Aesthete**

This design system is built to bridge the gap between high-end editorial fashion and rigorous technical engineering. It rejects the "Bootstrap" aesthetic of boxes and borders in favor of a cinematic, immersive experience. The goal is to present code as craft and the developer as a curator. 

To break the "template" look, we employ **Intentional Asymmetry**. Layouts should avoid perfect centering; instead, use large typographic displacements (e.g., a heading shifted to the left with body text tucked into the bottom right) to create a sense of movement. We lean into high-contrast typography scales—pairing massive, delicate serifs with tiny, utilitarian mono-spaced labels—to establish an authoritative yet sophisticated hierarchy.

## 2. Colors & Surface Philosophy
The palette is rooted in deep obsidian tones, punctuated by a "Sunlight Gold" that feels like a spotlight in a dark theater.

### The "No-Line" Rule
**Explicit Instruction:** Designers are prohibited from using 1px solid borders for sectioning or containment. 
Boundaries must be defined solely through background color shifts. A section should transition from `surface` (#141312) to `surface-container-low` (#1c1c1a) to signify a change in context. This creates a "soft" transition that feels premium rather than mechanical.

### Surface Hierarchy & Nesting
Treat the UI as a series of physical layers. Use the surface-container tiers to create nested depth:
*   **Base:** `surface` (#141312)
*   **Floating Cards:** `surface-container-lowest` (#0e0e0d) to create a "sunken" effect or `surface-container-high` (#2a2a28) for a "lifted" effect.
*   **The "Glass & Gradient" Rule:** For floating elements (like a sticky navigation or a floating code snippet), use semi-transparent `surface-variant` with a 20px `backdrop-blur`. 
*   **Signature Textures:** Main CTAs or Hero backgrounds should use a subtle radial gradient: `primary` (#e6c364) transitioning into `primary_container` (#c9a84c) at a 45-degree angle to provide "soul" and metallic depth.

## 3. Typography: The Tension of Two Worlds
The typography system relies on the friction between the organic `notoSerif` and the mechanical `spaceGrotesk`.

*   **Display & Headlines (`notoSerif`):** Used for storytelling, project titles, and personal statements. These should be set with tight letter-spacing and generous line-height to evoke a high-end magazine feel.
*   **Body & Labels (`spaceGrotesk`):** Used for technical descriptions, code snippets, and metadata. This font brings the "developer edge." Use `label-sm` (0.6875rem) in all-caps with 0.1rem letter-spacing for category tags.
*   **Visual Hierarchy:** The massive jump from `display-lg` (3.5rem) to `body-md` (0.875rem) is intentional. It forces the eye to recognize the importance of the narrative before diving into the technical details.

## 4. Elevation & Depth
In this system, depth is felt, not seen. We avoid the "material" look of heavy drop shadows.

*   **Tonal Layering:** Instead of a shadow, place a `surface-container-lowest` card on a `surface-container-low` section. The subtle 2% difference in lightness is enough to create a sophisticated, natural lift.
*   **Ambient Shadows:** If a floating effect is required (e.g., a modal), use a shadow with a blur of 64px, an opacity of 6%, and a color tinted with `primary` (#e6c364) rather than black.
*   **The "Ghost Border":** If accessibility requires a container boundary, use the `outline-variant` token (#4d4637) at **15% opacity**. It should be barely perceptible, appearing only as a "glint" of light on an edge.
*   **Soft Glows:** Apply a low-opacity `primary` outer glow (15-20px blur) to active states or key metrics to simulate a cinematic lens flare.

## 5. Components

### Buttons
*   **Primary:** Solid `primary` (#e6c364) background with `on-primary` (#3d2e00) text. No rounded corners (`0px`). High-contrast, sharp edges.
*   **Secondary:** Ghost style. No background, `0.5px` Ghost Border (at 20% opacity), `primary` text.
*   **Tertiary:** Underlined `spaceGrotesk` text with a 1px offset underline that animates (expands from center) on hover.

### Inputs & Text Fields
*   **Style:** Minimalist. Only a bottom border using `outline-variant`. 
*   **Focus State:** The bottom border transforms into a `primary` color with a subtle 4px soft glow beneath it. Labels should use `label-md` and sit above the field in `on-surface-variant`.

### Cards & Lists
*   **Forbid Dividers:** Do not use lines to separate items. 
*   **The Spacing Rule:** Use `spacing-8` (2.75rem) or `spacing-10` (3.5rem) to separate list items. The whitespace is the divider.
*   **Hover Interaction:** On hover, a card's background should shift from `surface` to `surface-container-low`, and the text color should shift from `on-surface` to `primary`.

### Navigation (The "Curator" Bar)
*   A floating, narrow bar using the "Glassmorphism" rule. Use `surface-container-lowest` at 80% opacity with a heavy blur. Position it asymmetrically (e.g., bottom-left or top-right) rather than the standard top-center.

## 6. Do's and Don'ts

### Do:
*   **Embrace the Void:** Use the maximum spacing values (`spacing-24`) between major portfolio sections to create an editorial "breathing room."
*   **Layer Content:** Allow images of code or UI to slightly overlap header text to create a 3D, layered effect.
*   **Use Mono for Data:** Always use `spaceGrotesk` for numbers, dates, and technical specs.

### Don't:
*   **No Rounded Corners:** Never use `border-radius`. Everything must be sharp, architectural, and precise (`0px`).
*   **No Standard Grids:** Avoid 3-column "feature" rows. Instead, try a large 2/3 width image paired with a 1/3 width vertical text block.
*   **No Pure Black:** Avoid `#000000`. Use the specified `surface` (#141312) to ensure the soft glows and depth layers remain visible.
*   **No High-Contrast Borders:** Never use `outline` (#99907e) at 100% opacity for a box; it breaks the cinematic immersion.