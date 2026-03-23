```markdown
# Design System Strategy: The Kinetic Minimalist

This design system is engineered for a high-end ride-hailing experience that prioritizes motion, clarity, and "frictionless luxury." By moving beyond the generic "app-grid" look, we leverage an editorial approach to layout—using generous whitespace as a structural element rather than a void. The goal is to make the user feel like they are being transitioned through space, not just clicking buttons.

---

## 1. Creative North Star: "The Kinetic Minimalist"
The interface must feel like a premium concierge service: silent, efficient, and sophisticated. We achieve this through **Organic Asymmetry** and **Tonal Depth**. Instead of boxing content into rigid rows, we use overlapping layers and shifting surface heights to guide the eye. The "Electric Green" is not a utility color; it is a "pathway" indicator, used only to signify progress and action.

---

## 2. Color & Surface Architecture
We utilize a sophisticated neutral palette to allow the map and the "Electric Green" (`primary`) to command attention.

### The "No-Line" Rule
**Explicit Instruction:** Do not use 1px solid borders for sectioning. Structural boundaries must be defined solely through background color shifts or tonal transitions.
- **Example:** A `surface-container-low` card sitting on a `surface` background provides all the definition needed.

### Surface Hierarchy & Nesting
Treat the UI as a series of physical layers. Use the following tokens to create "nested" depth:
- **Base Layer:** `surface` (#fcf9f8)
- **Secondary Sectioning:** `surface-container-low` (#f6f3f2)
- **Primary Content Cards:** `surface-container-highest` (#e4e2e2)
- **Interactive Floating Elements:** `surface-container-lowest` (#ffffff) with Glassmorphism.

### The "Glass & Gradient" Rule
To elevate the experience, floating action buttons and navigation bars should use **Glassmorphism**: 
- **Token:** `surface_container_lowest` at 80% opacity + 20px Backdrop Blur.
- **Signature Texture:** Use a subtle linear gradient on main CTAs: `primary` (#006d37) to `primary_container` (#6bfe9c) at a 135° angle. This adds "soul" and prevents the UI from looking flat or "templated."

---

## 3. Typography: The Editorial Voice
We use **Inter** for its mathematical precision. The hierarchy is designed to feel like a high-end magazine—bold, clear, and authoritative.

| Level | Token | Size | Tracking | Weight | Role |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Display** | `display-lg` | 3.5rem | -0.02em | 700 | Large "Where to?" prompts. |
| **Headline**| `headline-md`| 1.75rem| -0.01em | 600 | Page titles & Trip status. |
| **Title**   | `title-lg`   | 1.375rem| 0 | 500 | Vehicle types & Driver names. |
| **Body**    | `body-lg`    | 1rem | 0 | 400 | General info & addresses. |
| **Label**   | `label-md`   | 0.75rem | +0.05em | 600 | Micro-copy & Caps-headers. |

**Editorial Note:** Use `display-lg` for destination headers to create a sense of scale. Use `label-md` in all-caps for utility headers (e.g., "RECENT TRIPS") to provide a professional, structural anchor.

---

## 4. Elevation & Depth: Tonal Layering
Traditional shadows are often a crutch for poor layout. In this system, depth is achieved primarily through stacking surface-container tiers.

- **The Layering Principle:** Place a `surface-container-lowest` card on a `surface-container-low` section to create a soft, natural lift.
- **Ambient Shadows:** For floating map elements, use an extra-diffused shadow: `Y: 12px, Blur: 24px, Color: on_surface @ 6%`. This mimics natural ambient light rather than a digital drop shadow.
- **The "Ghost Border" Fallback:** If a border is required for accessibility (e.g., in high-sunlight environments), use `outline-variant` at **15% opacity**. Never use 100% opaque borders.

---

## 5. Signature Components

### Hero Action Buttons (Primary)
- **Background:** Gradient of `primary` to `primary_dim`.
- **Corner Radius:** `xl` (1.5rem) for a friendly, approachable feel.
- **Interaction:** On press, scale down to 97% to provide tactile feedback.

### Vehicle Selection Cards
- **Structure:** No borders. Use `surface-container-high` as the base.
- **Active State:** Change background to `primary_container` and add a `primary` "Ghost Border" at 20% opacity.
- **Spacing:** Use `spacing-4` (1.4rem) internal padding to ensure the car imagery has "room to breathe."

### Input Fields (The Kinetic Search)
- **Idle:** `surface-container-highest` background, no border.
- **Active:** Transition to `surface-container-lowest`. 
- **Typography:** Use `title-md` for the input text to ensure maximum legibility while moving.

### Ride Status Chips
- **Tokens:** Use `tertiary_container` (#dafce6) for background with `on_tertiary_container` (#446252) text.
- **Radius:** `full` (9999px) to distinguish them from actionable buttons.

---

## 6. Do’s and Don’ts

### Do
- **Do** use `spacing-8` (2.75rem) or higher between major content blocks to convey a premium feel.
- **Do** use asymmetric layouts (e.g., left-aligned text with a right-aligned floating image) to break the "app-template" feel.
- **Do** ensure Dark Mode uses `surface_dim` as the primary background to reduce eye strain during night rides.

### Don't
- **Don't** use divider lines. Separate list items using `spacing-2` of vertical whitespace or a 1-step shift in surface container color.
- **Don't** use pure Black (#000000) for text. Use `on_surface` (#323233) to maintain a softer, high-end editorial look.
- **Don't** use `primary` (#006d37) for error states. Reserve the green strictly for "Go," "Confirm," and "Success." Use `error` (#9f403d) for issues.

---

## 7. Spacing & Rhythm
Rhythm is created using our custom scale. Avoid "odd" numbers.
- **Margins:** Standardize on `spacing-5` (1.7rem) for mobile side-margins.
- **Gutter:** Use `spacing-3` (1rem) for internal card spacing.
- **Section Breaks:** Use `spacing-10` (3.5rem) to signify a major change in context.

By following these principles, you ensure the design system feels less like a utility and more like a high-end digital journey.```