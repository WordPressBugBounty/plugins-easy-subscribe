=== Easy Subscribe ===
Contributors: devnethr, MarinMatosevic
Tags: newsletter, subscribe, email list, lead generation, subscribers
Requires PHP: 7.4
Requires at least: 6.4
Stable tag: 2.0.1
Tested up to: 7.2
License: GPLv2 or later
License URI: http://www.gnu.org/licenses/gpl-2.0.html

Collect leads and grow your email list directly inside WordPress with customizable subscription forms and built-in subscriber management.

== Description ==

**Easy Subscribe** is a lightweight WordPress plugin that helps you collect leads and grow your email list directly from your website.

Add customizable subscription forms anywhere using a simple shortcode and manage subscribers from your WordPress dashboard. No external services, API keys, or complicated integrations required.


### [DOCUMENTATION](https://devnet.hr/docs/easy-subscribe/) | [EASY SUBSCRIBE PRO](https://devnet.hr/plugins/easy-subscribe/)

## Why Easy Subscribe?

### Capture Leads Anywhere

Display subscription forms on pages, posts, landing pages, sidebars, or custom layouts using a simple shortcode.

### Keep Everything Inside WordPress

Store and manage subscribers directly from your WordPress dashboard without relying on third-party email marketing platforms.

### Launch Faster

Perfect for new websites, coming soon pages, landing pages, and businesses that want to start collecting leads immediately.

### Export Subscribers Anytime

Download subscribers as a CSV file and import them into your preferred email marketing platform whenever needed.

## Perfect For

* Small business websites
* Landing pages
* Coming soon pages
* Freelancers and agencies
* Local businesses
* Bloggers and content creators
* Anyone who wants to collect leads without external services

## PRO plan Features

Unlock advanced lead generation and subscriber management features with Easy Subscribe Pro.

* Popup forms with six ready-made designs, opened after a delay or from any button or link
* Choose where and how often popups open
* Multiple forms, and duplicate a form in one click
* Multiple subscription lists
* Last name field
* Icons in form fields
* Confirmation - redirect to URL
* Option to show only to logged-in users
* Double Opt-In
* More design options
* Customizable CSV output
* Delete subscribers
* Priority support

## Ecommerce plan: WooCommerce

The Ecommerce plan adds WooCommerce to Easy Subscribe, with everything in PRO:

* Subscribe forms on product pages, inline or in a popup, with per-product Show/Hide
* Add customers to a list automatically when they order
* Import email addresses from past orders
* Marketing consent checkbox on the classic checkout (Checkout Blocks are not supported yet)

Moving from the WooCommerce add-on? Your settings, lists, product settings and order consent are kept. While the add-on is active, it keeps handling your store. After verifying your Ecommerce license, deactivate (do not uninstall) the add-on to use the built-in module.

## Usage

1. Insert the shortcode `[easy-subscribe]` wherever you want the form to appear.
2. Customize form settings in the plugin settings page.

### Documentation

