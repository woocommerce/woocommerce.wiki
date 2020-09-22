WooCommerce 4.6 includes: 

- [WooCommerce Admin Improvements](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.6#woocommerce-admin-improvements)
  - [WCA - Mobile App Banner for iOS and Android](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.6#mobile-app-banner-for-ios-and-android)
  - [WCA - Free Shipping Setup in Onboarding](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.6#free-shipping-setup-in-onboarding)
- [Updates to WooCommerce Product Blocks](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.6#updates-to-woocommerce-product-blocks)
- [WooCommerce Core Bug Fixes TBD:](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.6#woocommerce-core-bug-fixes)
  - [PayPal Gateway - protect code against a fatal error if WooCommerce is unable to communicate with PayPal](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.6#paypal-gateway---protect-code-against-a-fatal-error-if-woocommerce-is-unable-to-communicate-with-paypal)
  - [Using tax classes with some non-ASCII characters](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.6#using-tax-classes-with-some-non-ascii-characters)

***


## WooCommerce Admin Improvements


### WCA - Mobile App Banner for iOS and Android

This step requires using a physical device running iOS and/or Android - or access to an emulator.

- On a site with 4.6 installed, visit a *non WooCommerce* like the Post listing page. Verify you do not see the mobile app banner.
- Open any WooCommerce page, and verify the mobile app banner is displayed:

![](https://cldup.com/VzK5Rkd27e-3000x3000.png)

- Click the install button, and verify the app store is opened to the WooCommerce App
- Back on the test site, refresh the WooCommerce page, and verify the app banner is no longer shown.

### WCA - Free Shipping Setup in Onboarding

Some new logic has been added to the onboarding wizard to automatically setup a free shipping zones for sites that meet the following criteria:

* "Physical" was selected as a product type
* No existing shipping zones (except for "Locations not covered by your other zones", which is a system shipping zone that can't be deleted)

__To Test__

- Use a fresh install of WooCommerce, and proceed through the onboarding setup wizard to the third step _Product Types_ and be sure to select "Physical Products". 
- After finishing the onboarding setup wizard, proceed to WooCommerce > Settings > Shipping and verify a free shipping zone has been auto-configured:

![](https://cldup.com/M3_Zd8h_NB-3000x3000.png)

- Next visit the WooCommerce homescreen and verify that you see the Shipping Setup task is marked as complete, and a note is in the inbox prompting you to verify shipping settings:

![](https://cldup.com/2NaFkn11U2-3000x3000.png)

***

## Updates to WooCommerce Product Blocks

These testing instructions are based on the testing instruction published specifically for WooCommerce Products Blocks 3.4.0, 3.3.0, and 3.2.0.
Anything referencing Cart and Checkout blocks do not need tested as a part of the WooCommerce core release.

With that in mind we are linking directly to the sections applicable to WooCommerce Core

- 3.4.0
  - [Fix product reviews schema date fields to use new (WP 5.5) date-time format.](https://github.com/woocommerce/woocommerce-gutenberg-products-block/blob/main/docs/testing/releases/340.md#fix-product-reviews-schema-date-fields-to-use-new-wp-55-date-time-format-3109)
  - [Merge ProductPrice atomic block and component. Steps 2, 3, and 4 only](https://github.com/woocommerce/woocommerce-gutenberg-products-block/blob/main/docs/testing/releases/340.md#merge-productprice-atomic-block-and-component-3065)
- 3.3.0
  - [All Products block: Can now customize text size, color and alignment in Product Price child block.](https://github.com/woocommerce/woocommerce-gutenberg-products-block/blob/main/docs/testing/releases/330.md#all-products-block-can-now-customize-text-size-color-and-alignment-in-product-price-child-block--)
- 3.2.0
  - [All Products Updates](https://github.com/woocommerce/woocommerce-gutenberg-products-block/blob/main/docs/testing/releases/320.md#all-products---)

***

## WooCommerce Core Bug Fixes

### PayPal Gateway - protect code against a fatal error if WooCommerce is unable to communicate with PayPal
https://github.com/woocommerce/woocommerce/pull/27616
This is a fix to prevent a fatal error occurring in sites that for some reason are unable to communicate with PayPal. 
There isn't an easy way to test this but as it is related to PayPal payments we should make sure PayPal payments continue to work as expected.
[Details for setting up PayPal are here on WooCommerce Docs](https://docs.woocommerce.com/document/paypal-standard/)
For testing you can enable PayPal Sandbox so that no payment/money is taken. To use Sandbox mode, you need a separate sandbox account via [PayPal Sandbox](https://developer.paypal.com/). 

### Using tax classes with some non-ASCII characters
https://github.com/woocommerce/woocommerce/pull/27615
This is a fix that allows you to now assign to a product a tax class that contains non-ASCII characters.
To test:
1. Create a tax class which uses non-ASCII characters
  1. Go to WooCommerce > Settings > Tax > Tax options > Additional tax classes
  1. Add new rate using non-ASCII characters. Example: Ψηφιακά προϊόντα. Use GR for country, 24% and tax as the label.
  1. Save Changes
1. Edit a product and assign it the class we created.
  1. Create a new product or editing an existing one
  1. In the "General" tab, go to the "Tax class" field and select the class you created above.
  1. Save/Update the product.
  1. When the page reloads, observe that the Tax class is set to the one we created as hasn't changed to `Standard` or any other class.
