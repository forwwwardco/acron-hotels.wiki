# 3. CSS & Styling Guide

The Acron Hotels website uses a hybrid styling approach. It leverages **Bootstrap 5** for structural layouts and rapid UI development, while relying on a custom stylesheet (`v2/css/style.css`) to enforce the brand's unique visual identity.

This guide explains how styles are organized and the best practices for modifying the site's appearance without breaking the layout.

## 3.1 Styling Architecture
The styling hierarchy is designed so that vendor libraries provide the foundation, and your custom CSS sits on top to override or enhance those foundations. 

The stylesheets are loaded in the `<head>` of `header.php` in the following specific order:
1. **Google Fonts** (Primary typography)
2. **Vendor CSS** (Bootstrap, Swiper, AOS, GLightbox, etc.)
3. **Custom CSS** (`v2/css/style.css` - loaded last so it takes precedence)

---

## 3.2 Bootstrap 5 Utility-First Approach
Whenever possible, the codebase utilizes Bootstrap 5 utility classes rather than writing custom CSS. This keeps `style.css` lightweight and manageable.

When editing HTML components (like `v2/components/explore-rooms.php`), you will frequently see classes like:
* **Spacing:** `py-5` (padding y-axis), `mb-3` (margin-bottom), `gap-2`.
* **Typography:** `text-center`, `fw-bold` (font-weight bold), `fs-4` (font-size).
* **Layout:** `container`, `row`, `col-md-6`, `d-flex`, `align-items-center`.

**Maintenance Rule:** If you need to add simple spacing or change text alignment, use a Bootstrap utility class in the HTML/PHP file first. Only write custom CSS if Bootstrap doesn't have a utility for it.

---

## 3.3 The Custom Stylesheet (`style.css`)
All brand-specific styling lives in `v2/css/style.css`. 

### CSS Variables (Design Tokens)
At the very top of `style.css`, inside the `:root` selector, you will find CSS Custom Properties (Variables). These dictate the global color palette and typography.

```css
:root {
  --primary-color: #...;
  --blue-grey: #2c3e50; /* Acron's primary dark accent */
  --lightest-blue: #f4f8fa;
  --white: #ffffff;
  --transition-speed: 0.3s;
}
```
**How to use them:**
If you are writing a new CSS rule, always use these variables instead of hardcoding hex colors.
```css
.custom-button {
  background-color: var(--blue-grey);
  color: var(--white);
}
```

### Utility Helper Classes
The custom stylesheet extends Bootstrap by adding brand-specific utility classes. For example, in the codebase, you will see elements using `.text-blue-grey` or `.bg-lightest-blue`. These are defined in `style.css` to allow developers to quickly apply Acron's brand colors directly in the HTML.

### Component-Specific Scoping
To prevent CSS from accidentally affecting the wrong elements, custom styles are generally scoped to their specific parent component.
For example, styling for the TripAdvisor section is scoped under `.reviews-section` or `.resort-reviews`:

```css
/* Good: Scoped to the specific component */
.reviews-section .ta-stats {
  font-size: 1.1rem;
  font-weight: bold;
}

/* Bad: Too generic, might break other stats on the site */
.ta-stats { ... }
```

---

## 3.4 Third-Party Vendor Styles
In the `assets/vendor/` directory, you will find several minified `.css` files. 

* **Do not edit these files directly.** * If you need to change the appearance of a Swiper carousel arrow or the Isotope gallery layout, write a CSS override in `v2/css/style.css`.
* *Example:* To change the Swiper pagination dot color, you would inspect the element, find its class (e.g., `.swiper-pagination-bullet`), and write a rule in `style.css` using `!important` if necessary to override the vendor default.

---

## 3.5 Common Editing Scenarios

**Scenario 1: Changing the Primary Brand Color**
1. Open `v2/css/style.css`.
2. Locate the `:root` variables at the top.
3. Change the hex code for `--blue-grey` or the primary color variable.
4. Save the file. Every button, heading, and background using that variable will automatically update site-wide.

**Scenario 2: Adjusting the padding of a section**
1. Open the specific component file (e.g., `v2/components/gallery.php`).
2. Locate the wrapping `<section>` or `<div>`.
3. Modify the Bootstrap spacing class (e.g., change `py-4` to `py-5` to increase vertical padding).

**Scenario 3: Adding a Custom Hover Effect**
1. Add a custom class to your element in the PHP file (e.g., `<div class="room-card card-hover-effect">`).
2. Open `style.css` and define the hover state using CSS variables for smooth transitions:
```css
.card-hover-effect {
  transition: transform var(--transition-speed) ease;
}
.card-hover-effect:hover {
  transform: translateY(-5px);
}
```