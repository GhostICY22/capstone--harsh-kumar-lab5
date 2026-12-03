# Roamly — Travel Agency Website

**Theme:** Travel Agency Website  
**Student Name:** Harsh Kumar  
**Roll No:** 2601730299  
**Course:** B.Tech CSE (AI & ML), Section C  

## 1. Project Title & Theme
**Roamly — Custom Holidays & Guided Tours** is a responsive static website built using HTML5 and CSS3 under the **Travel Agency Website** theme for Web Dev I Lab Assignment 5.

## 2. Sections Implemented
- **Header & Navigation:** Sticky header with the Roamly brand logo, primary navigation links, and an accessible skip-to-main-content link.
- **Hero Banner:** Left-aligned full-width banner with a background travel photo, seasonal badge, headline, tagline, and call-to-action button.
- **Top Picks This Season (Destinations):** 4-column destination showcase covering Maldives, Paris, Bali, and New York with images and descriptions.
- **Curated Tour Plans:** 3-column tour package grid displaying trip duration, pricing, itinerary highlights, and reservation buttons.
- **Why Travel With Roamly & Traveler Feedback:** Split two-column section featuring agency highlights on the left and a traveler review plus visa/packing `<aside>` note on the right.
- **Request a Custom Itinerary (Booking Form):** Accessible inquiry form with `<label>` tags, required fields, package dropdown, date selector, and message box.
- **Footer:** Brand name, quick navigation links, and copyright notice.

## 3. Breakpoints Used & Main Layout Techniques
- **CSS Variables (`:root`):** Centralized color palette (deep teal, sunset coral, warm stone, and ink shades).
- **Flexbox:** Used for header navbar alignment, destination card alignment, and footer layout.
- **CSS Grid:** Used for the 4-column destinations grid (`grid-4`), 3-column tour plans grid (`grid-3`), and 2-column Why Us split layout (`split-2`).
- **Animations & Transitions:** Smooth `0.25s ease` hover effects on links, buttons, and cards, plus a `@keyframes fadeRise` entrance animation on the hero section.
- **Breakpoints:**
  - **Desktop (`> 768px`):** Full multi-column grids (4-column destinations, 3-column tour plans, 2-column split section) and horizontal navigation bar.
  - **Tablet / Mobile (`<= 768px`):** Stacks the header vertically and collapses all multi-column grids into a single-column layout.
  - **Small Mobile (`<= 480px`):** Wraps navigation links cleanly to fit smaller phone viewports.

