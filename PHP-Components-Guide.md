# 2. PHP Components Guide

The Acron Hotels website relies heavily on modular PHP components located in the `v2/components/` directory. By separating the UI into components, the codebase remains clean, and updates only need to be made in one place.

This page breaks down how the core components function and what data they expect from the parent page.

## 2.1 Global Layout Components
These components are included on every single public-facing page to ensure consistency.

* **`header.php`**: Contains the opening `<html>` and `<head>` tags. It loads all vendor stylesheets (Bootstrap, AOS, etc.), the custom `style.css`, and global meta tags. 
    * *Requirement:* Expects `$pageTitle` and `$metaDescription` variables to be defined on the parent page before inclusion.
* **`v2/components/navbar.php`**: The top navigation bar. It handles the mobile hamburger menu toggle and links to global sections.
* **`footer.php`**: Contains the bottom site links, copyright information, and closing `</body>` tag. Crucially, it loads all JavaScript files (Vendor JS and custom `script.js`) at the end of the document for performance.

---

## 2.2 The Gallery (`gallery.php`)
The gallery is a dynamic, filterable masonry grid. It relies on **Isotope.js** for sorting and **GLightbox** for the full-screen image popups.

**How it works:**
The component does not hardcode images. Instead, it looks for an array named `$galleryItems` defined on the parent page and loops through it to build the HTML grid.

**Example Usage on a Page:**
```php
// 1. Define the images and their categories
$galleryItems = [
    [
        'src' => 'v2/assets/baga-beach.webp', 
        'filter' => 'location', // Used by Isotope to filter tabs
        'alt' => 'View of Baga Beach'
    ],
    [
        'src' => 'v2/assets/suite-interior.webp', 
        'filter' => 'rooms', 
        'alt' => 'Luxury Suite Interior'
    ]
];

// 2. Include the component
include("v2/components/gallery.php");
```
*Note for Maintenance:* To add a new photo to any gallery, simply add a new array item to `$galleryItems` on that specific property's page.

---

## 2.3 The Booking Engine (`booking-engine.php`)
This is the most critical functional component on the site. It provides the UI for the user to select dates and directs them to the **STAAH Max** booking portal.

**How it works:**
* It renders an HTML `<form>` with the ID `#book-direct-form`.
* It contains inputs for Property Selection (`#select_prop`), Check-in Date (`#checkin`), and Check-out Date (`#checkout`).
* **No PHP Processing:** This form does *not* process data via PHP. Instead, `script.js` listens for the form submission, reads the inputs, formats a custom STAAH URL, and opens the booking engine in a new tab.

---

## 2.4 Accommodation Grids
These components render the cards showing available room and suite types.

* **`explore-rooms.php` & `explore-suites.php`**: 
    Similar to the gallery, these components are designed to loop through arrays (e.g., `$roomsData`) containing the room name, image path, description, and list of specific amenities. They render the Bootstrap grid columns (`.col-md-6`, etc.) and the "Book Now" buttons that tie back into the STAAH engine.

---

## 2.5 Social Proof & Amenities
To build trust and highlight features, these components are dropped into the lower sections of the property pages.

* **`highlight-amenities.php`**: Renders a grid of icons (using the Remixicon or custom SVG library) and text highlighting key features like "Free Wi-Fi", "Swimming Pool", or "Spa".
* **`reviews-slider.php`**: Displays guest testimonials.
    * **Context:** It is usually wrapped in a section (`.reviews-section .resort-reviews`) that displays the overall TripAdvisor rating (e.g., *4.8 stars from 2,379 reviews* and the *Travellers Choice Award* badge). 
    * **Dependency:** It uses **Swiper.js** to create a touch-friendly carousel for mobile users to swipe through the individual review cards.

---

## 2.6 Forms and Modals

* **`enquiry-form.php`**: The structural HTML for contact forms. Unlike the booking engine, this form *does* submit data to the server. It posts to `process-enquiry.php`, which handles email routing.
* **`map-modal.php`**: A hidden HTML modal. When a user clicks a "View on Map" button, JavaScript triggers this Bootstrap modal to appear, dynamically injecting the Google Maps iframe corresponding to the selected property.