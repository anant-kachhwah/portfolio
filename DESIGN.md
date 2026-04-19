# Design System Document: High-End Editorial Portfolio

## 1. Overview & Creative North Star: The Digital Curator
This design system is built to dismantle the "generic portfolio" trope. Our Creative North Star is **"The Digital Curator"**—an aesthetic that blends the raw, unapologetic impact of Neo-Brutalism with the refined restraint of elite minimalism. 

We are moving away from the rigid, grid-locked structures seen in basic templates. Instead, we use intentional asymmetry, massive typographic scales, and high-contrast tonal layering to create a mobile experience that feels like a premium physical monograph. This system leverages deep charcoal depths and electric accents to guide the user’s eye through a narrative, rather than a list of projects.

## 2. Colors: Depth in the Void
The palette is centered on a monochromatic charcoal foundation, allowing the electric indigo (`primary`) and neon teal (`secondary`) to act as functional beacons.

### The "No-Line" Rule
**Explicit Instruction:** Designers are prohibited from using 1px solid borders to define sections or content blocks. Layout boundaries must be defined solely through background color shifts. For instance, a section utilizing `surface_container_low` (#131315) sitting against the main `background` (#0e0e10) provides enough distinction for the eye without creating the visual clutter of a line.

### Surface Hierarchy & Nesting
Treat the UI as a series of physical layers. Use the surface-container tiers to create "nested" depth:
*   **Base Layer:** `surface` (#0e0e10).
*   **Content Sections:** `surface_container_low` (#131315) or `surface_container` (#19191c).
*   **Elevated Interacts:** `surface_container_high` (#1f1f22) for elements that require immediate focus.
*   **Nesting Logic:** An inner card should always be one tier higher or lower than its parent container to signify relationship and importance.

### The "Glass & Gradient" Rule
To elevate the "Minimalist" side of the style, use Glassmorphism for floating elements (like navigation bars or hovering action buttons). 
*   **Implementation:** Use semi-transparent variants of `surface_container_highest` with a `backdrop-blur` (16px–24px).
*   **Signature Textures:** For primary CTAs, do not use flat fills. Apply a subtle linear gradient from `primary` (#a4a5ff) to `primary_container` (#9596ff) at a 135-degree angle to add "soul" and dimension.

## 3. Typography: The Editorial Voice
This system relies on the "friction" between a sophisticated serif and a technical sans-serif.

*   **Display & Headlines (Noto Serif):** These are your "Art Director" moments. Use `display-lg` and `headline-lg` to break the layout. Don't be afraid to let headers overlap container edges slightly to embrace the Neo-Brutalist influence.
*   **Body & Titles (Manrope):** This is your functional workhorse. Use `body-lg` for project descriptions to ensure maximum legibility against the dark `surface`.
*   **Labeling:** Use `label-md` in all-caps with increased letter-spacing (0.05rem) for metadata or category tags, utilizing the `secondary` (#26fedc) color to pierce the dark background.

## 4. Elevation & Depth: Tonal Layering
We do not use structural lines; we use light and shadow to imply existence.

*   **The Layering Principle:** Stacking `surface_container_lowest` (#000000) cards on a `surface_container` (#19191c) background creates a "sunken" effect, while `surface_bright` (#2c2c2f) creates a "raised" effect.
*   **Ambient Shadows:** When an element must "float" (e.g., a modal or a floating action button), use a shadow with a 32px blur and 6% opacity. The shadow color must be a tinted version of `on_surface` (#f6f3f5) rather than pure black, mimicking a soft glow rather than a heavy drop shadow.
*   **The "Ghost Border" Fallback:** If a container lacks contrast on specific screens, use a "Ghost Border." This is a 1px stroke using the `outline_variant` (#48474a) at 15% opacity. Never use 100% opacity for borders.

## 5. Components

### Buttons
*   **Primary:** High roundedness (`full`). Fill: `primary` (#a4a5ff). Text: `on_primary` (#1400a2). Use for the main call to action.
*   **Secondary (Brutalist):** Roundedness `md` (0.75rem). Fill: `transparent`. Border: 1px "Ghost Border". Text: `secondary` (#26fedc).
*   **Tertiary:** No background. `label-md` typography. Underline on hover/active only.

### Cards & Lists
*   **The Card Rule:** Forbid divider lines. Separate list items using vertical white space (use 24px or 32px gaps) or alternating background shifts between `surface` and `surface_container_low`.
*   **Project Cards:** Use `xl` (1.5rem) rounded corners. Background should be `surface_container_high`. Ensure image assets within cards have a `sm` (0.25rem) corner radius to create a "nested" visual language.

### Input Fields
*   **State:** Use `surface_container_lowest` for the field fill.
*   **Active State:** Instead of a heavy border, change the label color to `secondary` (#26fedc) and add a 2px bottom-bar in the same color.
*   **Error State:** Use `error` (#ff6e84) for the helper text and a subtle `error_container` glow behind the input.

### Signature Component: The "Perspective Tag"
For skills or categories, use Selection Chips with `full` roundedness. When active, use a gradient fill from `secondary` to `secondary_dim` with a soft `secondary` glow shadow (8% opacity).

## 6. Do's and Don'ts

### Do:
*   **Do** embrace negative space. The charcoal background is as important as the content.
*   **Do** use `display-lg` typography for single words or short phrases to create visual impact.
*   **Do** use `surface_tint` at low opacities (5-10%) over images to make them feel integrated into the dark UI.

### Don't:
*   **Don't** use pure white (#FFFFFF) for body text. Use `on_surface` (#f6f3f5) to prevent eye strain on dark OLED mobile screens.
*   **Don't** use standard "Material Design" shadows. If it looks like a default shadow, it’s too heavy.
*   **Don't** use sharp 90-degree corners. Even the most "Brutalist" elements should have at least the `sm` (0.25rem) radius to maintain the "High-End" feel.