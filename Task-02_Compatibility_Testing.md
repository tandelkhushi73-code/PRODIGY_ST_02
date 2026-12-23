# Task-02: Conduct Compatibility Testing for a Basic Web Page

**Website Tested:** https://shoplane-by-lassie.netlify.app/

## 1. Browser & Device Test Results

The ShopLane e-commerce web page was tested across different browsers and devices to check layout, links, and basic features:

| Test ID | Device | Browser | Layout & Links Check | Features Check | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| CT_01 | Desktop | Chrome | Banner slider, Clothing, and Accessories cards line up properly. All header and footer links work. | Product click, Add to Cart button, and cart item count update smoothly. | PASS |
| CT_02 | Desktop | Firefox | Page sections load cleanly and all product images display without distortion. | Banner auto-slide, search bar, and checkout flow work properly. | PASS |
| CT_03 | Desktop | Safari | Good alignment across header, product grid, and footer links. | Product details page, Add to Cart, and Place Order work without issues. | PASS |
| CT_04 | Desktop | Edge | Matches Chrome layout. No broken images or dead links found. | Navigation links, cart badge, and order confirmation work smoothly. | PASS |
| CT_05 | Tablet | Chrome / Safari | Product cards adjust neatly to screen width and banner images fit well. | Touch taps on product cards and cart icon work properly. | PASS |
| CT_06 | Mobile | Chrome / Safari | Product cards stack cleanly on smaller screens and all links remain clickable. | Product page view, Add to Cart, and Place Order buttons work properly. | PASS |

## 2. Findings & Recommended Fixes

Only small visual differences were found during testing, along with simple fixes for each:

| Browser / Device | Severity | Finding | Recommended Fix |
| :--- | :--- | :--- | :--- |
| Mobile (Small Screens) | Minor | The top search bar and navigation links look slightly tight on narrow mobile screens. | Use a collapsible menu icon or stack the search bar below the logo on small screen sizes. |
| Safari (macOS / iOS) | Minor | Card shadow borders and price text look slightly lighter compared to Chrome and Edge. | Set consistent box-shadow and font-weight values in the CSS stylesheet. |
| Firefox (Desktop) | Minor | The banner slider dots show a small dotted focus ring when clicked. | Add a clean custom focus style in CSS so buttons and dots look uniform across browsers. |
