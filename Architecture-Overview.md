# 1. Architecture Overview

Welcome to the technical documentation for the Acron Hotels website. This page outlines the foundational architecture, technology stack, folder structure, and the core design patterns used to build and maintain the platform. 

## 1.1 High-Level Architecture
The Acron Hotels website departs from traditional, database-heavy Content Management Systems (like WordPress) in favor of a **Custom Component-Based PHP Architecture**. 

This approach was chosen to maximize page load speeds, ensure tight security, and allow for highly specific integrations (such as the STAAH booking engine) without the overhead of unnecessary plugins. The site relies on native PHP to assemble pages on the server side, serving lightweight, optimized HTML, CSS, and JavaScript to the client.

## 1.2 Technology Stack
The platform is built on a modern, robust stack optimized for hospitality websites:

### Backend & Templating
* **PHP (8.x Compatible):** Handles server-side logic, templating, and component assembly. There is no active database (SQL) connection; content is managed statically via PHP arrays.
* **Form Processing:** Native PHP `mail()` or SMTP integrations handle contact and enquiry submissions.

### Frontend
* **HTML5 / CSS3:** Semantic markup and modern styling.
* **JavaScript (Vanilla):** Handles custom interactivity, form validation, and DOM manipulation without the bloat of jQuery.
* **Bootstrap 5:** The primary CSS framework, utilized heavily for its responsive grid system (`.container`, `.row`, `.col-*`) and utility classes.

### Vendor Libraries (UI/UX Enhancements)
* **AOS (Animate On Scroll):** Triggers CSS animations as elements enter the viewport (`reveal` classes).
* **Swiper.js:** Powers all touch-friendly carousels and sliders (e.g., the `reviews-slider.php`).
* **Isotope.js:** Manages the masonry layout and filtering mechanics for the photo galleries.
* **GLightbox:** Provides responsive, accessible popups for images and video modals.

### External Integrations
* **STAAH Max:** The central booking and property management engine.
* **Google Maps API / Iframes:** Used for location mapping and directions.

---

## 1.3 Detailed Directory Structure
Understanding the directory tree is critical for finding where specific code lives. The platform is organized to separate global assets, vendor libraries, and the modern `v2` codebase.

```text
acron-hotels/
├── assets/                     # Legacy or global assets
│   └── vendor/                 # Third-party CSS/JS (Bootstrap, Swiper, AOS, Isotope)
│
├── v2/                         # The primary directory for the modern redesign
│   ├── assets/                 # Modern web-optimized images (.webp), icons, and logos
│   │
│   ├── components/             # Reusable modular PHP template parts
│   │   ├── booking-engine.php  # The STAAH integration interface
│   │   ├── gallery.php         # The Isotope-powered masonry grid
│   │   ├── explore-rooms.php   # Loops through room data to build the UI
│   │   ├── explore-suites.php  # Loops through suite data
│   │   ├── navbar.php          # Global top navigation
│   │   ├── reviews-slider.php  # TripAdvisor/Guest testimonial carousel
│   │   └── map-modal.php       # Dynamic map popup structure
│   │
│   ├── css/
│   │   └── style.css           # The master custom stylesheet for brand identity
│   │
│   └── js/
│       └── script.js           # Master JavaScript (Booking logic, UI initialization)
│
├── index.php                   # Root: Acron Hotels Home Page
├── beachwalk.php               # Root: Beachwalk Property Page
├── candolim-regina.php         # Root: Candolim Regina Property Page
├── waterfront.php              # Root: Waterfront Property Page
├── process-enquiry.php         # Backend endpoint for form submissions
├── header.php                  # Global HTML <head>, meta tags, and CSS links
└── footer.php                  # Global HTML <footer>, scripts, and closing tags
```

---

## 1.4 The Component-Based Design Pattern
The most important concept to grasp when maintaining this site is its **modular inclusion pattern**. 

To maintain the DRY (Don't Repeat Yourself) principle, root pages (`index.php`, `beachwalk.php`) do not contain raw HTML for complex sections like galleries or navbars. Instead, they act as "Controllers" that define data and pull in "Views" (Components).

### How Data Flows into Components
1. **Define State (Variables):** At the top of a root page (e.g., `waterfront.php`), the developer defines PHP variables and arrays specific to that property.
2. **Include Component:** The page uses `include("v2/components/...");` to pull in the structural HTML.
3. **Render:** The component file reads the variables defined in step 1 and dynamically generates the HTML.

### Code Example: How a Page is Assembled
Here is a simplified visualization of how `waterfront.php` utilizes components:

```php
<?php 
// 1. Define Page-Specific Data
$pageTitle = "Acron Waterfront Resort | Baga, Goa";
$metaDescription = "Experience luxury at the edge of the Baga river...";

// Data array for the gallery component
$galleryItems = [
    ['src' => 'v2/assets/pool.webp', 'filter' => 'amenities', 'alt' => 'Infinity Pool'],
    ['src' => 'v2/assets/room-1.webp', 'filter' => 'rooms', 'alt' => 'Courtyard Room']
];

// 2. Include Global Header
include("header.php"); 
include("v2/components/navbar.php"); 
?>

<section class="hero-section">
    <h1>Welcome to Waterfront</h1>
</section>

<?php 
// 3. Include Modular Components
include("v2/components/booking-engine.php"); 

// The gallery component will automatically loop through the $galleryItems array defined above
include("v2/components/gallery.php"); 

include("v2/components/reviews-slider.php"); 
?>

<?php 
// 4. Include Global Footer
include("footer.php"); 
?>
```

### Why This Architecture Matters for Maintenance
* **Updating the UI:** If you need to change how the booking bar looks, you only edit `v2/components/booking-engine.php`. The change instantly propagates to `beachwalk.php`, `waterfront.php`, etc.
* **Updating Content:** If you need to swap a photo or change a room description, you edit the specific root file (e.g., `waterfront.php`) where the PHP array is defined, leaving the structural HTML completely untouched.