You can check Easy Subscribe documentation [here](https://devnet.hr/docs/easy-subscribe/).

### Support

We're here to help. Feel free to open a new thread on the [Support Forum](https://wordpress.org/support/plugin/easy-subscribe/).

## Reviews

Enjoying Easy Subscribe?
A quick review helps other users discover the plugin and supports future development.

Leave a [review](https://wordpress.org/support/plugin/easy-subscribe/reviews/#new-post)


Here are some other plugins we have developed that you might find useful:

- [Free Shipping Label](https://wordpress.org/plugins/free-shipping-label/) - Increase order revenue by showing your customers just how close they are to your free shipping threshold.
    - [FSL Discount Add-On](https://devnet.hr/plugins/free-shipping-label/fsl-discount) - By setting customizable thresholds for single, double, or triple-step discounts, you’ll motivate shoppers to add more to their carts.
- [Product Price History](https://wordpress.org/plugins/product-price-history/) - Track product price history with customizable charts and graphs on your WooCommerce store. Show lowest price and increase customer trust.
- [Easy Subscribe](https://wordpress.org/plugins/easy-subscribe/) - Effortlessly integrate customizable subscription forms on your WordPress site with a simple shortcode.
- [Easy Booking Calendar](https://wordpress.org/plugins/easy-booking-calendar/) - Turn any product into a reservation-ready item. This plugin adds a customizable calendar to product pages, allowing customers to select date ranges for bookings.
- [Snap Blocks](https://wordpress.org/plugins/snap-blocks/) - A lightweight plugin that lets you create reusable content blocks in WordPress.
- [PingVid](https://wordpress.org/plugins/pingvid/) - A lightweight WordPress plugin that adds a floating video widget to your site.
- [StoreFence](https://wordpress.org/plugins/storefence/) - WooCommerce customer blocklist.
- [BizNotes](https://wordpress.org/plugins/biznotes/) - Exclusive admin notes for seamless order management among multiple admins. Effortless collaboration, powered up.


== Installation ==

This plugin can be easily installed like any other WordPress integration by following the steps below:

1. Download the plugin ZIP file.
2. Go to your WordPress dashboard.
3. Navigate to **Plugins > Add New**.
4. Click **Upload Plugin** and choose the ZIP file.
5. Activate the plugin.


== Frequently Asked Questions ==

= How do I show a form in a popup? =

On Pro, open the form's Popup section and turn on Show in a popup. Pick a design, then choose when it opens: automatically after a delay, or only when a visitor clicks a button.

To open it from a button, image, text link or menu item, set the link to the popup's address shown under Button link (for example `#easy-subscribe`). Popup designs apply only to the popup; the form on your pages keeps its own style.

= Does Easy Subscribe send newsletters? =

No. Easy Subscribe is designed for collecting and managing subscribers inside WordPress. You can export subscribers as a CSV file and import them into your preferred email marketing platform whenever needed.

= Do I need a Mailchimp or other third-party account? =

No. Easy Subscribe works entirely inside WordPress and does not require any external services, API keys, or third-party integrations.

= Where are subscribers stored? =

Subscribers are stored in your WordPress database and can be managed directly from the WordPress admin area.

= Is my data deleted when I uninstall the plugin? =

No. Subscribers and settings are kept by default. To remove all Easy Subscribe data on uninstall, add this to your theme's functions.php (or a code snippet plugin) before deleting the plugin:

`add_filter( 'esub_delete_plugin_data', '__return_true' );`

= Can I export subscribers? =

Yes. You can export your subscriber list as a CSV file at any time from the Subscribers page.

= How do I display the subscription form? =

Simply place the `[easy-subscribe]` shortcode anywhere on your website. The form can be displayed on pages, posts, widgets, landing pages, or any area that supports shortcodes.

= Can I customize the form design? =

Yes. Easy Subscribe includes multiple form styles and design settings that allow you to customize colors, layouts, spacing, typography, and other visual elements to match your website.

= Can I style the form with my own CSS? =

Yes, from your theme, child theme or Appearance → Customize → Additional CSS. The form is isolated from theme styles, so target its parts with `::part()`:

`.easy-subscribe .esub-form::part(button) { background: #222; border-radius: 0; }`
`.easy-subscribe .esub-form::part(button):hover { background: #444; }`
`.easy-subscribe .esub-form::part(outline) { border-color: #222; }`

Available parts: `form`, `field` (plus `field-name`, `field-last-name`, `field-email`), `label`, `control` (field background; underline via `::before`/`::after`), `outline` (border of the Outlined style), `input`, `icon` (when Icons in fields is on), `button`, `consent`, `consent-checkbox`, `consent-text`, `message` (plus `message-success`, `message-warning`, `message-error`) and `spinner`.

To style one form only, use the wrapper class from its shortcode ID: `[easy-subscribe id="abc"]` renders in `.easy-subscribe-abc`, e.g. `.easy-subscribe-abc .esub-form::part(input)`. Text before the form is regular HTML inside `.esub-before-form`.

= Is Easy Subscribe GDPR-friendly? =

Yes. Easy Subscribe includes optional GDPR consent checkboxes. Easy Subscribe Pro also includes Double Opt-In functionality for additional compliance and subscriber verification.

= Can I create multiple forms? =

Multiple forms and subscription lists are available in Easy Subscribe Pro.

= Does Easy Subscribe work with WooCommerce? =

Yes. The Ecommerce plan includes product subscription forms, order subscriptions, historical imports and classic checkout marketing consent.

= Can I translate the form? =

Yes. Leave a text empty to use the default, translated into your site language. With WPML, texts you write yourself (field labels, messages, the text above the form and the popup text) can be translated in WPML → String Translation.

= Can I import existing subscribers? =

Currently, Easy Subscribe focuses on collecting and exporting subscribers. Subscriber import functionality is not available at this time.

== Screenshots ==

1. A signup form on a dark landing page hero, with lighter fields and your own button color.
2. A newsletter card: filled fields with icons, in your brand color.
3. A stacked form in a blog sidebar.
4. Combined layout with first and last name, underlined fields and a consent checkbox (GDPR).
5. Email only: a one-line form for a coming soon page.
6. Settings: every form with its own text, fields, style and shortcode.
7. Settings: six popup designs, position and image.
8. WooCommerce: a marketing consent checkbox at checkout.
9. Subscribers: filter by list or date and download a CSV.

== Changelog ==

= 2.0.1 =

*2026-12-07*

* Fix: List filter on the Subscribers page sometimes empty
* Fix: CSV export broke on names with a comma, quote or #
* Security: Fixed a stored XSS in the Subscribers list filter (CVE-2026-140023). Thanks to Afifudin Maarif and Wordfence
* Security: Subscribe requests can no longer choose the list, double opt-in or the confirmation link

= 2.0.0 =

*2026-11-24*

* Fix: Form not showing with block themes
* Fix: Form not showing on WordPress 6.4 and 6.5


* Add: WPML support for form texts
* Add: Style forms from your theme CSS with `::part()` (see FAQ)


* Update: Redesigned form settings
* Update: Multilingual setting removed, empty texts show translated defaults
* Update: Spam protection always on, setting removed
* Update: Custom CSS setting deprecated, saved CSS keeps working
* Update: Plugin data is kept on uninstall by default
* Update: Freemius SDK updated to the latest version


* Security: Spam check also runs on the server


* Dev: New filter `esub_delete_plugin_data`

= 1.5.7 =

*2026-08-10*

* Fix: Fixed an issue with loading frontend script dependencies

= 1.5.6 =

*2026-07-18*

* Fix: Missing domain language path
* Update: Freemius SDK updated to the latest version

= 1.5.5 =

*2026-05-05*

* Fix: Form failures caused by stale cached REST nonces

= 1.5.4 =

*2026-25-04*

* Fix: Form not rendering on some themes due to a JavaScript compatibility issue

= 1.5.3 =

*2026-20-04*

* Fix: Input fields label - vertical position
* Fix: First and last name fields not staying on the same row at breakpoint
* Add: Button width, alignment, and custom breakpoints options now available in the free version
* Update: Freemius SDK updated to the latest version
* Compatibility: WP tested up to 7.0


= 1.5.2 =

*2025-11-14*

* Fix: Cannot access offset of type string on string in inject_forms_into_content
* Update: Freemius SDK updated to the latest version
* Compatibility: WP tested up to 6.9

= 1.5.1 =

*2025-09-22*

* Fix: Ensure database tables are created properly on plugin activation
* Update: Freemius SDK updated to the latest version


= 1.5.0 =

*2025-07-24*

* Update: Language file
* Update: Freemius SDK
* Performance: WP tested up to: 6.8
* Performance: Code optimizations for better plugin efficiency
* Tweak: Admin UI styling

= 1.4.1 =

*2025-05-06*

* Add: Allow multiple form instances on the same page

= 1.4.0 =

*2025-04-03*

* Fix: Preview form
* Add: option - Double opt-in
* Add: option - Text before form
* Add: Meta table to database
* Update: Plugin settings page

= 1.3.0 =

*2025-02-28*

* Fix: Minor layout issues
* Fix: Adjust typography spacing
* Add: Option to add text before form
* Update: Plugin settings page
* Performance: WP tested up to: 6.7

= 1.2.4 =
* Update: Updated Freemius SDK to the latest version

= 1.2.2 =
* Fix: Update database error when activating plugin
* Update: Freemius SDK
* Performance: WP tested up to: 6.6

= 1.2.1 =
* Fix: small fields label position
* Add: Lighten Form Fields	option
* Add: Custom breakpoints option
* Update: Freemius SDK

= 1.2.0 =
* Fix: minor style fixes
* Add: Preview background color switcher
* Update: Database table structure
* Performance: WP tested up to: 6.5

= 1.1.1 =

- Fix: multilingual option
- Add: Honeypot Anti-Spam
- Add: Form layout options
- Add: Form style options
- Add: Freemius integration

= 1.1.0 =

- Add: Settings page
- Add: Subscribers table page
- Add: Download list of subscribers in csv file
- Update: Form styles

= 1.0.0 =

- First Launch
