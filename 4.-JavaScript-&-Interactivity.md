# 4. JavaScript & Interactivity

The Acron Hotels website uses **Vanilla JavaScript** (ES6+) for all custom logic. By avoiding heavy libraries like jQuery, the site maintains fast load times and better performance on mobile devices. 

All custom logic is centralized in `v2/js/script.js`, which is loaded at the bottom of the `footer.php` file to ensure the HTML DOM is fully rendered before scripts run.

## 4.1 Core Responsibilities of `script.js`

The primary purpose of the custom JavaScript is to bridge the gap between the static PHP front-end and the external STAAH booking engine, as well as to manage dynamic UI states.

### A. The STAAH Booking Engine Integration
Because the STAAH Max booking engine is hosted externally, the on-site booking bar is actually a "dummy" form that constructs a URL and redirects the user. 

**How the logic flows:**
1. **Event Listener:** The script listens for the `submit` event on the `#book-direct-form`.
2. **Prevent Default:** It stops the form from submitting normally (`e.preventDefault()`).
3. **Data Extraction:** It retrieves the values from the dropdown (`#select_prop`), check-in date (`#checkin`), and check-out date (`#checkout`).
4. **URL Construction:** It appends these variables to the STAAH Max base URL. 
   *(Example: `https://staahmax.staah.net/be/indexpackdetail?propertyId=[ID]&checkIn=[DATE]&checkOut=[DATE]`)*
5. **Redirection:** It opens the newly constructed URL in a new browser tab using `window.open()`.

### B. Dynamic Date Constraints
To prevent users from selecting invalid booking dates, `script.js` automatically manipulates the date inputs:
* **Minimum Check-in:** On page load, the script gets today's date and sets it as the `min` attribute for the `#checkin` input.
* **Dynamic Check-out:** When a user selects a Check-in date, an event listener fires and automatically updates the `min` attribute of the `#checkout` input to be at least one day *after* the selected check-in date.

### C. Floating Booking Bar (Intersection Observer)
On mobile devices and smaller screens, the booking engine sticks to the bottom of the screen. However, this can cover up important footer links.
* The script uses an `IntersectionObserver` to watch for the `<footer>` element. 
* When the footer enters the viewport, the script adds a class to hide or un-stick the floating booking bar. When the user scrolls back up, the bar reappears.

### D. Dynamic Map Modal
Instead of loading multiple heavy Google Map iframes on a page, the site uses a single empty modal (`v2/components/map-modal.php`).
* Map buttons on the site use a data attribute: `data-map-link="https://maps.google.com/..."`.
* When a button is clicked, JS extracts the `data-map-link` URL and injects it into the `src` attribute of the `<iframe>` inside the modal before displaying it.

---

## 4.2 Vendor Library Initialization
The second half of `script.js` is dedicated to initializing the third-party UI libraries loaded in the `<head>`.

* **AOS (Animate On Scroll):** Initialized with standard settings (e.g., `duration: 800`, `once: true`). This triggers the fade-in effects as users scroll down the page.
* **Swiper.js:** You will find several Swiper initialization blocks here (e.g., targeting `.reviews-slider` or `.room-carousel`). This is where the number of slides per view, autoplay speed, and pagination dots are configured.
* **Isotope & GLightbox:** The script initializes the masonry layout for the gallery and attaches the click listeners for the image popups.

---

## 4.3 Maintenance: Common JavaScript Edits

**Scenario 1: Updating the STAAH Base URL**
If Acron Hotels ever migrates to a different STAAH platform version or changes their central booking URL endpoint:
1. Open `v2/js/script.js`.
2. Locate the form submission listener for `#book-direct-form`.
3. Find the string variable defining the base URL (e.g., `let baseUrl = "https://staahmax.staah.net/be/..."`).
4. Update this string to the new endpoint and save.

**Scenario 2: Changing the Speed of the Testimonial Carousel**
1. Open `v2/js/script.js`.
2. Locate the Swiper initialization block for the reviews (look for `new Swiper('.reviews-slider', {...})`).
3. Find the `autoplay` object within the settings.
4. Change the `delay` value (represented in milliseconds, e.g., `delay: 5000` is 5 seconds) to make it faster or slower.

**Scenario 3: Adding a New Map Button**
You don't need to write new JS to add a new map location. Simply add the standard button HTML to your PHP file with the appropriate target and data attribute:
```html
<button class="btn btn-outline-primary map-trigger" 
        data-bs-toggle="modal" 
        data-bs-target="#locationModal" 
        data-map-link="YOUR_NEW_GOOGLE_MAP_EMBED_URL">
    View on Map
</button>
```
The existing JavaScript will automatically handle the rest.