* [WooCommerce Admin Updates](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-5.5#woocommerce-admin-updates)
  - [Add target to the button to open it in a new tab #7110](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-5.5#add-target-to-the-button-to-open-it-in-a-new-tab-7110)
  - [Remote Fee Extensions List #7144](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-5.5#remote-fee-extensions-list-7144)
  - [Set target to blank for the external links #6999](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-5.5#set-target-to-blank-for-the-external-links-6999)
  - [Exclude WC Shipping for store that are only offering downloadable products #6917](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-5.5#exclude-wc-shipping-for-store-that-are-only-offering-downloadable-products-6917)
  - [Redirect users to WooCommerce Home after setting up a payment method #6891](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-5.5#redirect-users-to-woocommerce-home-after-setting-up-a-payment-method-6891)
  - [Disable the continue btn when plugins are being installed/activated #6838](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-5.5#disable-the-continue-btn-when-plugins-are-being-installedactivated-6838)
  - [Business features uncheck creative mail by default #7139](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-5.5#business-features-uncheck-creative-mail-by-default-7139)
  - [Fix an issue with OBW when wc-pay and Jetpack are both being installed. #6957](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-5.5#fix-an-issue-with-obw-when-wc-pay-and-jetpack-are-both-being-installed-6957)
* [WooCommerce Blocks Updates](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-5.5#woocommerce-blocks-updates)
  - [Fix Product Categories List display issues in WP 5.8.](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-5.5/#fix-product-categories-list-display-issues-in-wp-58-4335)
  - [Make Product Categories List links unclickable in the editor](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-5.5/#make-product-categories-list-links-unclickable-in-the-editor-4339)
  - [Load woocommerce.css in Site editor](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-5.5/#load-woocommercecss-in-site-editor-4345)
  - [Fix an issue where an attempt to add an out-of-stock product to the cart was made when clicking the "Read more" button](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-5.5/#fix-an-issue-where-an-attempt-to-add-an-out-of-stock-product-to-the-cart-was-made-when-clicking-the-read-more-button-4265)
* [WooCommerce Core Updates](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-5.5#woocommerce-core-updates)
  - [Add cancelled status for bulk actions closes #29928](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-5.5/#add-cancelled-status-for-bulk-actions-closes-29928)
  - [Hide PayPal Standard on new installs](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-5.5/#hide-paypal-standard-on-new-installs)
  - [Set header cache-control for cart/checkout pages closes #29484](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-5.5/#set-header-cache-control-for-cartcheckout-pages-closes-29484)
  - [Remove Curaçao postcode](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-5.5/#remove-cura%C3%A7ao-postcode)
  - [ Update restock logic during refunds closes #29502](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-5.5/#update-restock-logic-during-refunds-closes-29502)

***

## WooCommerce Admin Updates

### Add target to the button to open it in a new tab #7110

1. Navigate to WooCommerce -> Settings -> Payments
2. Wait a few seconds until the Recommended ways to get paid section appears.
3. Click on the See more options button.
4. A new tab/window should open.

### Remote Fee Extensions List #7144

1. Make sure you have Marketplace suggestions turned off `wp option set woocommerce_show_marketplace_suggestions no`
2. Set your store to a US address
3. Be sure to deactivate the following extensions if they are active

-   WooCommerce Payments
-   WooCommerce Services
-   Jetpack
-   Mailpoet
-   Facebook for WooCommerce
-   Google Listings and Ads
-   Mailchimp for WooCommerce
-   Creative Mail

5. Set product types to "Physical" at `/wp-admin/admin.php?page=wc-admin&path=%2Fsetup-wizard&step=product-types`
6. Set the industry to anything other than CBD at `/wp-admin/admin.php?page=wc-admin&path=%2Fsetup-wizard&step=industry`

#### Scenario 1: Default functionality remains

1. Go to Business Details step of the OBW `/wp-admin/admin.php?page=wc-admin&path=%2Fsetup-wizard&step=business-features`
2. Click on "Free features" tab
3. Click the dropdown "Add recommended business features to my site" to see the list of free extensions.
4. See 9 total suggestions

<img width="520" alt="Screen Shot 2021-05-28 at 12 18 57 PM" src="https://user-images.githubusercontent.com/1922453/119912118-ea3ccd00-bfae-11eb-979c-82d2cb85ed4c.png">

#### Scenario 2: Default functionality remains

1. Turn Marketplace Suggestions on `wp option set woocommerce_show_marketplace_suggestions yes`
2. Repeat steps in Scenario 1 and see the same result

#### Scenario 3: CBD industry

1. Select CBD industry only at `/wp-admin/admin.php?page=wc-admin&path=%2Fsetup-wizard&step=industry`
2. Visit the free features of Business Details and see that WooCommerce Payments is no longer being shown
3. Add another industry in addition to CBD and confirm WooCommerce Payments is still not being shown

#### Scenario 4: Downloads Product Type

1. Set the product type to "downloads" only at `/wp-admin/admin.php?page=wc-admin&path=%2Fsetup-wizard&step=product-types`
2. Visit the free features of Business Details and see that WooCommerce Shipping is not shown
3. Add another product type, such as "physical" and confirm WooCommerce Shipping is now being shown

#### Scenario 5: Location

1. Set your store location to South Africa
2. Confirm WooCommerce Payments, WooCommerce Services Shipping, and WooCommerce Services Tax are not shown.

#### Scenario 6: Extension already activated

1. Install and activate Jetpack
2. Confirm Jetpack in not show in Free features list

### Set target to blank for the external links #6999

1. Clone this repository.
2. Complete the OBW
3. Navigate to WooCommerce -> Home
4. Hide the Setup task list on the Home screen.
5. Note that the Store Management section appears on the Home screen.
6. Click on the Visit My Store link.
7. Observe that the link opens in a new tab.

### Exclude WC Shipping for store that are only offering downloadable products #6917

1. Start OBW and enter an address that is in the US.
2. Choose "food and drink" from the Industry
3. Choose "Downloads" from the Product Types step.
4. When you get to the Business Details step, expand "Add recommended business features to my site" by clicking the down arrow.
5. Note that "WooCommerce Shipping" is not listed.

### Redirect users to WooCommerce Home after setting up a payment method #6891

1. Navigate to WooCommerce -> Home and choose "Set up payments".
2. Click one of the payment methods and go through the setup process.
3. You should be redirected to WooCommerce Home with a notice when you are done.

### Disable the continue btn when plugins are being installed/activated #6838

1. In OBW fill out store details with a USA address
2. Click Continue and select Fashion, apparel, and accessories,
3. Click Continue, and select Physical products, and continue.
4. The business details tab should show a Business details tab, and a Free features tab (disabled at first)
5. Select 1-10 for the first dropdown, and No for the second, and click Continue.
6. Make sure the "Add recommended business features to my site is ticked
7. Click Continue, before the page redirects click Continue again
8. Confirm no error has been recorded in your browser console.

### Business features uncheck creative mail by default #7139

2. Complete the OBW until you get to the business details step.
2. Continue setup until the Business Detail step.
3. Open `Free Features` tab and toggle dropdown for `Add recommended business features to my site`.
4. Observe that the list have `Creative Mail` unchecked by default.

### Fix an issue with OBW when wc-pay and Jetpack are both being installed. #6957

-   Complete the OBW until you get to the business details step.
-   Deselect "Add recommended business features to my site", and select only Jetpack and WooCommerce Payments for installation.
-   The plugins should be installed and activated correctly, and you should be able to continue in the flow.

***

## WooCommerce Blocks Updates

### Fix Product Categories List display issues in WP 5.8. ([4335](https://github.com/woocommerce/woocommerce-gutenberg-products-block/pull/4335))

1. With Gutenberg and TT1 Blocks, go to the Site Editor.
2. Add a Product Categories List block.
3. Set the `Show category images` attribute to true.
4. Verify images have the correct size:

| Before | After |
| --- | --- |
| ![Screenshot of Products Categories List rendering huge images](https://user-images.githubusercontent.com/3616980/121377547-b6fd2500-c942-11eb-8823-1dec7e8f4e72.png) | ![Screenshot of Products Categories List rendering images of the correct size](https://user-images.githubusercontent.com/3616980/121376793-1a3a8780-c942-11eb-914b-911192b07250.png) |

5. With the same theme, add the Product Categories List block to a post or page and verify there is no bottom space between the image and the border.

| Before | After |
| --- | --- |
| ![Screenshot of Products Categories List images having a border offset](https://user-images.githubusercontent.com/3616980/121377492-ac429000-c942-11eb-86ac-8075341ab1ac.png) | ![Screenshot of Products Categories List images without the border offset](https://user-images.githubusercontent.com/3616980/121376865-2c1c2a80-c942-11eb-9f6e-79c51bfa2a49.png) |

### Make Product Categories List links unclickable in the editor. ([4339](https://github.com/woocommerce/woocommerce-gutenberg-products-block/pull/4339))

1. Add the Product Categories List block to a post or page.
2. Try to click on a Category Link.<br>
![Scheenshot of pointer cursor over a category name](https://user-images.githubusercontent.com/3616980/121380040-d8f7a700-c944-11eb-98e1-24736043dc0a.png)
3. Verify you can't click on it and you aren't redirected to the Category page.

### Load woocommerce.css in Site editor. ([4345](https://github.com/woocommerce/woocommerce-gutenberg-products-block/pull/4345))

1. Make sure you are using the latest version of WooCommerce `trunk`.
2. Enable a block-based theme (ie: TT1 Blocks) and Gutenberg.
3. Go to the Site Editor.
4. Add a Reviews block and verify rating stars are rendered correctly.

| Before | After |
| --- | --- |
| ![Screenshot where rating stars are replaced by S](https://user-images.githubusercontent.com/3616980/121849894-3cd6f280-ccec-11eb-81e4-de37f47ef9d3.png) | ![Schreenshot where rating stars are rendered correctly](https://user-images.githubusercontent.com/3616980/121849806-1fa22400-ccec-11eb-9359-007a4c6dd8a7.png) |

### Fix an issue where an attempt to add an out-of-stock product to the cart was made when clicking the "Read more" button. ([4265](https://github.com/woocommerce/woocommerce-gutenberg-products-block/pull/4265))

1. Go to 'WooCommerce > Settings > Products > Enable AJAX add to cart buttons on archives
2. Edit a page and add a 'Products by Category' block (choose a category with an out of stock product)
3. On the front-end, go to the page and click on the out of stock product's "Read more" link
4. Verify you cannot see the spinner on the button and when redirected on the product page, the WooCommerce error message does not show.

***

## WooCommerce Core Updates

### Add cancelled status for bulk actions closes #29928

1. Go to your list of orders page `/wp-admin/edit.php?post_type=shop_order`.
2. Select a few orders by checking the bulk action checkbox on each one.
3. Click on the `Bulk actions` dropdown. Select `Change status to cancelled`.
4. Click on `Apply`.
5. Ensure all the selected orders now have a status of `Cancelled`.

### Hide PayPal Standard on new installs

1. On a fresh WP site, install WC 5.5
2. Either complete the set-up wizard or skip it. 
3. Go to `WooCommerce > Settings > Payments`. 
4. PayPal Standard won't appear as an option.
5. On an existing store, upgrade to 5.5
3. Go to WooCommerce > Settings > Payments. 
4. PayPal Standard will be listed.

### Set header cache-control for cart/checkout pages closes #29484

1. Using Chrome, add several items to the cart.
2. Go to the cart page and remove/delete one of the items and go to checkout page.
3. Click the back button on your Chrome browser.
4. Ensure the item you removed/deleted is still gone.

### Remove Curaçao postcode

1. Change your country to Curaçao
2. Postcode and state are not required on the checkout form

### Update restock logic during refunds closes #29502

1. Create an order with an item that keeps stocks.
2. Go to the order and do a refund on the line item reducing the stock by 1. Ensure to uncheck the box that says `Restock refunded items`.  Click the `Refund manually` button.
3. Note stock count for the product stays the same and not restocked.
4. On the same order click the `Update` button. Ensure stock count remains the same for the product and not restocked.
5. Manually edit the quantity of the product line item. Reduce it by 1. Click on `Save` button on the bottom. Ensure stock is increased for the product.
6. Click on `Update` button. Ensure stock count remains the same for the product and not restocked.
7. Manually edit the quantity of the product line item again and this time increase it by 1. Click on `Save` button on the bottom. Ensure stock is decreased for the product.
8. Click on `Update` button. Ensure stock count remains the same for the product and not restocked.