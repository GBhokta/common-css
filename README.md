# Common CSS

### A reusable, modular CSS design system for modern web development.

Common CSS is an open-source collection of reusable CSS styles, design tokens, UI components, layout patterns, and utility classes.

It provides developers with a consistent styling foundation for building websites and web applications without repeatedly writing common CSS from scratch.

The library is designed to be framework-independent and can be integrated into projects built with React, Vue, Django templates, plain HTML, or other frontend technologies.

**Build consistently. Reuse intelligently. Customize freely.**

---

## Why Common CSS?

Every new web project involves writing many of the same styles:

- Buttons, cards, forms, and tables.
- Headers, navigation bars, and sidebars.
- Colors, typography, spacing, and shadows.
- Responsive layouts and utility classes.
- Dashboard components and interface elements.

Common CSS brings these patterns together in one organized library.

Instead of rebuilding these foundations for every project, developers can reuse existing styles, customize the design tokens, and focus on building their applications.

## Features

- **Modular architecture:** Organized stylesheets with clearly separated responsibilities.
- **Centralized design tokens:** Consistent colors, typography, spacing, border radii, shadows, and z-index values.
- **Reusable UI components:** Buttons, cards, badges, alerts, forms, tables, modals, tabs, dropdowns, and more.
- **Layout system:** Containers, grids, headers, navigation, sidebars, sections, and footers.
- **Utility classes:** Flexbox, display, positioning, spacing, sizing, and visibility utilities.
- **Admin interface styles:** Reusable dashboard, sidebar, navigation, chart, and widget styling.
- **Responsive styling:** Responsive behavior across supported components and utilities.
- **Accessibility considerations:** Keyboard focus indicators, reduced-motion support, and screen-reader utilities.
- **Framework independent:** Works with any frontend technology that supports CSS.
- **Customizable:** Adapt the design tokens and component styles to your project's visual identity.

---

## Project Architecture

Common CSS follows a modular architecture consisting of six styling layers.

```text
common-css/
│
├── main.css
│
├── base/
│   ├── colors.css
│   ├── typography.css
│   ├── radius.css
│   ├── shadows.css
│   ├── z-index.css
│   ├── reset.css
│   └── global.css
│
├── layout/
│   ├── containers.css
│   ├── grid.css
│   ├── section.css
│   ├── header.css
│   ├── navbar.css
│   ├── navigation.css
│   ├── sidebar.css
│   └── footer.css
│
├── components/
│   ├── buttons.css
│   ├── cards.css
│   ├── forms.css
│   ├── badges.css
│   ├── alert.css
│   ├── accordion.css
│   ├── tabs.css
│   ├── table.css
│   ├── modal.css
│   ├── dropdown.css
│   ├── tooltip.css
│   ├── pagination.css
│   ├── avatar.css
│   └── loader.css
│
├── utilities/
│   ├── spacing.css
│   ├── display.css
│   ├── flex.css
│   ├── positioning.css
│   ├── sizing.css
│   └── visibility.css
│
├── pages/
│   ├── home.css
│   ├── history.css
│   ├── culture.css
│   ├── identity.css
│   ├── gallery.css
│   ├── contact.css
│   └── dashboard.css
│
└── admin/
    ├── admin.css
    ├── admin-layout.css
    ├── admin-sidebar.css
    ├── admin-header.css
    ├── admin-navigation.css
    ├── dashboard.css
    ├── dashboard-widgets.css
    └── dashboard-charts.css
```

### Understanding the layers

| Directory | Responsibility |
|---|---|
| `base/` | Design tokens, CSS reset, and global styles. |
| `layout/` | Structural layouts such as containers, grids, headers, and navigation. |
| `components/` | Reusable interface components such as buttons, cards, and forms. |
| `utilities/` | Small composable styling helpers. |
| `pages/` | Styles for individual application pages. |
| `admin/` | Administrative interfaces, dashboards, widgets, and charts. |

