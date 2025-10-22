Barb Lux Collection — Add-to-Cart site with PayPal Checkout
----------------------------------------------------------
This static site implements a client-side cart stored in localStorage.
When the customer clicks 'Proceed to PayPal' the site builds a PayPal cart upload form and submits it to PayPal.

PayPal business email used: kevaneshalashay@yahoo.com

How it works:
- The cart is stored locally (no server).
- 'Proceed to PayPal' generates a form with cmd=_cart&upload=1 plus item_name_1, amount_1, quantity_1 ... and submits to PayPal.
- PayPal processes payment and returns users to PayPal. Optionally you can configure PayPal return URLs via your PayPal account settings.

How to customize:
- Edit products in 'script.js' PRODUCTS constant or change product markup in shop/index pages.
- Replace images in assets/ or use your own URLs.

Files included:
- index.html, shop.html, cart.html, about.html, contact.html
- styles.css, script.js
- assets/logo.png (your logo)