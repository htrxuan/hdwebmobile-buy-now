=== HDWebmobile Buy Now ===
Contributors: htrxuan
Donate link: https://paypal.me/htrxuan/20
Tags: buy now, direct checkout, skip cart, one click checkout, quick checkout
Requires at least: 6.4
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 1.0.0
Requires Plugins: woocommerce
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Add a Buy Now button that skips the cart and goes straight to checkout, with price and quantity always computed on the server from the product.

== Description ==

HDWebmobile Buy Now adds a "Buy Now" button next to Add to Cart on simple products. Clicking it clears the cart, adds exactly that one product, and takes the customer straight to checkout.

= Key Features =
* A Buy Now button next to Add to Cart on every simple product
* Clears the cart first, so checkout total always matches exactly what was clicked
* Customizable button text

= Technical & Security Highlights =
* **Nothing to tamper with.** The Buy Now link carries only the product, never a quantity or price. One item is added at its real current price.
* **Variations checked.** A variation is accepted only if it really belongs to that product.
* **Block and classic Checkout.** Buy Now adds the product to the cart and sends the shopper to your Checkout page, whichever type it is.
* **HPOS compatible.** Declared compatible with WooCommerce High-Performance Order Storage. Order data, where used, goes through the WooCommerce order API.

= Scope & Limitations =
* Simple products only in this version -- variable products need a variation chosen first
* No quantity selector by design -- always exactly one unit

= Enjoying this plugin? =
If it helps your site, please consider [leaving an honest review on WordPress.org](https://wordpress.org/support/plugin/hdwebmobile-buy-now/reviews/#new-post) -- it helps other WordPress users find it. Found a problem or have an idea? Please [open a support topic](https://wordpress.org/support/plugin/hdwebmobile-buy-now/) first so it can be fixed.

== External services ==

This plugin can connect to the WordPress.org Plugin Directory API (api.wordpress.org), but only after an administrator clicks "Look up on WordPress.org" on the WooCommerce > HDWebmobile page. The lookup asks which plugins by the author "htrxuan" are listed on WordPress.org, so newly released HDWebmobile plugins can be installed from that page. It runs at most twice a day, only while an administrator who can install plugins views that page, and it can be turned off again with "Stop looking up". The request contains only the author name, plus the information WordPress sends with every request (your site's address and WordPress version in the user agent). No store, order or customer data is sent. WordPress.org privacy policy: https://wordpress.org/about/privacy/

== Installation ==

1. Upload the plugin files to the `/wp-content/plugins/hdwebmobile-buy-now` directory, or install the plugin through the WordPress plugins screen directly.
2. Activate the plugin through the 'Plugins' screen in WordPress. WooCommerce must already be installed and active.
3. Go to **WooCommerce > HDWebmobile > Buy Now** to customize the button text.

== Frequently Asked Questions ==

= Does it work with High-Performance Order Storage (HPOS)? =
Yes. The plugin declares HPOS compatibility and uses the WooCommerce order API, so it works with both HPOS and the older posts-based order storage.

= Does it work with the block-based Cart and Checkout? =
Yes. Buy Now adds the product to the cart and sends the shopper to your Checkout page, whichever type it is.

= Will it work with my theme? =
The Buy Now button is added through WooCommerce's standard product-page hooks, so it works with classic themes and with block themes that use WooCommerce's product templates. If your theme or page builder replaces the product page with its own layout, it may not appear. Ask in the support forum and include your theme name.

= Does it send data to external services? =
No store, order or customer data is sent anywhere, and there is no tracking. The only remote request is an optional WordPress.org plugin lookup that an administrator can turn on; see the External services section.

== How to Use ==

= 1. It just appears =
The Buy Now button shows automatically on every purchasable simple product.

= 2. One click to checkout =
Clicking it takes the customer straight to checkout with exactly that product in their cart.

== Screenshots ==

1. The Buy Now button on a product page.

== Changelog ==

= 1.0.0 =
* Initial release: a direct-to-checkout Buy Now button, with quantity and price always resolved server-side.