The central entry point is `main.css`, which imports the individual stylesheets in the library's defined cascade order.

**Architecture principle:**

Base → Layout → Components → Utilities → Pages → Admin

---

## Getting Started

### Option 1: Clone the repository

```bash
git clone https://github.com/GBhokta/common-css.git
```

### Option 2: Download the ZIP

1. Open the Common CSS GitHub repository.
2. Click the **Code** button.
3. Select **Download ZIP**.
4. Extract the files into your project.

### Integrate into your project

Copy the stylesheet directory into your frontend project.

For example:

```text
my-project/
│
├── src/
│   ├── components/
│   ├── pages/
│   ├── styles/
│   │   └── common-css/
│   │       ├── main.css
│   │       ├── base/
│   │       ├── components/
│   │       ├── layout/
│   │       ├── utilities/
│   │       ├── pages/
│   │       └── admin/
│   │
│   └── App.jsx
│
└── package.json
```

### Import the stylesheet

**React / Vite**

Import the main stylesheet in your application entry point:

```javascript
import "./styles/common-css/main.css";
```

**Plain HTML**

```html
<link rel="stylesheet" href="./styles/common-css/main.css">
```

Adjust the path according to your project structure.

---

## Using Components

Common CSS provides reusable classes that can be combined to build interfaces.

### Buttons

```html
<button class="btn btn-primary">
    Submit
</button>

<button class="btn btn-secondary">
    Cancel
</button>

<button class="btn btn-outline">
    Learn More
</button>

<button class="btn btn-danger">
    Delete
</button>
```

### Cards

```html
<div class="card">
    <div class="card-header">
        <h3 class="card-title">Welcome</h3>
    </div>

    <div class="card-body">
        <p class="card-description">
            Build interfaces using reusable components.
        </p>
    </div>

    <div class="card-footer">
        <button class="btn btn-primary">Explore</button>
    </div>
</div>
```

### Badges

```html
<span class="badge badge-success">Active</span>
<span class="badge badge-warning">Pending</span>
<span class="badge badge-danger">Rejected</span>
```

### Alerts

```html
<div class="alert alert-success">
    <div class="alert-content">
        <div class="alert-title">Success</div>
        <div class="alert-message">
            Your changes have been saved.
        </div>
    </div>
</div>
```

### Forms

```html
<div class="form-group">
    <label class="form-label" for="email">
        Email Address
    </label>

    <input
        id="email"
        type="email"
        class="form-control"
        placeholder="Enter your email"
    >
</div>
```

These examples demonstrate the class naming conventions. Refer to the individual CSS files for the complete set of available classes and variants.

---

## Design Tokens

One of the central principles of Common CSS is centralized design tokens.

Instead of hardcoding values throughout individual components, the library provides CSS custom properties.

### Color system

The color system includes:

- Brand colors.
- Background and surface colors.
- Text colors.
- Border colors.
- Interactive colors.
- Status colors.
- Overlay colors.
- Navigation colors.
- Form colors.
- Table colors.

Example:

```css
.my-component {
    color: var(--color-text-primary);
    background: var(--color-surface);
    border: 1px solid var(--color-border);
}
```

### Typography

Typography tokens cover:

- Font families.
- Font weights.
- Font sizes.
- Fluid typography.
- Line heights.
- Letter spacing.
- Semantic heading and body typography.

### Other design tokens

| File | Purpose |
|---|---|
| `colors.css` | Centralized color definitions. |
| `typography.css` | Font families, sizes, and weights. |
| `radius.css` | Border-radius scale and semantic radii. |
| `shadows.css` | Elevation and shadow definitions. |
| `z-index.css` | Predictable stacking order. |

To customize the library, start with these files.

---

## Utility Classes

The utilities directory provides small, reusable classes for common styling requirements.

