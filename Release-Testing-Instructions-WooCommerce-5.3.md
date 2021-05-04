WooCommerce 5.3 includes:

- [WooCommerce Admin Updates:](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-5.3#woocommerce-admin-updates)
- [WooCommerce Product Blocks Updates:](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-5.3#woocommerce-product-blocks-updates)
  - [Blocks 4.9.0](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-5.3#blocks-490)
  - [Blocks 4.9.1](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-5.3#blocks-491)
- [WooCommerce Core Updates:](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-5.3#woocommerce-core-updates)
  - [Set US:CA as the default store location](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-5.3#set-usca-as-the-default-store-location)
  - [For non-empty shipping address do not overwrite the state or country fields with billing address data](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-5.3#for-non-empty-shipping-address-do-not-overwrite-the-state-or-country-fields-with-billing-address-data)
  - [Update the persistent cart after it's loaded on log in](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-5.3#update-the-persistent-cart-after-its-loaded-on-log-in)
  - [Prevent saved changes message when leaving page
](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-5.3#prevent-saved-changes-message-when-leaving-page)
  - [Make select2 dropdown text visible in dark mode
](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-5.3#make-select2-dropdown-text-visible-in-dark-mode)
  - [Adjust alignment issues for Twenty Twenty One](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-5.3#adjust-alignment-issues-for-twenty-twenty-one)
  - [Remove duplicate notices from cart](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-5.3#remove-duplicate-notices-from-cart)
  - [Use AJAX for Page Configuration](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-5.3#use-ajax-for-page-configuration)
  - [Update the tax rate meta when recalculating and updating order tax items](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-5.3#update-the-tax-rate-meta-when-recalculating-and-updating-order-tax-items)
  - [Update UID only for WooCommerce cookies](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-5.3#update-uid-only-for-woocommerce-cookies)
  - [Added parameter to function wc_downloadable_file_permission and filter hook woocommerce_downloadable_file_permission](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-5.3#added-parameter-to-function-wc_downloadable_file_permission-and-filter-hook-woocommerce_downloadable_file_permission)
- [WooCommerce API Updates](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-5.3#woocommerce-api-updates)
  - [Fix taxes endpoint not returning multiple postcodes/cities](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-5.3#fix-taxes-endpoint-not-returning-multiple-postcodescities)

## WooCommerce Admin Updates:

- [Payments task: include Mercado Pago](https://github.com/woocommerce/woocommerce-admin/blob/main/TESTING-INSTRUCTIONS.md#payments-task-include-mercado-pago-6572)
- [Update contrast and hover / active colors for analytics dropdown buttons](https://github.com/woocommerce/woocommerce-admin/blob/main/TESTING-INSTRUCTIONS.md#update-contrast-and-hover--active-colors-for-analytics-dropdown-buttons-6504)
- [Add gross sales column to CSV export](https://github.com/woocommerce/woocommerce-admin/blob/main/TESTING-INSTRUCTIONS.md#add-gross-sales-column-to-csv-export-6567)
- [Add customer name column to CSV export](https://github.com/woocommerce/woocommerce-admin/blob/main/TESTING-INSTRUCTIONS.md#add-customer-name-column-to-csv-export-6556)
- [Refactor profile wizard benefits step and add tests](https://github.com/woocommerce/woocommerce-admin/blob/main/TESTING-INSTRUCTIONS.md#refactor-profile-wizard-benefits-step-and-add-tests-6583)
- [Add filter to profile wizard steps](https://github.com/woocommerce/woocommerce-admin/blob/main/TESTING-INSTRUCTIONS.md#add-filter-to-profile-wizard-steps-6564)
- [Improve WC Shipping & Tax logic](https://github.com/woocommerce/woocommerce-admin/blob/main/TESTING-INSTRUCTIONS.md#improve-wc-shipping--tax-logic-6547)
- [Remove mobile activity panel toggle](https://github.com/woocommerce/woocommerce-admin/blob/main/TESTING-INSTRUCTIONS.md#remove-mobile-activity-panel-toggle-6539)
- [Add preview site button on the appearance task](https://github.com/woocommerce/woocommerce-admin/blob/main/TESTING-INSTRUCTIONS.md#add-preview-site-button-on-the-appearance-task-6457)
- [Store profiler - Added MailPoet to new Business Details step](https://github.com/woocommerce/woocommerce-admin/blob/main/TESTING-INSTRUCTIONS.md#store-profiler---added-mailpoet-to-new-business-details-step-6515)
- [Store profiler - Added MailPoet to Business Details step](https://github.com/woocommerce/woocommerce-admin/blob/main/TESTING-INSTRUCTIONS.md#store-profiler---added-mailpoet-to-business-details-step-6503)
- [Fix summary number style regression on analytics reports](https://github.com/woocommerce/woocommerce-admin/blob/main/TESTING-INSTRUCTIONS.md#fix-summary-number-style-regression-on-analytics-reports-5913)
- [Update payment card style on mobile](https://github.com/woocommerce/woocommerce-admin/blob/main/TESTING-INSTRUCTIONS.md#update-payment-card-style-on-mobile-6413)
- [Navigation: Correct error thrown when enabling](https://github.com/woocommerce/woocommerce-admin/blob/main/TESTING-INSTRUCTIONS.md#navigation-correct-error-thrown-when-enabling-6462)
- [Deprecate Onboarding::has_woocommerce_support](https://github.com/woocommerce/woocommerce-admin/blob/main/TESTING-INSTRUCTIONS.md#deprecate-onboardinghas_woocommerce_support-6401)
- [Set up tasks can now navigate back to the home screen](https://github.com/woocommerce/woocommerce-admin/blob/main/TESTING-INSTRUCTIONS.md#set-up-tasks-can-now-navigate-back-to-the-home-screen-6397)
- [Add Ireland to Square payment method](https://github.com/woocommerce/woocommerce-admin/blob/main/TESTING-INSTRUCTIONS.md#add-ireland-to-square-payment-method-6559)
- [Add paystack as payment option for African countries](https://github.com/woocommerce/woocommerce-admin/blob/main/TESTING-INSTRUCTIONS.md#add-paystack-as-payment-option-for-african-countries-6579)
- Update target audience of business feature step (UPDATED for 5.3 RC.2)
  - [For 5.3 RC.2 this has been reverted](https://github.com/woocommerce/woocommerce-admin/pull/6901). See also:[Original Instructions are here, for Scenario 1 use a USA address, for Scenario 2 use one of the following countries: 'AU', 'CA', 'GB', 'IE', 'NZ'.](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-5.2#update-target-audience-of-business-feature-step-6508)
- [Disable the continue button when plugins are being installed/activated](https://github.com/woocommerce/woocommerce-admin/pull/6838)

***

## WooCommerce Product Blocks Updates:

When using the testing instructions below, test only those cases presented in the section called "Feature plugin and package inclusion in WooCommerce core". There is no need to test cases in the "Smoke Testing" or "Feature plugin only" section since they are not a part of WooCommerce Core.

#### Blocks 4.9.0
- [Testing instructions](https://github.com/woocommerce/woocommerce-gutenberg-products-block/blob/trunk/docs/testing/releases/490.md)

#### Blocks 4.9.1

- [Testing instructions](https://github.com/woocommerce/woocommerce-gutenberg-products-block/blob/trunk/docs/testing/releases/491.md)
  - You will need the Elementor Plugin

![](https://cldup.com/uOzLPPee2j.png)

***

## WooCommerce Core Updates:

#### Set US:CA as the default store location 

PR: https://github.com/woocommerce/woocommerce/pull/29654

1. After activating the plugin, you will see the Setup Wizard.
1. Click the link at the bottom to skip it.
1. Go to /wp-admin/admin.php?page=wc-settings
1. Ensure the Country / State shows United States (US) - California as the default.
1. Note if any other Internationalization defaults don't match what would be expected for that location e.g currency.

#### For non-empty shipping address do not overwrite the state or country fields with billing address data

PR: https://github.com/woocommerce/woocommerce/pull/29605

1. Create a customer account and ensure shipping is set up for the store.
1. Add and save billing and shipping address for a country which county/state is optional (e.g. UK), supplying a county/state for the billing address but not for the shipping address.
1. Purchase a product.
1. The billing county/state is not copied over to the shipping address.

#### Update the persistent cart after it's loaded on log in

PR: https://github.com/woocommerce/woocommerce/pull/29517

1. While logged into a customer account (admin accounts won't work). Add a standard simple product to your cart.
1. Log out.
1. While logged in as admin, edit the product and set its status to draft. (https://d.pr/i/2WK27E)
1. Log back into the customers' account.
1. You'll be presented with this notice https://d.pr/i/5DCUEN. You should only see this the first time you log in. If you continue to log in and out subsequent logins won't display the notice.

#### Prevent saved changes message when leaving page

PR: https://github.com/woocommerce/woocommerce/pull/29510

1. Go to woocommerce->settings->shipping and add a shipping zone with a shipping method.
1. After seeing the "Save Changes" button disables, try to navigate away from this page.
1. Ensure you're not seeing any save changes message pop up from the browser.

#### Make select2 dropdown text visible in dark mode

PR: https://github.com/woocommerce/woocommerce/pull/29497

1. Enable Twenty Twenty One theme.
1. Go to Customizer->Colors & Dark Mode and enable dark mode.
1. Check the Select2 dropdown address fields e.g. `Country / Region` on cart (change address), checkout, my account (edit address) pages.
1. Ensure when in dark mode, the text is showing correctly.

#### Adjust alignment issues for Twenty Twenty One

PR: https://github.com/woocommerce/woocommerce/pull/29485

1. Activate Twenty Twenty One theme.
1. Add couple products to the cart and go to the cart
1. Ensure the table header rows are left aligned instead of center aligned. Refer to the images in PR.
1. Go through with the checkout.
1. Go to My Account and review the order you have just placed.
1. Ensure the table header rows are left aligned instead of center aligned. Refer to the images in PR.

#### Remove duplicate notices from cart

PR: https://github.com/woocommerce/woocommerce/pull/29480

1. Setup shipping with a valid zone/method.
1. Enable shipping debug mode by going to woocommerce->settings->shipping->shipping options
1. Add several items to the cart and navigate there
1. You should see the shipping debug message/notice of what zone location was detected.
1. Try deleting an item from the cart with the X button. After the AJAX process and the item is removed, ensure you are not seeing duplicate shipping debug message/notice.

#### Use AJAX for Page Configuration

PR: https://github.com/woocommerce/woocommerce/pull/29181

1. Review WooCommerce > Settings > Advanced
1. Ensure page dropdowns are searchable selects.
1. Ensure you can clear the currently selected page.
1. Ensure you can only select one page at a time.
1. Ensure excludes are working correctly. For example cart page should not show checkout page as available. And checkout page should not show cart page as available.
1. Ensure you see the page ID next to the page name.
1. Ensure page dropdowns still save correctly
1. Go to the frontend and ensure these pages are indeed set correctly by loading them.

#### Update the tax rate meta when recalculating and updating order tax items

PR: https://github.com/woocommerce/woocommerce/pull/27985

1. Enable taxes and set an applicable 10% tax rate. https://d.pr/i/Rwuijd
1. Manually create an order with a pending payment status and a simple product. Calculate totals and create order. https://d.pr/i/lzGjRq
1. Change the tax rate to 5%. https://d.pr/i/wPvs98
1. Recalculate the order totals using the recalculate button in the edit order line item metabox. The tax amount is recalculated correctly. https://d.pr/i/aF0Ypt

#### Update UID only for WooCommerce cookies

PR: https://github.com/woocommerce/woocommerce/pull/29542

1. As a logged out shopper add some products to cart.
2. Log in as a shopper with an account
3. Check cart contents was maintained after logging in.

#### Added parameter to function wc_downloadable_file_permission and filter hook woocommerce_downloadable_file_permission

PR: https://github.com/woocommerce/woocommerce/pull/23188

1. Create an order for a downloadable product.
1. Open the order details in the admin area, and revoke access to the download for the user ("Revoke access" button in the "Downloadable product permissions" box)
1. Try to grant access to the same product again and the permission is successfully granted.



***

## WooCommerce API Updates:

#### Fix taxes endpoint not returning multiple postcodes/cities

PR: https://github.com/woocommerce/woocommerce/pull/27751


1. In WooCommerce admin go to Settings - Tax - Standard Rates and create 3 rates: one with no cities or postcodes specified, another one with one city and one postcode, and one with two cities and two postcodes (separate them with a semicolon, `;`).

2. Temporarily add this at the ned of your woocommerce.php file, this way you won't have to bother about REST API authentication: `add_filter('woocommerce_rest_check_permissions', function() {return true;}, 10, 0 );` (note that this will cause a bunch of unit tests to fail)

3. Retrieve the taxes via the `/wp-json/wc/v3/taxes` endpoint and verity that the results are consistent:

For no city and no postcode:

```json
 {
    "postcode": "",
    "city": "",
    "postcodes": [],
    "cities": []
}
```

For one city and postcode:

```json
 {
    "postcode": "1111",
    "city": "OSAKA",
    "postcodes": [
      "1111"
    ],
    "cities": [
      "OSAKA"
    ],
}
```

For two cities and postcodes:

```json
{
    "postcode": "2222",
    "city": "KOBE",
    "postcodes": [
      "1111",
      "2222"
    ],
    "cities": [
      "OSAKA",
      "KOBE"
    ],
```
