WooCommerce 5.9 includes:

- [WooCommerce Admin Updates](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-5.9#woocommerce-admin-updates)
- [WooCommerce Blocks Updates](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-5.9#woocommerce-blocks-updates)
- [WooCommerce Core Updates](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-5.9#woocommerce-core-updates)
- [WooCommerce Marketplace Updates](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-5.9#woocommerce-marketplace-updates)
--- 
## WooCommerce Admin Updates:

### [Add country validation to subscription inclusion #7777](https://github.com/woocommerce/woocommerce-admin/pull/7777)

[Testing Instructions here](https://github.com/woocommerce/woocommerce-admin/wiki/Release-Testing-Instructions-WooCommerce-Admin-2.8.0#store-profiler-and-product-task---include-subscriptions-7734)

### [Add status param support for dismissing all notes #7743](https://github.com/woocommerce/woocommerce-admin/pull/7743)

1. On a fresh WC installation finish the Onboarding flow, make sure you install all the free extensions (important).
1. Go to **WooCommerce > Home** and scroll down to the notes
1. Click on **Dismiss** of one of the notes and click **Dismiss all messages**
1. Click **Yes, I'm sure**
1. Note that all notes should be removed and the empty inbox message should show up (see GIF as well)
1. Click **undo** on the little notice that pops up in the bottom left, and make sure all the notes appeared again.
![dismiss-all-notes](https://user-images.githubusercontent.com/2240960/135876276-0a1844e2-128f-4cc4-814a-5a4eb032bf4e.gif)

### [Allow already installed marketing extensions to be activated #7740](https://github.com/woocommerce/woocommerce-admin/pull/7740)

1. Install one of the marketing extensions, but don't activate it.
2. Navigate to the marketing task in the task list.
3. Attempt to activate the plugin.
4. Note the successful activation.

### [Assign parent order status as children order status if refund order #7253](https://github.com/woocommerce/woocommerce-admin/pull/7253)
1. Complete the onboarding setup wizard.
1. Add some products.
1. Go to Shop page and purchase some products.
1. Go to WooCommerce->Orders.
1. Make a Refund for some orders.
1. Now go to Analytics->Revenue screen.
1. Note that Return amount is displayed.
1. Go to Analytics->Settings.
1. Select "Completed" for Excluded Statuses.
1. Click on Save settings.
1. Go to Analytics->Revenue and refresh the page.
1. "Returns" amount should get updated on the Revenue report screen

### [Check if onboarding is defined before finding themes #7818](https://github.com/woocommerce/woocommerce-admin/pull/7818)

1. On a new site install [WooCommerce 5.8.0](https://downloads.wordpress.org/plugin/woocommerce.5.8.0.zip)
1. Don't complete or start the OBW wizard
1. Switch to the latest version of WooCommerce 5.9.0 being tested.
1. Navigate to WooCommerce > Home
1. Make sure the page loads with task list, isn't blank, and there no JavaScript errors in the browser console.

### [Parse low_stock_amount to int if it exists #7817](https://github.com/woocommerce/woocommerce-admin/pull/7817)
1. Load WooCommerce and finish the onboarding
1. Create some products
1. Edit one of you products and go to Inventory tab and enable the Manage stock?, and set the Low stock threshold to 10, make sure Stock quantity is lower than the threshold
1. Go to WooCommerce > Home and hide the task list
1. Expand the Stock activity panel, the item should load correctly.
![](https://user-images.githubusercontent.com/2240960/137776133-fd62ec8a-bd4e-4953-af1c-d1c25318a3e6.png)

--- 
## WooCommerce Blocks Updates:

### Blocks 6.0.0

- [Testing instructions](https://github.com/woocommerce/woocommerce-gutenberg-products-block/blob/trunk/docs/testing/releases/600.md#feature-plugin-and-package-inclusion-in-woocommerce)

### Blocks 6.1.0

- [Testing instructions](https://github.com/woocommerce/woocommerce-gutenberg-products-block/blob/trunk/docs/testing/releases/610.md#feature-plugin-and-package-inclusion-in-woocommerce)
--- 
## WooCommerce Core Updates:

### [Fix undefined variable notice when adding a product that doesn't exist in order #30739](https://github.com/woocommerce/woocommerce/pull/307399)

1. Make sure Query Monitor is installed.
1. Go to orders screen and add new order. `wp-admin/edit.php?post_type=shop_order`
1. Click on Add items. Then Add products.
1. Don't type anything in the search box and click on Add.
1. Ensure there are no PHP notices generated from that process.

### [Use proper location for taxes when adding products via admin #30692](https://github.com/woocommerce/woocommerce/pull/30692)
** Instructions updated with those from [the fix in #31015](https://github.com/woocommerce/woocommerce/pull/31015)**

1. Install and activate [Code Snippets](https://wordpress.org/plugins/code-snippets/) plugin.
1. Add a new snippet with the following code: `add_filter( 'woocommerce_adjust_non_base_location_prices', '__return_false' );`
1. Make sure that you have the "Prices entered with tax" option set as "Yes, I will enter prices inclusive of tax" (_WooCommerce - Settings - Tax - Tax options_).
1. Let A be the country where your currently logged in user is based, and B the country where the shop is based. Create an user U based on a different country C.
1. Go to _WooCommerce - Settings - Tax - Standard rates_ and set 30% for country A, 20% for country B and 10% for country C.
1. Create a simple product, taxable with standard rates, with a price of 110.
1. Create an order from admin area, don't set any customer for it and save it ("Create" button in "Order actions").
1. Add the product you just created to the order. You should see that the price that will appear in the line item is 91,67 (110 minus 20% of taxes), and if you click "Recalculate", the tax for country B is added and the final order price is 110.
1. Remove the line item from the order
1. Set U as the order customer and save the order ("Update" button in "Order actions").
1. Add the same product to the order again. This time the price that will appear in the line item is 100 (110 minus 10% of taxes), and if you click "Recalculate", the tax for country C is added and the final order price is again 110.

### [Replace usage of "information_schema.tables" with "SHOW TABLES LIKE" #30745](https://github.com/woocommerce/woocommerce/pull/30745)


#### Setup the product attributes lookup table feature (prerequisite for testing)

1. Add the following snippet [using the code snippets plugin](https://wordpress.org/plugins/code-snippets/):

```php
add_action('woocommerce_init', function() {
    wc_get_container()
    ->get(\Automattic\WooCommerce\Internal\ProductAttributesLookup\LookupDataStore::class)
    ->show_feature();
});

```

2. Go to the _WooCommerce - Status - Tools_ page. You will see a new tool with the title "Create and fill product attributes lookup table":

![](https://user-images.githubusercontent.com/937723/116562476-794cbb80-a903-11eb-9f77-1acb0a788793.png)

3. Click the "Create" button. After the page reloads you'll see that the button is disabled and shows a number corresponding to the number of products processed so far (the table is filled in increments using scheduled actions):

![](https://user-images.githubusercontent.com/937723/116562758-bc0e9380-a903-11eb-8663-ba1f07e1c28b.png)

4. Remove the `&action=regenerate_product_attributes_lookup_table` part from the page URL and reload it until the button changes to "Regenerate" and is enabled again. At this point the table is ready for use.

![](https://user-images.githubusercontent.com/937723/125607277-b5a9d837-0779-423c-b276-0e1429518f2a.png)

5. Go to _WooCommerce - Settings - Products - Advanced_. Mark the "Use the product attributes lookup table for filtering" option and save.

![](https://user-images.githubusercontent.com/937723/124109557-90c13580-da67-11eb-8d17-50fd348455eb.png)

#### Sync the product attributes lookup table on product creation/change/deletion 
 
1. Setup some additional products, use this csv file https://raw.githubusercontent.com/woocommerce/woocommerce/dbac025535e29f5f67bdd96ba256ca4531662b4e/DATA_FOR_POC/FilterByAttributeUsingLookup_Products.csv
2. Trash a variable product
3. Create/delete/modify products and variations as follows and verify that everything continues working.
* A new product is created
* A new variation is added to a product
* A product or variation that had been trashed previously is untrashed
* The product visibility changes to "search" or "hidden"
* The attributes for a product change, this includes:
  * New attributes are added or deleted for a product
  * Terms are added or removed from the attribute definition for a product
  * The attribute changes between "used for variations" and not
  * The attributes for a variation change
4. Delete the lookup table (from the WooCommerce > Status > Tools page)

### [Include Customer VAT Exemption Status in Variable Product Price Cache Key #30889](https://github.com/woocommerce/woocommerce/pull/30889)

1. Setup a variable product with taxes:

![1](https://user-images.githubusercontent.com/19143190/71412335-2eeb6880-2645-11ea-9aed-2cb077657e6c.jpg)

2. Set prices in the store to show including taxes:

![2](https://user-images.githubusercontent.com/19143190/71412393-62c68e00-2645-11ea-8cd3-6cc8f30c3152.jpg)

3. Set up taxes for the site, it's the easiest to reproduce with just one tax rate for every location:

![tax](https://user-images.githubusercontent.com/19143190/71412888-8985c400-2647-11ea-8937-9f337f9ac8b8.jpg)

4. Use one logged in user and save a location as well as a matching VAT number in their account:

- Install EU VAT Number extension;
- Use one of the test VAT Numbers from the [EU VAT Number Test Data](https://www.braemoor.co.uk/software/vattest.php). e.g. a valid Austrian VAT Number `ATU66889218`;
- Place order using this VAT number so the address and VAT number will be saved for the user and also to see if the VAT number is valid indeed:


![4](https://user-images.githubusercontent.com/19143190/71412952-f13c0f00-2647-11ea-8f11-3ae4945c4ec1.jpg)

Order placed:

![5](https://user-images.githubusercontent.com/19143190/71412998-29435200-2648-11ea-8419-55727bd52fa6.jpg)

5. View the shop page and you should now see the variable product with no tax (user is tax exempt):


![6](https://user-images.githubusercontent.com/19143190/71413112-9951d800-2648-11ea-8be3-bdfd11970348.jpg)

6. In an incognito window view the same shop page and verify that the variable product is shown with taxes

![](https://cldup.com/nKhiIANT9Z.png)

7. Clear the transients in WooCommerce > Status > Tools:


![10](https://user-images.githubusercontent.com/19143190/71413392-e5514c80-2649-11ea-9270-dd5bd8c0a30d.jpg)

8. Refresh the incognito window and see the variable product including taxes

9. Now refresh the shop page again for the logged in user and verify the variable product still shows without taxes

--- 
## WooCommerce Marketplace Updates:

### [Text to be displayed when invalid data is entered into search input field and no search results are found #30641](https://github.com/woocommerce/woocommerce/pull/30641)

1. Go to WooCommerce -> Marketplace.
1. Search for non existing product in search field.
1. Screen displays Sorry, could not find anything. Try searching again using a different term.

### [Add ratings, reviews and icons into Marketplace's Product Cards #30840](https://github.com/woocommerce/woocommerce/pull/30840)

1. Go to _WooCommerce > Marketplace_
1. Search for "memberships"
1. Ensure you see products like _WooCommerce Memberships_ that contain:
    - icon (instead of a product image), 
    - developed by ... (with a link to a vendor page on WooCommerce.com)
    - average rating represented as stars
    - number of reviews left by customers

<img width="1393" alt="Screen Shot 2021-09-30 at 11 07 48" src="https://user-images.githubusercontent.com/15897544/135419832-fc04a96f-7281-4f94-85e7-4da6731d57ff.png">

### [Reduce Storefront banner width #30882](https://github.com/woocommerce/woocommerce/pull/30882)

1. Go to _WooCommerce > Marketplace_
1. Go to the bottom of the page
1. Confirm the Storefront banner isn't full width anymore and displays nicely
![](https://d.pr/i/NTpAhX+)
1. Confirm links to Storefront still work
1. Confirm the display is OK on large and small devices

### [Revamp Featured page in WooCommerce Marketplace #30900](https://github.com/woocommerce/woocommerce/pull/30900)

1. Open WP Admin > WooCommerce > Marketplace page, make sure that you are viewing the "Featured" section 
1. You should see something similar to the image below:
![image](https://user-images.githubusercontent.com/15897544/136460277-195c6afc-c655-4973-9adb-d8954264021b.png)

1. Try extensions search (e.g. via typing "memberships"), the page should look as expected


### [In-App Marketplace Category Banners #30938](https://github.com/woocommerce/woocommerce/pull/30938)


1. Ensure your store country is set to US `WooCommerce -> Settings`
1. In WP-Admin visit `WooCommerce -> Marketplace` and verify products are still shown
1. Now navigate to the Payments category in `WooCommerce -> Marketplace` and verify the WC Payments banner is displayed above the products, if you have WC Payments installed it should not show so test with the plugin activated and deactivated.
1. Now navigate to the Shipping category in `WooCommerce -> Marketplace` and verify the WC Services banner is displayed above the products, if you have WC Services installed already it should not show so test with the plugin activated and deactivated.

### [Change name of transient for the new version of the in-app marketplace featured content #31002](https://github.com/woocommerce/woocommerce/pull/31002)

1. On a new site install [WooCommerce 5.8.0](https://downloads.wordpress.org/plugin/woocommerce.5.8.0.zip)
1. Go to WooCommerce > Marketplace.
1. Notice the layout of the items on the page.
![](https://user-images.githubusercontent.com/1647564/138150948-4f5408cc-ce75-45fe-a2c4-3cf5c40dc65b.png)
1. Switch to the latest version of WooCommerce 5.9.0 being tested.
1. Refresh the Marketplace page.
1. Note this loads the new layout of the page.
![](https://user-images.githubusercontent.com/1647564/138151576-1285b21a-4ef2-46b6-a4b7-145fa889fcda.png)

### [Add promoted card to in-App marketplace page #30861](https://github.com/woocommerce/woocommerce/pull/30861)

1. View the Featured page of WooCommerce > Marketplace on your WooCommerce site `wp-admin/admin.php?page=wc-addons&section=_featured`.
1. In the `Discover our favorites` group you should see the two new styles of card shown in this screenshot:
![](https://user-images.githubusercontent.com/1647564/137333981-1ee3a9e4-0069-4920-8b35-a988568382d5.png)
1. View a category page like `wp-admin/admin.php?page=wc-addons&section=marketing-extensions` or search results page. You should see the two styles of card shown here at the top:
![](https://user-images.githubusercontent.com/1647564/137336982-35aa77a8-ccfa-4519-84f1-87a1411a8623.png)
