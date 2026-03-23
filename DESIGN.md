```markdown
# Design System Specification: Industrial Editorial

## 1. Overview & Creative North Star: "The Urban Alchemist"
This design system is a digital extension of the Smithfield industrial aesthetic—where raw, historic Dublin grit meets the refined precision of third-wave coffee culture. We are moving away from the "template" look of local business sites toward a high-end, editorial experience.

**Creative North Star: The Urban Alchemist.** 
The interface should feel like a premium lifestyle magazine. We achieve this through **intentional asymmetry**, where text elements overlap high-quality imagery, and a heavy reliance on **tonal layering** rather than structural lines. The goal is to create a "digital sanctuary" that feels as cozy as an oak-paneled corner and as professional as a high-end roastery.

---

## 2. Colors & Surface Philosophy
The palette avoids the sterile whites of tech apps, opting instead for a "creamy off-white" (`surface`) and "deep charcoal" (`primary`) foundation, punctuated by "forest green" (`tertiary`) and "warm oak" (`secondary`).

### The "No-Line" Rule
**Explicit Instruction:** Do not use 1px solid borders to define sections. Traditional borders create a "boxed-in" feel that contradicts our artisanal vibe. 
*   **The alternative:** Define boundaries through background shifts. Place a `surface-container-low` section against a `surface` background to create a soft, sophisticated transition.

### Surface Hierarchy & Nesting
Treat the UI as physical layers of fine paper and wood. 
*   **Base:** `surface` (#fbf9f4)
*   **Low Importance:** `surface-container-low` (#f5f3ee)
*   **High Importance/Cards:** `surface-container-highest` (#e4e2dd)
By nesting a `surface-container-lowest` card inside a `surface-container-high` section, you create a sense of tactile depth without a single drop shadow.

### Signature Textures & Glassmorphism
To capture the "industrial-chic" vibe, use **Glassmorphism** for floating navigation bars or overlays. Use the `surface` color at 70% opacity with a `20px` backdrop-blur. 
*   **The Gradient Rule:** For hero sections or primary CTAs, use a subtle linear gradient from `primary` (#19211b) to `primary-container` (#2e3630). This adds "soul" and mimics the depth of a dark-roasted espresso.

---

## 3. Typography: The Editorial Voice
Our typography is a conversation between the heritage of Smithfield (Serif) and the efficiency of modern Dublin (Sans-Serif).

*   **Display & Headlines (Noto Serif):** These are our "hero" moments. Use `display-lg` for evocative, short phrases. The serif is characterful and bold—it should feel "inked" onto the page.
*   **Body & Labels (Manrope):** A clean, minimalist sans-serif that ensures readability against our tonal backgrounds. 
*   **Hierarchy Note:** Use `headline-sm` for subheaders in `secondary` (Oak) tones to inject warmth into text-heavy sections.

---

## 4. Elevation & Depth
We reject the heavy shadows of the 2010s. We use **Tonal Layering** to convey importance.

*   **Ambient Shadows:** If a card must "float" (e.g., a modal or a primary product feature), use an extra-diffused shadow: `box-shadow: 0 20px 40px rgba(27, 28, 25, 0.06);`. The shadow color is a tinted version of `on-surface`, never pure black.
*   **The Ghost Border:** If accessibility requires a stroke (e.g., in a high-glare environment), use the `outline-variant` token at 15% opacity. It should be felt, not seen.
*   **Layering Principle:** 
    1.  Background: `surface`
    2.  Content Block: `surface-container-low`
    3.  Interactive Element: `surface-container-lowest` (White)

---

## 5. Components

### Buttons
*   **Primary:** `primary` background with `on-primary` text. Use `xl` (0.75rem) rounded corners. For a premium touch, add a 2px inner-glow or a subtle gradient.
*   **Secondary (The Oak Button):** `secondary` background. Use this for "Add to Cart" or secondary conversions.
*   **Tertiary:** No background, `primary` text with an underline in `secondary_fixed_dim`.

### Cards & Lists
*   **The Rule of Zero Dividers:** Forbid the use of divider lines in product lists. Instead, use the `16` (5.5rem) spacing token to allow the content to breathe, or alternate background colors (`surface` to `surface-container-low`).
*   **Photography Integration:** Images should always use `lg` (0.5rem) or `xl` (0.75rem) corner radii. Overlap `headline-sm` text over image corners to break the grid.

### Input Fields
*   **Styling:** Use `surface-container-high` as the background with no border. On focus, transition the background to `surface-container-lowest` and add a `primary` "Ghost Border" at 20% opacity.

### Signature Component: The "Artisan Chip"
*   Use for coffee roast types or pastry allergens. 
*   **Style:** `tertiary_container` background with `on_tertiary_fixed` text. This forest-green-on-dark-green combo provides a sophisticated, professional accent.

---

## 6. Do’s and Don’ts

### Do:
*   **Do** embrace white space. Use the `20` (7rem) and `24` (8.5rem) spacing tokens for vertical section padding.
*   **Do** use asymmetrical layouts. A large image on the left with a `display-md` heading slightly overlapping its right edge creates a custom, high-end feel.
*   **Do** use `secondary` (Oak) tones for interactive elements like icons or text links to guide the user’s eye with warmth.

### Don’t:
*   **Don’t** use pure black (#000000). Always use `primary` (#19211b) for dark text and backgrounds to maintain the "Industrial Chic" softness.
*   **Don’t** use 100% opaque borders. They make the artisanal products feel like generic commodities.
*   **Don’t** overcrowd the viewport. If a user feels "busy," add more `surface` space. We are selling a "cozy" experience; the UI must reflect that calm.

---

*Director's Final Note: Remember, we are not building a dashboard. We are building a digital flagship store. Every pixel should feel as intentional as a perfectly poured latte art.*```