| File | Purpose |
|---|---|
| `flex.css` | Flexbox alignment and distribution. |
| `display.css` | Display and responsive visibility behavior. |
| `spacing.css` | Margin, padding, gap, and spacing. |
| `positioning.css` | Positioning and offsets. |
| `sizing.css` | Width and height utilities. |
| `visibility.css` | Visibility, opacity, and pointer interactions. |

Example:

```html
<div class="flex flex-between items-center">
    <h2>Dashboard</h2>
    <button class="btn btn-primary">Add New</button>
</div>
```

Check the corresponding utility stylesheet for the exact available class names.

---

## Responsive Design and Accessibility

Common CSS includes responsive behavior within its components and utility classes.

It also provides accessibility-oriented styling, including:

- Visible keyboard focus indicators.
- `:focus-visible` states.
- Reduced-motion support.
- Screen-reader-only utility classes.
- Responsive component behavior.

Use semantic HTML elements and appropriate ARIA attributes when implementing interactive interfaces.

---

## Framework Compatibility

Common CSS is a CSS library, not a JavaScript component framework.

It can be used with:

| Technology | Compatibility |
|---|---|
| HTML / CSS / JavaScript | Yes |
| React | Yes |
| Vue | Yes |
| Django Templates | Yes |
| Angular | Yes |
| Next.js | Yes |
| Other CSS-compatible frameworks | Yes |

The stylesheet controls presentation and visual states.

Application behavior must be implemented separately using JavaScript or the relevant frontend framework.

For example, CSS provides the appearance of a modal, while React or JavaScript manages opening and closing it.

---

## Customization Guidelines

Common CSS is intended to be adapted to different projects.

Developers are encouraged to:

1. Customize brand colors in `base/colors.css`.
2. Adjust typography in `base/typography.css`.
3. Modify radius and shadow tokens when needed.
4. Reuse existing component classes.
5. Compose utility classes instead of repeatedly writing similar CSS.
6. Add new reusable components when a genuine gap exists.
7. Keep page-specific styles separate from reusable components.

The objective is to maintain a consistent styling architecture without forcing every website to look identical.

---

## Development Guidelines

When using or extending Common CSS:

- Prefer existing design tokens over hardcoded values.
- Reuse existing classes before creating new ones.
- Avoid duplicate CSS implementations.
- Keep stylesheets modular and focused.
- Maintain responsive behavior.
- Preserve keyboard accessibility.
- Support reduced-motion preferences.
- Keep application logic separate from CSS.
- Do not silently change shared design tokens when implementing project-specific features.

If a required style does not exist, introduce a consistent extension rather than assuming an unavailable class exists.

---

## Contributing

Common CSS is intended to be an open-source project, and contributions are welcome.

You can contribute by:

- Reporting bugs.
- Suggesting new reusable components.
- Improving existing styles.
- Adding responsive behavior.
- Improving accessibility.
- Improving documentation.
- Sharing ideas for better CSS architecture.

### Contribution workflow

1. Fork the repository.
2. Clone your fork.
3. Create a feature branch.
4. Make your changes.
5. Test your changes.
6. Commit your changes.
7. Submit a Pull Request.

Please keep contributions modular, reusable, accessible, and consistent with the existing architecture.

---

## Roadmap

The project will evolve through community feedback and continued development.

Potential future improvements:

- More reusable UI components.
- Expanded responsive utility classes.
- Additional layout patterns.
- Theme customization and dark mode.
- Interactive component examples.
- Improved documentation.
- A live component showcase.
- npm package distribution.

---

## License

Common CSS is intended to be distributed under the **MIT License**.

See the `LICENSE` file for details.

---

## Support the Project

If you find Common CSS useful:

- Give the repository a ⭐ on GitHub.
- Report bugs and suggest improvements.
- Contribute reusable components.
- Share the project with other developers.

Every contribution helps make the library more useful to the developer community.

---

**Common CSS — Reusable styling foundations for everyone.**
