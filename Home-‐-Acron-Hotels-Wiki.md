# Welcome to the Acron Hotels Technical Wiki

Welcome to the official technical documentation and maintenance guide for the Acron Hotels website.

This wiki is designed to onboard new developers, assist the maintenance team, and provide clear instructions for content managers. It details how the custom-built website functions, where critical code is located, and how to safely execute day-to-day updates without breaking the live site.

## 🎯 Purpose of this Documentation

Unlike a standard WordPress site, the Acron Hotels website is built on a **Custom Component-Based PHP Architecture**. This approach was engineered specifically to maximize page speed, ensure high security, and seamlessly integrate with the **STAAH Max** booking engine.

Because there is no traditional CMS backend or database, all text, image, and structural updates are made directly within the codebase. This wiki provides the exact steps to do so safely.

-----

## 📚 Table of Contents

Please use the links below to navigate through the documentation. If you are new to the project, we highly recommend reading the chapters in order.

### Core System

  * **[[1. Architecture Overview](https://www.google.com/search?q=1.-Architecture-Overview)](https://www.google.com/search?q=1.-Architecture-Overview)**
      * *Learn about the directory tree, the separation of `v2` modern assets, and the "DRY" modular component design philosophy.*
  * **[[2. PHP Components Guide](https://www.google.com/search?q=2.-PHP-Components-Guide)](https://www.google.com/search?q=2.-PHP-Components-Guide)**
      * *Understand how global layouts, masonry galleries, property grids, and the booking engine are dynamically rendered using PHP arrays.*

### Frontend & Styling

  * **[[3. CSS & Styling Guide](https://www.google.com/search?q=3.-CSS-Styling-Guide)](https://www.google.com/search?q=3.-CSS-Styling-Guide)**
      * *Rules for using Bootstrap 5 utility classes, modifying brand colors via CSS variables, and safely overriding vendor styles.*
  * **[[4. JavaScript & Interactivity](https://www.google.com/search?q=4.-JavaScript-Interactivity)](https://www.google.com/search?q=4.-JavaScript-Interactivity)**
      * *Deep dive into `script.js`, including the STAAH URL construction logic, date validation constraints, and UI initializations (Swiper, AOS, GLightbox).*

### Operations & Daily Tasks

  * **[[5. Maintenance & Editing Guide](https://www.google.com/search?q=5.-Maintenance-Editing-Guide)](https://www.google.com/search?q=5.-Maintenance-Editing-Guide)**
      * *The step-by-step instruction manual. Learn how to change text, swap images, update property IDs, modify contact form routing, and add new exclusive deals.*

-----

## 🛠️ Tech Stack Quick Reference

Before you begin making changes, ensure you are familiar with the core technologies powering the site:

  * **Backend / Templating:** PHP 8+
  * **Frontend Structure:** HTML5
  * **CSS Framework:** Bootstrap 5 (Utility-first approach)
  * **Interactivity:** Vanilla JavaScript (ES6+)
  * **Booking Engine Integration:** STAAH Max API (via dynamic URL generation)
  * **Key Vendor Libraries:**
      * **Swiper.js** (Touch sliders/carousels)
      * **Isotope.js** (Masonry grids and filtering)
      * **GLightbox** (Accessible image/video modals)
      * **AOS** (Animate On Scroll effects)

-----

## 🚀 Getting Started

**For New Developers:** Start with **[[1. Architecture Overview](https://www.google.com/search?q=1.-Architecture-Overview)](https://www.google.com/search?q=1.-Architecture-Overview)** to familiarize yourself with how data flows from the root property pages (e.g., `waterfront.php`) into the modular components (`v2/components/`).

**For Content Managers:** If you simply need to update a photo, change a room description, or add a new promotional banner, jump straight to **[[5. Maintenance & Editing Guide](https://www.google.com/search?q=5.-Maintenance-Editing-Guide)](https://www.google.com/search?q=5.-Maintenance-Editing-Guide)** for safe, copy-pasteable instructions.