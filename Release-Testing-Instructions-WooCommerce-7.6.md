WooCommerce 7.6 includes:

- [WooCommerce Blocks Updates](#woocommerce-blocks-updates)
- [WooCommerce Core Updates](#woocommerce-core-updates)

---

## WooCommerce Blocks Updates

**_Slack Workflow: WooCommerce Blocks_**

Blocks 9.8.3 [Testing instructions](https://github.com/woocommerce/woocommerce-blocks/blob/trunk/docs/internal-developers/testing/releases/983.md)

Blocks 9.8.2 [Testing instructions](https://github.com/woocommerce/woocommerce-blocks/blob/trunk/docs/internal-developers/testing/releases/982.md)

Blocks 9.8.1 [Testing instructions](https://github.com/woocommerce/woocommerce-blocks/blob/trunk/docs/internal-developers/testing/releases/981.md)

Blocks 9.8.0 [Testing instructions](https://github.com/woocommerce/woocommerce-blocks/blob/trunk/docs/internal-developers/testing/releases/980.md)

Blocks 9.7.0 [Testing instructions](https://github.com/woocommerce/woocommerce-blocks/blob/trunk/docs/internal-developers/testing/releases/970.md)

Note: Please avoid testing [this PR](https://github.com/woocommerce/woocommerce-blocks/blob/trunk/docs/internal-developers/testing/releases/970.md#show-cart-and-checkout-blocks-in-style-book-8489) from Blocks 9.7.0 as it was [reverted](https://github.com/woocommerce/woocommerce-blocks/blob/trunk/docs/internal-developers/testing/releases/980.md#revert-show-cart-and-checkout-blocks-in-style-book-8602) in Blocks 9.8.0.

---

## WooCommerce Core Updates

### _When we link directly to a Pull Request, please use the testing instructions in that Pull Request. If it mentions something like "Load this branch" you can assume the release you are testing._

### [Show message in Inventory tab for variable products](https://href.li/?https://github.com/woocommerce/woocommerce/pull/37185) #37185
**_Slack Workflow: WooCommerce Admin Start Manage_**

### [Show link to store settings when stock management is disabled](https://href.li/?https://github.com/woocommerce/woocommerce/pull/37140) #37140
**_Slack Workflow: WooCommerce Admin Start Manage_**

### [Rename “Manage stock?” label to “Stock management”](https://href.li/?https://github.com/woocommerce/woocommerce/pull/37135) #37135
**_Slack Workflow: WooCommerce Admin Start Manage_**

### [Fix duplicated global attribute](https://href.li/?https://github.com/woocommerce/woocommerce/pull/37109) #37109
**_Slack Workflow: WooCommerce Admin Start Manage_**

### [Fix the ArrayUtil::get_value_or_default method](https://href.li/?https://github.com/woocommerce/woocommerce/pull/37053) #37053
**_Slack Workflow: WooCommerce Core_**

Conduct exploratory testing of the following flows:
- Settings pages where [radio buttons](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/radio) and [checkboxes](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/checkbox) are displayed.
- The features page (WooCommerce - Settings - Advanced - Features)
- The tools page (WooCommerce - Status - Tools)

### [Fix class name in ProductDownloadsServiceProvider](https://href.li/?https://github.com/woocommerce/woocommerce/pull/37052) #37052
**_Slack Workflow: WooCommerce Core_**

(Note: this is a downloadable products regression to check that this tiny change didn't cause any issues in the main downloadable products flow):

1. As an admin, head to `WooCommerce > Settings > Payments` and enable the `Cash on delivery` payment method
2. As an admin, head to `WooCommerce > Home > Add products`, click `View more product types` and create a `Digital product`
3. As a shopper, head to the `Shop` page of your store (yourstore.com/shop/) and buy the product you created in the previous step
4. As an admin, go to `WooCommerce > Orders`, open the order you created and set the status to `Completed`
5. As a shopper, head to `My account > Downloads` (yourstore.com/my-account/downloads/) and try to download the files
6. Check that the files were successfully downloaded

### [Fix class name in ProductDownloadsServiceProvider](https://href.li/?https://github.com/woocommerce/woocommerce/pull/37052) #37052
**_Slack Workflow: WooCommerce Admin Start Manage_**

### [Add validation to enable Save attributes and Save variations buttons](https://href.li/?https://github.com/woocommerce/woocommerce/pull/37046) #37046
**_Slack Workflow: WooCommerce Admin Start Manage_**

### [Updating rest namespace for product post type to v3](https://href.li/?https://github.com/woocommerce/woocommerce/pull/37028) #37028
**_Slack Workflow: WooCommerce Admin Start Manage_**

### [Create editor skeleton on add/edit product pages](https://href.li/?https://github.com/woocommerce/woocommerce/pull/37023) #37023
**_Slack Workflow: WooCommerce Admin Start Manage_**

1. Visit the URL yourstore.com/wp-admin/admin.php?page=wc-admin&path=/add-product
2. Check that you can see the Gutenberg block editor and interact with it
3. Create a product and visit the URL yourstore.com/wp-admin/admin.php?page=wc-admin&path=/product/{productId}, where {productId} is the Id of the product that you created in the previous step
4. Check that you can see the Gutenberg block editor and interact with it

### [Fix jQuery event being erased when element was replaced after saving attributes](https://href.li/?https://github.com/woocommerce/woocommerce/pull/37019) #37019
**_Slack Workflow: WooCommerce Admin Start Manage_**

### [Fix missing padding in some buttons in TT2 with WP 5.9 and 6.0](https://href.li/?https://github.com/woocommerce/woocommerce/pull/37018) #37018
**_Slack Workflow: WooCommerce Core_**

### [[36257 redux] Add menu_order sorting option to products widget](https://href.li/?https://github.com/woocommerce/woocommerce/pull/37002) #37002
**_Slack Workflow: WooCommerce Core_**

1. Make sure you use a [theme](https://wordpress.com/support/themes/changing-themes/) compatible with widgets, like `Storefront`
2. Head to `Appearance > Widgets`
3. Add a new `Legacy Widget` block and inside the widget, select `Product list`
4. Check apart from `Date`, `Price`, `Random` and `Sales`, you can also order by `Menu order`

### [Update/use theme color for completed task strikethrough](https://href.li/?https://github.com/woocommerce/woocommerce/pull/37001) #37001
**_Slack Workflow: WooCommerce Core_**

### [Moving currencyContext to currency package and updating references](https://href.li/?https://github.com/woocommerce/woocommerce/pull/36959) #36959
**_Slack Workflow: WooCommerce Admin Start Manage_**

1. Open the [browser devtools console](https://developer.chrome.com/docs/devtools/open/#shortcuts)
2. Run through the onboarding wizard and ensure currencies display properly and there are no relevant errors thrown
3. Use [smooth generator](https://github.com/woocommerce/wc-smooth-generator) to add several dummy products and orders
   1. To create products and orders wich WC Smooth Generator, head to `Tools > WooCommerce Smooth Generator` in the admin panel
4. Conduct a brief exploratory testing session of the homescreen and ensure currencies display properly and there are no relevant errors thrown in the UI or the browser console
5. Conduct a brief exploratory testing session of Analytics reports and ensure currencies display properly and there are no relevant errors thrown in the UI or the browser console

### [Change Variations form shown in Variations tab when there are no variations created](https://href.li/?https://github.com/woocommerce/woocommerce/pull/36957) #36957
**_Slack Workflow: WooCommerce Admin Start Manage_**

### [Turn WC_Order::get_tax_location public](https://href.li/?https://github.com/woocommerce/woocommerce/pull/36953) #36953
**_Slack Workflow: WooCommerce Core_**

### [Add existing global attribute layout](https://href.li/?https://github.com/woocommerce/woocommerce/pull/36944) #36944
**_Slack Workflow: WooCommerce Admin Start Manage_**

### [Fix: variations exported as draft were imported as draft](https://href.li/?https://github.com/woocommerce/woocommerce/pull/36933) #36933
**_Slack Workflow: WooCommerce Core_**

### [Fix: can’t apply or remove a coupon whose code is “0”.](https://href.li/?https://github.com/woocommerce/woocommerce/pull/36924) #36924
**_Slack Workflow: WooCommerce Core_**

### [Fix blank screen is displayed during OBW when using WP5.9](https://href.li/?https://github.com/woocommerce/woocommerce/pull/36903) #36903
**_Slack Workflow: WooCommerce Core_**

### [Product Importer: Ensure all products in the file get processed](https://href.li/?https://github.com/woocommerce/woocommerce/pull/36839) #36839
**_Slack Workflow: WooCommerce Core_**

1. Download the test CSV file [here](https://gist.github.com/coreymckrill/ed2ba276bc97e4b8b97bb889c112b766). (The sample.csv file in this changeset won't work because the Ajax-powered importer works in batches of 30 rows, so the number of rows needs to be a multiple of 30 + 1.)
2. Note that it has 211 data rows in it (not including the headings row).
3. In WooCommerce 7.5, try importing the file:
   1. Go to All Products > Import
   2. Check the box to update existing products (this way the data rows won't actually be imported into your test site)
   3. Continue and run the import
4. You should see that 210 products were skipped, despite there being 211 products in the file.
5. Now update to the WooCommerce 7.6 version that you are testing and go through the same process. This time it should correctly show that 211 products were skipped.

### [Add a string encoding selector to the product importer](https://href.li/?https://github.com/woocommerce/woocommerce/pull/36819) #36819
**_Slack Workflow: WooCommerce Core_**

### [Create spotlight on analytics revenue report](https://href.li/?https://github.com/woocommerce/woocommerce/pull/36653) #36653
**_Slack Workflow: WooCommerce Admin Start Manage_**

### [fix/#34200-need-to-add-space-between-author-image-and-meta](https://href.li/?https://github.com/woocommerce/woocommerce/pull/34994) #34994
**_Slack Workflow: WooCommerce Core_**

1. Go to `WooCommerce > Settings > Products` and make sure “Enable product reviews” is enabled
2. Head to `Products > Add New` and add a new product
3. Go to `Products > All Products` and open the details of the product you created in the previous step
4. In that page, scroll down to the `Reviews` section and add a comment
5. Check that the spacing between the avatar looks good, and the info is not attached to the image as it is in earlier versions (like WooCommerce 7.5)
6. Head to `Product > Reviews` and check that the spacing looks good here too

### [Added woocommerce_reduce_order_item_stock action hook to let other plugin hook functionalities without looping through the order items again and again.](https://href.li/?https://github.com/woocommerce/woocommerce/pull/34721) #34721
**_Slack Workflow: WooCommerce Core_**

1. Go to `Products > Add New`
2. Fill the form to create a new product and enable the `Manage stock?` checkbox in the `Inventory` section
3. Set `Stock quantity` to `2` and save the order
4. Go to `WooCommerce > Orders`, add a new order with this product (make sure the quantity is set to `1` and set the status to `Completed`
5. Open again the product created previously and check that now the stock is `1` instead of `2`


### [fix: payments recommendations pane wrong image size](https://href.li/?https://github.com/woocommerce/woocommerce/pull/37259) #37259
**_Slack Workflow: WooCommerce Core_**

### [Remove the product block breadcrumbs and sidebar inspector](https://href.li/?https://github.com/woocommerce/woocommerce/pull/37250) #37250
**_Slack Workflow: WooCommerce Admin Start Manage_**

1. Install the WooCommerce Beta Tester plugin
2. Head to `Tools > WCA Test Helper > Features` and enable the `new-product-management-experience` feature flag
3. Navigate to the add new product page
4. Verify that the blocks breadcrumbs (beneath the header and tabs) and the sidebar blocks inspector no longer appear (see image provided in the PR)

### [Update Customers report with latest user data after editing user](https://href.li/?https://github.com/woocommerce/woocommerce/pull/37237) #37237
**_Slack Workflow: WooCommerce Admin Start Manage_**

### [add: payment transaction processor images to payment recommendations](https://href.li/?https://github.com/woocommerce/woocommerce/pull/37230) #37230
**_Slack Workflow: WooCommerce Core_**

### [Update Avalara CTA copy in tax task](https://href.li/?https://github.com/woocommerce/woocommerce/pull/37224) #37224
**_Slack Workflow: WooCommerce Core_**

### [Improve accessibility around product editor tabs](https://href.li/?https://github.com/woocommerce/woocommerce/pull/37217) #37217
**_Slack Workflow: WooCommerce Admin Start Manage_**

### [Update product rest config and template block usage](https://href.li/?https://github.com/woocommerce/woocommerce/pull/37206) #37206
**_Slack Workflow: WooCommerce Admin Start Manage_**

1. Install the WooCommerce Beta Tester plugin
2. Head to `Tools > WCA Test Helper > Features` and enable the `block-editor-feature-enabled` feature flag
3. Go to WooCommerce > Products > Add new
4. Make sure things load correctly
5. Now go to `WooCommerce > Products > All products` and click edit on a product, the block editor should load with the name correctly filled in

### [Remove accordion from “Other payment providers” in WC Pay Task](https://href.li/?https://github.com/woocommerce/woocommerce/pull/37205) #37205
**_Slack Workflow: WooCommerce Core_**

### [Prevent possible PHP warnings produced by ‘woocommerce_ajax_order_items_removed’ hook](https://href.li/?https://github.com/woocommerce/woocommerce/pull/37178) #37178
**_Slack Workflow: WooCommerce Core_**

1. Go to `WooCommerce > Orders`
2. Create a test order with a few products.
3. Open the browser's JS console and execute the following command:
   ```js
   jQuery.ajax({url: woocommerce_admin_meta_boxes.ajax_url, data: { order_id: woocommerce_admin_meta_boxes.post_id, order_item_ids: [1], action: 'woocommerce_remove_order_item', security: woocommerce_admin_meta_boxes.order_item_nonce }, type: 'POST' });  
   ```
4.
   - On `WooCommerce 7.5`, you should see a few PHP warnings like these:
      > PHP Warning:  foreach() argument must be of type array|object, string given in [...]woocommerce/includes/class-wc-ajax.php on line 1321
      > PHP Warning:  Undefined variable $item_id in [...]woocommerce/includes/class-wc-ajax.php on line 1356
      > PHP Warning:  Undefined variable $item in [...]woocommerce/includes/class-wc-ajax.php on line 1356
      > PHP Warning:  Undefined variable $changed_stock in [...]woocommerce/includes/class-wc-ajax.php on line 1356      
   - On the current `WooCommerce 7.6` version that you're testing, no warnings should be logged.
5. Confirm that you are able to add and remove products and order items from the order successfully.

### [fix: mobile app connection owner bug](https://href.li/?https://github.com/woocommerce/woocommerce/pull/37170) #37170
**_Slack Workflow: WooCommerce Core_**

### [Add onboarding support for new countries in WCPay](https://href.li/?https://github.com/woocommerce/woocommerce/pull/36906) #36906
**_Slack Workflow: WooCommerce Core_**

Note: ignore point `1` for release testing.

### [Move usePreventLeavingPage to navigation package](https://href.li/?https://github.com/woocommerce/woocommerce/pull/36752) #36752
**_Slack Workflow: WooCommerce Admin Start Manage_**

1. Install the WooCommerce Beta Tester plugin
2. Head to `Tools > WCA Test Helper > Features` and enable the `new-product-management-experience` feature flag
3. Head to `Products > Add New` and make some changes to the form without saving them
4. Click on a different menu item in the admin menu
5. Check that you are prompted to save before leaving

### [Add/Remove order coupon actions logged in notes](https://href.li/?https://github.com/woocommerce/woocommerce/pull/30642) #30642
**_Slack Workflow: WooCommerce Core_**

### [fix: added skydropx slug back to shipping partners list](https://href.li/?https://github.com/woocommerce/woocommerce/pull/37286) #37286
**_Slack Workflow: WooCommerce Core_**

1. Set up a new site, go through OBW without installing any plugins. Set your location to Mexico
2. Go to shipping task on the home screen and set up skydropx via the shipping task
3. Should succeed without any errors.

### [Remove cart2cart option from product task](https://href.li/?https://github.com/woocommerce/woocommerce/pull/37285) #37285
**_Slack Workflow: WooCommerce Core_**

### [Convert “Allow backorders?” into radio buttons](https://href.li/?https://github.com/woocommerce/woocommerce/pull/37282) #37282
**_Slack Workflow: WooCommerce Admin Start Manage_**

### [Show Stock status options as radio buttons](https://href.li/?https://github.com/woocommerce/woocommerce/pull/37278) #37278
**_Slack Workflow: WooCommerce Admin Start Manage_**

### [Filter Variations report variation attributes correctly](https://href.li/?https://github.com/woocommerce/woocommerce/pull/37223) #37223
**_Slack Workflow: WooCommerce Admin Start Manage_**

### [Add product pricing block](https://href.li/?https://github.com/woocommerce/woocommerce/pull/37211) #37211
**_Slack Workflow: WooCommerce Admin Start Manage_**

1. Install the WooCommerce Beta Tester plugin
2. Head to `Tools > WCA Test Helper > Features` and enable the `block-editor-feature-enabled` feature flag
3. Go to Products > Add new and check if the pricing and sales field show up
4. Now create a product using the classic editor and add a price and sale price, load this product in the new product block form, the price and sale price should be displayed correctly.
5. Go to WooCommerce > Settings and change the currency
6. Reload the product block editor and make sure the icons in the price field match the new currency.

### [Add a product header component to the blocks interface](https://href.li/?https://github.com/woocommerce/woocommerce/pull/37152) #37152
**_Slack Workflow: WooCommerce Admin Start Manage_**

### [Load same stylesheets in the Site Editor as in the frontend](https://href.li/?https://github.com/woocommerce/woocommerce/pull/36911) #36911
**_Slack Workflow: WooCommerce Core_**

### [Fix incorrect VAT exempt behaviour on shop page when prices are exclusive of tax.](https://href.li/?https://github.com/woocommerce/woocommerce/pull/33991) #33991
**_Slack Workflow: WooCommerce Core_**

1. Set VAT exempt on the current user using one of the below ways.
   1. Install [EU VAT Number](https://woocommerce.com/products/eu-vat-number/) and save the correct VAT number from My Account - OR
   2. Set vat exempt programmatically using a plugin like [Code Snippets](https://wordpress.org/plugins/code-snippets/):
```
add_action('init', function(){
  if (isset(WC()->customer)){
     WC()->customer->set_is_vat_exempt(true);
  }
});
```

2. Set tax options like this in Woo settings:

![image](https://user-images.githubusercontent.com/45979455/226566065-4e023a3f-85ee-48e9-9cc3-a1af8694e779.png)

3. Create a product with a price of 100 and a tax rate of 15% for testing purposes.
4. Visit the Shop page and make sure the price for the created product showing 100.

### [Revert "Add missing woocommerce_run_on_woocommerce_admin_updated hook for RemoteInboxNotificationsEngine scheduled action"](https://github.com/woocommerce/woocommerce/pull/37354) #37354
**_Slack Workflow: WooCommerce Core_**

1. Install directly the new WooCommerce version, without upgrading from a previous one.
2. Check that the Setup Wizard appears after activating WooCommerce.
3. Complete the Setup Wizard.
4. Check that you're redirected to the `WooCommerce > Home` page, you can see the `Task list` and only the first one appears as completed.



--