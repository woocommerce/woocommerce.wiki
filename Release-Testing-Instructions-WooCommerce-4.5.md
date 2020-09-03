WooCommerce 4.5 includes: 

- [WooCommerce Admin Improvements:](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.5#woocommerce-admin-improvements)
  - [WCA - Add ToS agreement copy to the WCPay setup task](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.5#wca---add-tos-agreement-copy-to-the-wcpay-setup-task) - added in RC.5
  - [WCA - New marketing copy for the Kliken Google Ads plugin](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.5#wca---new-marketing-copy-for-the-kilken-google-ads) - added in RC.4
  - [WCA - Handle user deletion](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.5#wca---handle-user-deletion) - added in RC.4
  - [WCA - Tweak: Remove industry option for travel](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.5#wca---remove-industry-option-for-travel) - added in RC.3
  - [WCA - Fix: Show usage modal when skipping the OBW](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.5#wca---fix-show-usage-modal-when-skipping-the-obw) - added in RC.3
  - [WCA - Fix: Padding on finish, forward, and back buttons on the welcome modal in Safari](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.5#wca---fix-padding-on-finish-forward-and-back-buttons-on-the-welcome-modal-in-safari) - added in RC.3
  - [WCA - Onboarding: Do not show extensions bundle test if CBD is selected](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.5#wca---do-not-show-extensions-bundle-test-if-cbd-is-selected) - added in RC.3
  - [WCA - Fix: Admin order page shipping label prompt compatibility with WCS 1.24](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.5#wca---admin-order-page-shipping-label-prompt-compatibility) - added in RC.3
  - [WCA - Tweak: Remove the Composite products option from the onboarding wizard](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.5#wca---remove-composite-products)
  - [WCA - Setup Payments: Add eWAY for AU/NZ Stores](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.5#wca---add-eway-for-aunz-stores)
  - [WCA - Task list - add a shortcut back to store setup](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.5#wca---task-list---add-a-shortcut-back-to-store-setup)
  - [WCA - Display modal with more info about the new homescreen](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.5#wca---display-modal-with-more-info-about-the-new-homescreen)
  - [WCA - Added personalization to purchase extension task](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.5#wca---added-personalization-to-purchase-extension-task)
  - [WCA - Activity Panel - event tracking improved](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.5#wca---activity-panel---event-tracking-improved)
  - [WCA - Use clipRule and fillRule props](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.5#wca---use-cliprule-and-fillrule-props)
  - [WCA - Enable tax calculation before redirecting to standard tax rates page](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.5#wca---enable-tax-calculation-before-redirecting-to-standard-tax-rates-page)
  - [WCA - New notification: Don't forget to test your checkout](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.5#wca---new-notification-dont-forget-to-test-your-checkout)
- [WooCommerce Core Bug Fixes:](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.5#woocommerce-core-bug-fixes)
  - [Coupon usage should be possible if canceling payment via the originally selected payment method](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.5#coupon-usage-should-be-possible-if-canceling-payment-via-the-originally-selected-payment-method)
  - [Coupon code with an ampersand should be consistent between logged in user and guest](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.5#coupon-code-with-an-ampersand-should-be-consistent-between-logged-in-user-and-guest)
  - [Search for variations should fallback to parent SKU if variation SKU is not entered](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.5#search-for-variations-should-fallback-to-parent-sku-if-variation-sku-is-not-entered)
  - [Order details page not displaying variation/attribute name](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.5#order-details-page-not-displaying-variationattribute-name)
  - [Fix "Filter by attribute" widget - it is now working for "Any..." attributes](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.5#fix-filter-by-attribute-widget---it-is-now-working-for-any-attributes) 

***

## WooCommerce Admin Improvements

### WCA - Add ToS agreement copy to the WCPay setup task

https://github.com/woocommerce/woocommerce-admin/pull/5085

- Create a site in the US, with WooCommerce Payments installed
- Go to the WooCommerce home screen
- The above copy should be added to the WCPay task
- Following the link should open the ToS in a new tab, and not activate the task
- Clicking the task outside of the link should activate the task


### WCA - Handle user deletion

https://href.li/?https://github.com/woocommerce/woocommerce-admin/pull/4977

- Go to WooCommerce > Customers
- Choose any customer with a linked name column value and a "sign up" date
- Go to Users, search for the customer's name
- Delete user from results
- Go back to WooCommerce > Customers
- Verify the customer is no longer found


### WCA - New marketing copy for the Kliken Google Ads plugin

https://href.li/?https://github.com/woocommerce/woocommerce-admin/pull/5074

1. Start the onboarding wizard
2. Set the store's country to outside of the US
3. Continue to the business details page
4. Set the product count and 'currently selling elsewhere' dropdowns
5. The plugins to install will appear. Verify that the Kliken copy matches the screenshot.


### WCA - Remove industry option for travel

https://github.com/woocommerce/woocommerce-admin/pull/5065

- Visit the industries page `wp-admin/admin.php?page=wc-admin&path=%2Fprofiler&step=industry`
- Verify "Travel and Tourism" is no longer shown


### WCA - Fix: Show usage modal when skipping the OBW

https://github.com/woocommerce/woocommerce-admin/pull/5061

1. Start a new store
2. Start the OBW.
3. Skip the OBW (link at the bottom of the first step).
4. The usage modal should appear.
5. Check the "Yes, count me in" checkbox and click "Continue".
6. You should be taken to the home screen.
7. Start the OBW again, the usage modal won't be displayed either when continuing or when skipping.


### WCA - Fix: Padding on finish, forward, and back buttons on the welcome modal in Safari

https://github.com/woocommerce/woocommerce-admin/pull/5043

- Start a new store
- Go to WooCommerce Home in Safari
- The welcome modal's buttons should be aligned correctly


### WCA - Do not show extensions bundle test if CBD is selected

https://github.com/woocommerce/woocommerce-admin/pull/5040

#### Screenshots

<img width="1387" alt="Profiler ‹ WooCommerce ‹ bend outdoors — WooCommerce 2020-08-25 16-00-08" src="https://user-images.githubusercontent.com/22080/91236688-81f24f80-e6ed-11ea-8d60-1359dacfe777.png">

<img width="1383" alt="Profiler ‹ WooCommerce ‹ bend outdoors — WooCommerce 2020-08-25 16-01-47" src="https://user-images.githubusercontent.com/22080/91236699-8a4a8a80-e6ed-11ea-93f5-e8e5dd4272f6.png">


#### Detailed test instructions:

- Launch the onboarding wizard
- On the Industry step, make selections like seen above
- Proceed to the Business Details step and verify that the bundled extension test **is not shown** ( i.e. your screen looks like above )


### WCA - Admin order page shipping label prompt compatibility

https://github.com/woocommerce/woocommerce-admin/pull/5025

Note - testing this requires that you have the browser's dev tools/javascript console open.

* Create store **without** WooCommerce Services installed
* Set up store for order page prompt to install:
  - WooCommerce Services **not** installed
  - U.S. Based
  - No extra shipping extensions installed (e.g. 'UPS' live rates)
  - Add shippable product
* Create order for shippable product
* Go to order edit page
* See shipping banner
* Click "Create shipping label" and wait
* JS error in [#5024](https://github.com/woocommerce/woocommerce-admin/issues/5024) should not appear
* After installing/activating WooCommerce Services finishes, **you should expect to see this new error** (instead of the old error):

<img width="725" alt="image" src="https://user-images.githubusercontent.com/6209518/90930150-e7250880-e3ae-11ea-83e5-d59ee7539abf.png">

* Refresh page, and then you should see the that WCS has been installed and can be used:

<img width="617" alt="image" src="https://user-images.githubusercontent.com/6209518/90930389-5d296f80-e3af-11ea-92d8-72bf44b0c0bb.png">


### WCA - Remove composite products

https://github.com/woocommerce/woocommerce-admin/pull/4703

1. start the OBW
2. carry through to the product selection step
3. confirm that the "Composite products" option is not present

![](https://cldup.com/yXJmSQeKZX.png)

***

### WCA - Added personalization to purchase extension task

https://github.com/woocommerce/woocommerce-admin/pull/4849

#### Extensions
- Go to the 3rd step of the OBW (URL: `/wp-admin/admin.php?page=wc-admin&path=%2Fprofiler&step=product-types`).
- Select only one paid extension. Be sure you don't have a paid theme selected too. 
- Go back to the `Dashboard` or `Home` screen (URL: `/wp-admin/admin.php?page=wc-admin`).
- Now the item `Purchase and install [extension_name] extension` should be visible in the task list. For example, if you selected `Subscriptions` in the product types section during onboarding, the task on the Home Screen will look as follows:

![](https://cldup.com/2qsVjjfm3h.jpg)

#### Themes
- Now unselect the paid extension, choose a free one and go to the 5th step of the OBW and select a paid theme.
- Go back to the `Dashboard` or `Home` screen (URL: `/wp-admin/admin.php?page=wc-admin`).
- Now the item `Purchase and install [theme_name] theme` should be visible in the task list.

#### More than one item
- Try adding a paid extension and a paid theme, or two paid extensions.
- The message `Purchase & install extensions` should be visible.



***

### WCA - Add eWay for AU/NZ stores

https://github.com/woocommerce/woocommerce-admin/pull/4947

To setup for this test on the existing site, you need to do the following (or you can create a new test site and jump to [To test](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.5#to-test)):

- Update your store's address to be in New Zealand or Australia
- Clear out some options to ensure the setup checklist is shown on the homescreen, and the payments task is shown:
- ` wp option delete woocommerce_task_list_complete`
- `wp option delete woocommerce_task_list_hidden`
- `wp option delete woocommerce_task_list_payments`

Also if you happen to have the eWAY extension installed, deactivate and delete it and ` wp option delete woocommerce_eway_settings`

Now you are ready to test!

#### To test:

- Complete onboarding if needed
- Make sure your store's address to be in New Zealand or Australia
- Visit the Woo Home screen, and click the payments task on the setup list
- You should see eWAY shown as an option
- Click 'Set Up'
- Verify that the plugin installs correctly, and a toast notif is shown when it is installed + active
- When step 2 is shown, enter in a value in the first field, but not the other. Verify the validation works as expected
- Enter any random strings in both fields, and verify the setup completes as expected.

![eway](https://user-images.githubusercontent.com/22080/89574903-bd31ea80-d7e1-11ea-9a54-d8dafec4fb9c.gif)

__BONUS TESTS__
- Note the new help panel item for eWAY in the screenshot above, click the link and verify it works


***

### WCA - Task list - add a shortcut back to store setup

https://github.com/woocommerce/woocommerce-admin/pull/4853

#### Test the ActivityPanel refactor

![](https://cldup.com/oH8hg2IhbB.jpg)

Because there has been some refactoring of the ActivityPanel in general it would be really great to smoke test its general functionality such as:

* clicking outside the menu when it is open, should close the menu as shown on the gif below:

![](http://g.recordit.co/gW0anXjsLw.gif)

* switching between different panels (note the animations still work)
* view page at mobile size and check the mobile menu toggle still works.

#### Test the Setup Progress tab

Testing the setup progress tab will require having a site with some setup tasks not completed:

![](https://cldup.com/mocY2YnN4C.jpg)

* Visit the home screen and confirm its not shown there.
* Go to a setup task and confirm its not shown there
* Go to other menu items in WooCommerce and confirm its shown there.
* Click the tab. You should be taken back to the home screen


***

### WCA - Display modal with more info about the new homescreen

https://github.com/woocommerce/woocommerce-admin/pull/4890

This adds a new Home Screen Guide with info about the homescreen on a new store:

![](https://cldup.com/aHVC6yeZ6g.png)

- After completing onboarding and redirected to the homescreen on a site that has never dismissed the modal before
- You should see the new welcome modal
- click through the pages of the modal to see all the content and illustrations. Confirm styling is according to the [designs](https://www.figma.com/file/JH9XMFUCOjfXdr3N09AHRD/On-boarding-iterations-June-'20?node-id=545%3A20969).


***

### WCA - Activity Panel - event tracking improved
https://github.com/woocommerce/woocommerce-admin/pull/4861

![screenshot-one wordpress test-2020 07 26-18_50_03](https://user-images.githubusercontent.com/1314156/88490321-3bd09180-cf71-11ea-8fe9-b30d8d5e4014.png)

- Open the order panel
- Verify the following events are tracked correctly.
- Executing this sentence in the browser console may help to verify it:
````
localStorage.setItem( 'debug', 'wc-admin:*' )
````

![](https://cldup.com/EFXTvWK3pE.jpg)

**Orders panel:** 

* Event name: `wcadmin_activity_panel_orders_begin_fulfillment`
* Event prop: NA
* Description: when the user clicks on the `Begin fulfillment` button

It could be tricky to verify but you should see the event here:

![](https://cldup.com/IYqlWE9YjF.jpg)

* Event name: `wcadmin_activity_panel_orders_manage`
* Event prop: NA
* Description: when the user clicks in the `Manage all orders` button

***

* Event name: `wcadmin_activity_panel_order_number`
* Event prop: NA
* Description: when the user clicks in the order number link

***

* Event name: `wcadmin_activity_panel_customer_name`
* Event prop: NA
* Description: when the user clicks in the customer name link

***


![screenshot-one wordpress test-2020 07 26-18_51_43 (1)](https://user-images.githubusercontent.com/1314156/88490356-7cc8a600-cf71-11ea-8c37-6a0b9eac3eb5.png)

- Open the stock panel
- Verify the following events are tracked correctly.

**Stock:** 

* Event name: `wcadmin_activity_panel_stock_product_name`
* Event prop: NA
* Description: when the user clicks in the product name link

***

* Event name: `wcadmin_activity_panel_stock_update_stock`
* Event prop: NA
* Description: when the user clicks on the `Update stock` button

***

* Event name: `wcadmin_activity_panel_stock_save`
* Event prop: `quantity`, the number of products added to the inventory
* Description: when the user clicks in the `Save` button

***

* Event name: `wcadmin_activity_panel_stock_cancel`
* Event prop: NA
* Description: when the user clicks on the `Cancel` button

***



![screenshot-one wordpress test-2020 07 26-18_51_43](https://user-images.githubusercontent.com/1314156/88490345-6589b880-cf71-11ea-9be8-a39201d3d586.png)

- Open the reviews panel
- Verify the following events are tracked correctly.

**Reviews:** 

* Event name: `wcadmin_activity_panel_reviews_learn_more`
* Event prop: NA
* Description: when the user clicks on the `Learn More` button in the empty state

***

* Event name: `wcadmin_activity_panel_reviews_view_reviews`
* Event prop: NA
* Description: when the user clicks on the `View reviews` button in the empty state

***

* Event name: `wcadmin_activity_panel_reviews_product`
* Event prop: NA
* Description: when the user clicks in the product name

***

* Event name: `wcadmin_activity_panel_reviews_customer`
* Event prop: NA
* Description: when the user clicks in the customer name


***
### WCA - Use clipRule and fillRule props
https://github.com/woocommerce/woocommerce-admin/pull/4889

- Go to Marketing or Coupon pages
- Make sure Amazon, FB and Gift svgs are visible and there are no console errors


***
### WCA - Enable tax calculation before redirecting to standard tax rates page
https://github.com/woocommerce/woocommerce-admin/pull/4878

- Enable the home screen and task list
- Turn off tax calculations for the store (WooCommerce > Settings > General - uncheck "Enable tax rates and calculations")
- Ensure the "install" step will be shown for the Tax setup task (be in a [TaxJar supported country](https://github.com/woocommerce/woocommerce-admin/blob/5e04841d26157795d58ec194a2bf3b6185144816/client/task-list/tasks/tax.js#L77))
- Click "Set up tax rates manually" on the install step
- Verify that you are redirected to the Tax settings tab


***
### WCA - New notification: Don't forget to test your checkout
https://github.com/woocommerce/woocommerce-admin/pull/4805

- Execute the `wc_admin_daily` cron task. To do it you can install [this plugin](https://wordpress.org/plugins/wp-crontrol/) and go to `/wp-admin/tools.php?page=crontrol_admin_manage_page`and press "Run Now" on `wc_admin_daily`.
- Add a new product.
- At the end of the process, the note should be visible in the inbox.
- Remove the note and the variable: `wc_admin_note_test_checkout_product_added` from the database with a sentence like this:
````
DELETE FROM `wp_options` WHERE `wp_options`.`option_name` = 'wc_admin_note_test_checkout_product_added';
DELETE FROM `wp_wc_admin_notes` WHERE `wp_wc_admin_notes`.`name` = 'wc-admin-test-checkout';
````
- Import products.
- At the end of the process, the note should again be visible.

- Verify the call to action button in the note opens the store frontend in a new tab


***

## WooCommerce Core Bug Fixes

### Coupon usage should be possible if canceling payment via the originally selected payment method  

https://github.com/woocommerce/woocommerce/pull/27179

To test:

- Create a coupon (for example, `test-30`) that gives 30% discount to the customer:

![](https://cldup.com/RQ2PaznCRW.jpg)

- Set the usage limit to 1 per coupon and 1 per user:

![](https://cldup.com/rFgWZwzPpy.jpg)

- Enable `PayPal` and `Cash on delivery` payment methods (you don't need to set up PayPal for the purpose of testing this bug. The fact that it is enabled is enough):

![](https://cldup.com/du_FGuaUmH.jpg)

- At the front-end of the site, add the product to cart and apply a coupon:

![](https://cldup.com/6qPpziL1da.jpg)

- Move on to the Checkout page. The coupon should still be there. Click on `Proceed to PayPal` for payment:

![](https://cldup.com/NO1yQahOVW.jpg)

- On the PayPal login page, cancel proceeding and go back to the site:

![](https://cldup.com/tZTlKmAyru.jpg)

- You should be redirected back to the Cart page. Verify that the coupon still exists in your cart and that if you checkout successfully (either with `PayPal` if you had it set up, or another payment method such as `Cash on delivery`), the coupon is still applied.

- Verify that after using the coupon successfully, the usage restrictions are still enforced. You should not be able to use the coupon a second time.


***

### Coupon code with an ampersand should be consistent between logged in user and guest

https://github.com/woocommerce/woocommerce/pull/27140

To test:

- Create a coupon with code `a&a`.
- Create a coupon with code `b&amp;b`.
- Add a product to the cart as a logged-in user.
- Apply the coupon `a&a` in the cart, and confirm that the coupon is applied.
- Apply the coupon `b&b` in the cart, and confirm that the coupon is applied.
- Add a product to the cart when not logged in (guest user).
- Apply the coupon `a&a` in the cart, and confirm that the coupon is applied.
- Apply the coupon `b&b` in the cart, and confirm that the coupon is applied.


***

### Search for variations should fallback to parent SKU if variation SKU is not entered

https://github.com/woocommerce/woocommerce/pull/27171

To test:

- Create a variable product with two variations.
- Set SKU on the parent product:

![](https://cldup.com/Oaf1suu-jl.jpg)

- Set SKU only on one of the variations:

![](https://cldup.com/ZQo7tbpKBv.jpg)

- Create a manual order and click on the button to add products to it.
- Search for parent SKU. Confirm that the variation without the SKU will show up in the results. 
- Search for variation SKU and confirm that the variation with the SKU will show up in the results. 


***

### Order details page not displaying variation/attribute name

https://github.com/woocommerce/woocommerce/pull/27115

To test:

- Create a variable product with 1 variation. 
- Create a variable product with 2 variations. 
- Create a variable product with 3 variations.
- Create a variable product with 4 variations.

If you don't want to spend time creating these products, you can download [this CSV file that has 4 variable products for testing](https://cloudup.com/cEATQ63Z046) and import it to your site. 

- Place an order for the 4 products above on the site. 
- Confirm that when you add products to cart, the variations you selected are visible there:
  - Products with 1 and 2 variations should have the names of the variations listed **next** to the product name;
  - Products with 3 and 4 variations should have the names of the variations listed **under** the product name. 

![](https://cldup.com/NflQXIMKJz.jpg)

- Place an order and navigate to the order page in the back end. 
- Confirm that on the order page, the variations you selected are visible there in the same way they are visible in the cart:
  - Products with 1 and 2 variations should have the names of the variations listed **next** to the product name;
  - Products with 3 and 4 variations should have the names of the variations listed **under** the product name.

![](https://cldup.com/1B6pYmX2DP.jpg)


***

### Fix "Filter by attribute" widget - it is now working for "Any..." attributes

https://github.com/woocommerce/woocommerce/pull/27508

To test:

- Start with an empty shop (no products).
- Create an attribute named "Color" with three terms, e.g. "Black", "White", "Blue" (by navigating to `Products / Attributes`).
- Create an attribute named "Style" with three terms, e.g. "Classic", "Sport", "Beach" (by navigating to `Products / Attributes`).
- Add a "Filter Products by Attribute" widget to either the sidebar or the footer, to filter by "Color" (by navigating to `Appearance / Widgets`).
- Add a variable product in which the "Color" attribute is used for all variations, with one variation per color.
- Load the shop, verify that the filter by color widget is displaying all three colors, with a count of 1 for each.
- Add a second variable product, but this time use the "Style" attribute to generate all variations.
- After the three style variations have been created, add "Color" as an additional variation attribute with all three values. Now the existing variations should automatically get "Any..." as the value for the color attribute:

![](https://cldup.com/8-Cr7dZhlJ.png)

- Reload the shop. "Filter Products by Attribute" widget on the site should display 2 for each color (it's counting the "Any..." product now).
- Set one of the variations to "Out of stock". Reload the shop and verify that the value of the counters hasn't changed.
- Set all the variations to "Out of stock". Reload the shop and verify that the value of the counters is now 1 (and now the product doesn't display in the shop). Set the variations to "In stock" again.
- Remove the "Color" attribute from the product, reload the shop, and verify that all counters go back to 1.