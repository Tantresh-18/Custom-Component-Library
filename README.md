#  Prism UI — Component Library

A complete, production-ready, accessibility-first design system and documentation showcase called **Prism UI**. Built using semantic HTML5 structures, CSS Custom Properties (Design Tokens), and Vanilla JavaScript, the library compiles clean, WCAG AA compliant layout elements with zero external dependencies.

---

##  File Directory

- [component-library.html](./component-library.html): A single-page documentation catalog containing token variables, interactive preview pages, component structures, and documentation routing scripts.

---

##  Features & Components Included

1. **Design System & Tokens**:
   - Organized entirely around CSS variables for colors, typography spacing, shadow depth, and border radii.
   - Built-in **Light / Dark Mode** theme switcher that swaps values on key elements globally.
2. **Accessible (a11y) Standards**:
   - Complies with WCAG AA accessibility specifications.
   - Utilizes proper ARIA tags (`role="dialog"`, `aria-checked`, `aria-hidden`, `aria-labelledby`, etc.) and focus states for keyboard-only navigability.
3. **Playground & Code Copy**:
   - Code preview tabs show implementation examples.
   - Built-in script binds to a copy button to transfer layout code directly to the clipboard, displaying visual feedback states ("Copied").
4. **Rich Component Suite**:
   - **Buttons**: Multi-variant layouts (primary, secondary, danger, success, ghost, outline) with loading spinners, icon placement, and sizes (sm, md, lg, xl).
   - **Form Elements**: Custom text fields (with prefix/suffix layouts, error text banners), selects, checkboxes, radios, and toggle switches.
   - **Banners & Dialogues**: Dismissible Alerts (Success, Error, Warning, Info) and a fully accessible Modal Dialogue with overlay backdrops.
   - **Visuals**: Profile Avatars (initials, imagery, status markers online/busy, layout grids), progress loaders, tooltips, breadcrumbs, action dropdowns, and chips.

---

##  Technology Stack

- **Structure**: Semantic HTML5, ARIA Standard Markup
- **Styling**: Vanilla CSS3, custom CSS Variable variables, Google Fonts (Fraunces + Plus Jakarta Sans + JetBrains Mono)
- **Playground Logic**: Vanilla JavaScript ES6

---

##  How to Run

Open [component-library.html](./component-library.html) directly in your browser.

If using local serve:
```bash
npx serve .
```
Then visit: `http://localhost:3000/LEVEL_3/TASK_1/component-library.html`
