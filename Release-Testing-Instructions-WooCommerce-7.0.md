WooCommerce 7.0 includes:

- [WooCommerce Blocks Updates](#woocommerce-blocks-updates)
- [WooCommerce Core Updates](#woocommerce-core-updates)

---
## WooCommerce Blocks Updates [#34654](https://github.com/woocommerce/woocommerce/pull/34654)
**_Slack Workflow: WooCommerce Product Blocks_**

Blocks 8.4.0
[Testing instructions](https://github.com/woocommerce/woocommerce-blocks/blob/trunk/docs/internal-developers/testing/releases/840.md)

Blocks 8.5.0
[Testing instructions](https://github.com/woocommerce/woocommerce-blocks/blob/trunk/docs/internal-developers/testing/releases/850.md)

## WooCommerce Core Updates

### [Use localised time when displaying order date.](https://github.com/woocommerce/woocommerce/pull/34687#top) #34687
**_Slack Workflow: WooCommerce Core_**

1. Make sure your site is on a timezone other than UTC +0.
2. Go to the new order screen, and click on create to publish a new order (no need to add any details).
3. Order created date will stay the same.

### [Set multichannel-marketing feature flag to true in core.json](https://github.com/woocommerce/woocommerce/pull/34683#top) #34683
**_Slack Workflow: WooCommerce Marketplace_**

1. Go to WooCommerce Settings > Advanced > Features page. You should see the new Marketing option checkbox, which should be disabled by default.
![](https://user-images.githubusercontent.com/417342/190235033-bf3dc552-523a-4d83-b7ff-a054782e72a9.png)
2. Open another tab and go to the Marketing page: /wp-admin/admin.php?page=wc-admin&path=%2Fmarketing. You should see the normal marketing page.
3. Check the new Marketing option checkbox and save, and then reload the Marketing page. You should see the new beta marketing page.

### [Feature integration: UI Revamp on Marketing Page](https://github.com/woocommerce/woocommerce/pull/34642#top) #34642
**_Slack Workflow: WooCommerce Marketplace_**


📹 Demo video : [https://user-images.githubusercontent.com/417342/181312100-54783465-b740-4546-b4e4-ba437c7c288b.mov](https://user-images.githubusercontent.com/417342/181312100-54783465-b740-4546-b4e4-ba437c7c288b.mov)
1. Enable the new Marketing experience in `/wp-admin/admin.php?page=wc-settings&tab=advanced&section=features`.
2. Go to the Marketing > Overview page in `/wp-admin/admin.php?page=wc-admin&path=%2Fmarketing`. You should see the "Installed extensions" card.
3. The card should be expanded by default. You should be able to collapse / expand the card by clicking on the toggle button in the top right corner of the card.
4. Each plugin should have a button:
    - Plugins that are installed but not yet activated should have an "Activate" button. Clicking on it will activate the plugin.
    - Plugins that are activated but not yet configured should have a "Finish setup" button. Clicking on it will bring you to the settings URL.
    - Plugins that are activated and configured should have a "Manage" button. Clicking on it will bring you to the plugin dashboard URL or settings URL.

**"Learn about marketing a store" card**
1. The "Learn about marketing a store" card should be collapsed by default.
1. Expand the card.
1. When blog posts is loading, there should be a loading indicator.
1. When there is an error in retrieving the blog posts, there should be an error message.
1. When there are no blog posts, there should be a message indicating "No posts yet".
1. When blog posts are loaded successfully, they should be displayed in the card, with two posts in one page. You should be able to page through them by clicking on the pagination component in the card footer.
![](https://user-images.githubusercontent.com/417342/183978466-2ca9698a-7826-4e75-8eb6-48a7af1ab8c8.png)

**"Discover more marketing tools" card**

1. Go to WooCommerce Settings > Advanced > Features and turn **off** the multichannel marketing feature.
2. Go to the Marketing page: `/wp-admin/admin.php?page=wc-admin&path=%2Fmarketing`. You should see the **normal view**. All the extensions should have icons. (See screenshot.)
![](https://user-images.githubusercontent.com/417342/189544015-3605851e-93f7-4204-b46d-46f4c02f567d.png)
3. Click on the extensions. It should bring you to the product page on woocommerce.com.
4. Go to WooCommerce Settings > Advanced > Features and turn **on** the multichannel marketing feature.
5. Go to the Marketing page: `/wp-admin/admin.php?page=wc-admin&path=%2Fmarketing`. You should see the **multichannel beta view**. The "Discover more marketing tools" card should be collapsed by default.
6. All the extensions should have icons. (See screenshot.)
![](https://user-images.githubusercontent.com/417342/189544037-2fb1331a-6ef3-4f07-a470-af1c8c3a1a20.png)
7. Clicking on the "Get started" button should bring you to the extension product page.
8. Install all the extensions under a specific tab, e.g. "Email". You can do this using the WordPress Plugins page without going through woocoommerce.com. Go back to the Marketing page. The tab should not show up anymore.
9. Install all the recommended extensions, and go back to the Marketing page. There should be no tabs. There should be an "empty" message.

### [Add: mobile app welcome modal and magic link](https://github.com/woocommerce/woocommerce/pull/34637#top) #34637
**_Slack Workflow: WooCommerce Core Setup List_**


#### Guided Jetpack Installation flow
1. Start with a WooCommerce install that does not have Jetpack installed, and do not include it if you complete the onboarding profiler. Completing the onboarding profiler is optional and should not affect the flow.
2. Find and click on the "Get WooCommerce mobile app" task in the next things tasklist
![](https://user-images.githubusercontent.com/27843274/189815898-65761532-b49f-4154-826a-f38f6703d3f4.png)
3. You should see the modal appear, and it should allow you to install and connect jetpack
4. The Jetpack installation flow should bring you out of the site to connect your WordPress.com account, and then return you back to the modal when it is complete.
5. When you have returned to the homescreen you should be on step 2 with the correct email address shown
6. It should allow you to click on the 'Send magic link' button, and you should receive a magic link login in your email inbox
7. Clicking on the 'send another link' button should bring you back to the previous screen with the stepper.

https://user-images.githubusercontent.com/27843274/189608050-1256f0c8-cd2c-45e9-8562-399a716890c9.mp4

#### Jetpack already fulfilled flow

1. Start with a WooCommerce install that already has Jetpack installed, or complete the onboarding profiler and install it as part of the flow. Alternatively use the same setup as the previous flow, as it already has Jetpack installed and connected
2. Find and click on the "Get WooCommerce mobile app" task in the next things tasklist
![](https://user-images.githubusercontent.com/27843274/189815898-65761532-b49f-4154-826a-f38f6703d3f4.png)
3. You should see the modal appear, and it should allow you to click on the 'Send magic link' button.
4. You should receive a magic link login in your email inbox
7. Clicking on the 'send another link' button should bring you back to the previous screen **without the stepper**


https://user-images.githubusercontent.com/27843274/189608870-62147c50-6acf-4ecf-b5fa-1d9bbc73c8b4.mp4

### [Collapse the short description module by default](https://github.com/woocommerce/woocommerce/pull/34619#top) #34619
### How to test the changes in this Pull Request:
**_Slack Workflow: WooCommerce Admin Start Manage_**

1. Visit the `Add new` product page
2. When hover the ? icon next to `Add media` button a tooltip should show like below:
<img width="795" alt="image" src="https://user-images.githubusercontent.com/13334210/189414270-639c7664-fb45-4e9b-a380-1cca57753b55.png">
3. When hover the ? icon next to panel with title `Product short description` a tooltip should show like below: 
<img width="795" alt="image" src="https://user-images.githubusercontent.com/13334210/189414880-0913eb15-acd6-4258-8d8e-f763a3c54936.png">
4. Every time the page is visited or refreshed the `Product short description` panel should remain collapsed by default. 
<img width="795" alt="image" src="https://user-images.githubusercontent.com/13334210/189415513-7724df78-b422-4eee-95cd-1c9653951087.png">

### [fix: set shipping defaults when address details not filled out](https://github.com/woocommerce/woocommerce/pull/34610#top)#34610
**_Slack Workflow: WooCommerce Core Setup List_**

1. Go to OBW
1. Select a "Country", but NOT fill the "Address"
1. Complete the rest of OBW with "physical products" and any other required details
1. Upon completing the OBW you should notice that there is a item to "Review Shipping Details" and clicking on it should bring you to the shipping settings page which should have a free shipping default filled in.

### [Coupons Controller → Import Exception class.](https://github.com/woocommerce/woocommerce/pull/34562#top) #34562
**_Slack Workflow: WooCommerce Core_**

1. Manually create or edit an order.
2. Try to apply a non-existent coupon code.
3. You should see an error informing you the coupon code does not exist:

![discount-does-not-exist](https://user-images.githubusercontent.com/3594411/188220887-aa48eb44-1679-4807-98d0-765e8c0ece24.png)

### [Update/34540 add walmart and wish to store list](https://github.com/woocommerce/woocommerce/pull/34541#top) #34541
**_Slack Workflow: WooCommerce Core Setup Wizard_**

1. Start with a fresh site.
2. Start OBW.
3. On the `Business Details` step, choose `Yes, on another latform` for `Currently selling elsewhere?`.
4. Confirm `Wish` and `Walmart` are listed under `Which platform is the store using?`

### [Update form-login.php](https://github.com/woocommerce/woocommerce/pull/34537#top) #34537
**_Slack Workflow: WooCommerce Core_**

1. Enable the checkout login option in WooCommerce>Settings>Account & Privacy
1. Add any product to the cart without logging in and go to the checkout.
1. Click on the "Returning customer? Click here to login" link at the top of the page.
1. You'll see the password visibility icon is displayed in the password field.

### [Fix country field is empty when navigating back to the store details tab](https://github.com/woocommerce/woocommerce/pull/34484#top) #34484
**_Slack Workflow: WooCommerce Core Setup Wizard_**

1. Go to OBW
2. Select a "Country", but NOT fill the "Address"
3. Click `Continue` and go to the next step
4. Click on `(1) Store Details` in the header
5. Observe that the Country field is filled 

### [Update get_product_data to send request with a locale query param for translation](https://github.com/woocommerce/woocommerce/pull/34461#top) #34461
**_Slack Workflow: WooCommerce Core Setup Wizard_**

1. Use a fresh site
2. Go to `Settings > General`
3. Change site language to `Español`
4. Go to OBW
5. Go to Product types step
6. Click on an info icon `(i)`
7. Observe that tooltip shows translated contents.

![Screen Shot 2022-09-01 at 10 50 08](https://user-images.githubusercontent.com/4344253/187822142-ac6107dd-979b-4263-a63d-62fb51685558.png)

### [Fix "1 of 2 steps" is shown for the first step in a 3 step tour](https://github.com/woocommerce/woocommerce/pull/34413#top) #34413
**_Slack Workflow: WooCommerce Core Setup List_**


![Screen Shot 2022-08-22 at 11 06 31](https://user-images.githubusercontent.com/4344253/185830798-cddd4c50-2b3c-4e8c-a8e2-472502767f8d.png)


**Case 1: The store sells physical products and is located in the US, but JP and WCS are not installed.**

1. Start OBW and choose United States as store country
2. Choose "Physical products"
3. Complete the OBW without installing anything from the Business Details tab.
4. Navigate to WooCommerce -> Settings -> Shipping
5. "United States (US)" zone should be created with Free shipping method
6. Observe that the 3 step tour is displayed, with step one showing "Step 1 of 3"
7. There should be 3 steps in the tour, covering shipping zones, shipping methods and recommended shipping options
8. The tour should not appear again upon revisit or refresh of the page, if you complete the tour


**Case 2: The store sells physical products, has JP and WCS installed and connected, and is located in the US.**

1. Start OBW and choose United States as store country
2. Choose "Physical products"
3. Install Jetpack and WooCommerce Shipping from the Business Details tab.
4. Complete the OBW
5. Connect and approve Jetpack when prompted.
6. Navigate to WooCommerce -> Settings -> Shipping
7. "United States (US)" zone should be created with Free shipping method
8. Observe that the 3 step tour is displayed, with step one showing "Step 1 of 3"
9. There should be 3 steps in the tour, with the third one highlighting the WooCommerce Shipping section
10. The tour should not appear again upon revisit or refresh of the page, if you complete the tour

### [Hide finish setup button when task list is disabled](https://github.com/woocommerce/woocommerce/pull/34410#top) #34410
**_Slack Workflow: WooCommerce Core Setup List_**

1. Make sure the task list has not been completed or use a fresh installation
2. Go to `WooCommerce > Settings > Help > Setup Wizard`
3. Click `Disable` under `Task List`
4. Go to `WooCommerce > Orders`
5. Observe that `Finish Setup` button is not shown on the right of the header bar

### [Add back FB extension to Installed marketing extensions list.](https://github.com/woocommerce/woocommerce/pull/34259#top) #34259
**_Slack Workflow: WooCommerce Marketplace_**

1. navigate the Marketing in your WooCommerce site - [example.site/wp-admin/admin.php?page=wc-admin&path=%2Fmarketing](https://example.site/wp-admin/admin.php?page=wc-admin&path=%2Fmarketing)
Confirm that FB is listed in the "Installed marketing extensions" section of the marketing page.
![](https://user-images.githubusercontent.com/4209011/184198882-1bc2fa1e-48cd-4d5b-ab16-ef3a4dddd134.jpg)

### [Trashed coupons should not be usable (unless restored).](https://github.com/woocommerce/woocommerce/pull/33791#top) #33791
**_Slack Workflow: WooCommerce Core_**

1. Create a new coupon without any restrictions. 
2. As a customer, add a product to the cart and try applying the coupon (should work).
3. Now trash the coupon. 
4. Continuing with the same shopping session as earlier, try to checkout and buy: you should find you are directed to return to the cart and the coupon is ultimately removed.
5. Now as a **new** customer, try buying something and apply the same coupon. It should be rejected right away:

<img width="478" alt="coupon-does-not-exist" src="https://user-images.githubusercontent.com/3594411/178079347-8765550e-d0e8-4d38-9ca1-a7d3cb76915f.png">

7. As merchant, restore the coupon from the trash.
8. Continuing with the second shopping session, try applying the coupon once more. It should now work:

<img width="478" alt="coupon-applied" src="https://user-images.githubusercontent.com/3594411/178079154-af013a56-77b2-4dc9-bda1-483417d52c3d.png">

### [Add inline file delivery to WC_Download_Handler](https://github.com/woocommerce/woocommerce/pull/31145#top) #31145
**_Slack Workflow: WooCommerce Core_**

1. Create a downloadable/virtual product with a PDF file.
1. From Woocommerce Settings > Products > Downloadable Products select Inline File Delivery
1. Create a test purchase of the downloadable product
1. Test download delivery to be delivered inline so they would open directly in the browser.


### [Reintroduce JITMs in the WC Admin](https://github.com/woocommerce/woocommerce/pull/34383#top) #34383
**_Slack Workflow: WooCommerce Admin Start Manage_**

![screenshot-fermarichal jurassic tube-2022 09 09-17_17_47](https://user-images.githubusercontent.com/1314156/189438616-0b8613a6-e06c-4f13-9447-e0760a76223a.png)

1. Install WC on a connected Jetpack site.
2. To be able to see a testing JITM, you'll need to add `&test_jitm=/1/` at the end of a WooCommerce URL. It will work on every WooCommerce page except for: `Products > Categories`, `Products > Tags`, `Products > Attributes`, and `Products > Reviews`. 
3. Verify that the JITMs look good using the new navigation.
4. They should look good also with different browser widths.
5. Verify that they are not being shown in the Onboarding wizard.

### new-product-management-experience

For the PRs below to enable "Products > Add New (MVP)" Do the following steps
1. Install WooCommerce Admin Test Helper from https://github.com/woocommerce/woocommerce-admin-test-helper/releases/download/v0.7.6/woocommerce-admin-test-helper.zip 
2. In Tools > WCA Test Helper > Features toggle `new-product-management-experience` to True

### [Add Pricing section](https://github.com/woocommerce/woocommerce/pull/34382#top) #34382
**_Slack Workflow: WooCommerce Admin Start Manage_**

![screenshot-clean local-2022 08 23-10_58_00](https://user-images.githubusercontent.com/1314156/186178312-1ba79970-f4e9-4204-9eff-46cb2b3d1cfb.png)

1. Go to `Products` > `Add New (MVP)` and create a product.
2. Verify that it's possible to add a `List price`, and that the price list is correctly formatted after the input loses focus.
3. Add multiple decimal points and verify that the data is being saved in the DB correctly and that the amount is being shown as it should after leaving the input.
4. The amount should stay the same after refreshing the page.
5. Verify that it's possible to add negative numbers.
6. Go to `WooCommerce` > `Settings` > `General` (URL: /wp-admin/admin.php?page=wc-settings) and change the currency options, verify that the currency reflects the changes that you have made.
7. Taxes
- If tax is included in the price, the helper text reads: Per your store settings, tax is **included** in the price.
- If tax is excluded from the price, the helper text reads: Per your store settings, tax is **not included** in the price.

### [Products pricing section code cleanup](https://github.com/woocommerce/woocommerce/pull/34560#top) #34560
**_Slack Workflow: WooCommerce Admin Start Manage_**
1. Go to Products> Add New (MVP and create a product.
1. Verify that settings the regular and sale price works properly still, including sanitizing of any input value 

### [Add product link field](https://github.com/woocommerce/woocommerce/pull/34313#top) #34313
**_Slack Workflow: WooCommerce Admin Start Manage_**
https://user-images.githubusercontent.com/2240960/184427098-11d5ab38-c4ba-4a58-b397-fc6e48e2f652.mp4

2. Click the **Products > Add New (MVP)** button and fill in the name field and hit **Save draft**
3. This should show the product link text underneath the name field with a button that say's `Edit`
4. Click `edit`, this should popup a modal allowing you to edit the slug.
5.  Update the slug field and hit **Save**, it should save and close the modal, it will show a notice emphasizing that the product link has been successfully saved.
6. The field should have updated with the new product slug.
7. Click `edit` again and make sure the close and cancel buttons work as expected.
8. Now edit the product name field and click the `edit` button again and update the slug.
9. Once the modal closes the product link should of updated, and the name field should still contain your previous changes with the **Update** button enabled to save these.
10. You can also **publish** the product and follow the same steps.

### [Price section - Small refactor and style fix](https://github.com/woocommerce/woocommerce/pull/34558#top) #34558
**_Slack Workflow: WooCommerce Admin Start Manage_**
1. Go to `Products` > `Add New (MVP)` and create a product.
1. Verify that the `Feature this product` tooltip looks and works correctly.

![Screen Shot 2022-09-07 at 12 26 57](https://user-images.githubusercontent.com/1314156/189352458-020bfbdd-a2a0-49bd-ba40-fe2aa79e3dd9.png)

2. Verify that the prices look correct. 
3. Create a new product without `List price` but with a `Sale price` and verify that the error message `Sale price cannot be equal to or higher than list price.` is being shown after the `Sale price` loses the focus.
4. Set a `Sale price` equal to or higher than the `List price` and verify that the warning `Sale price cannot be equal to or higher than list price.` is visible under the `Sale price`.

### [Fix product list price help label to properly reflect tax settings](https://github.com/woocommerce/woocommerce/pull/34564#top) #34564
**_Slack Workflow: WooCommerce Admin Start Manage_**
1. Go to `Products` > `Add New (MVP)` and create a product.
2. If tax is included in the price, the helper text reads: "Per your store settings, tax is **included** in the price."
3. If tax is excluded from the price, the helper text reads: "Per your store settings, tax is **not included** in the price."
4. Verify that clicking "store settings" in the label below the list price takes you to `wp-admin/admin.php?page=wc-settings&tab=tax`
5. Verify that clicking "store settings" fires the `wcadmin_product_pricing_list_price_help_tax_settings_click` Tracks event


### [Fix failing to update onboarding profile data for PHP 8](https://github.com/woocommerce/woocommerce/pull/34832#top) #34832
**_Slack Workflow: WooCommerce Core_**

**Test update industries**
1. Using Atomic site (or site with PHP 8).
1. Start OBW.
1. Fill the Store address and click on Continue.
1. Select any options from Industry tab.
1. Click on Continue.
1. Observe that "There was a problem updating your industries" notification should NOT displayed.

**Test shipping task**
1. Using Atomic site (or site with PHP 8).
1. Complete the Onboarding setup wizard.
1. Go to Woocommerce > Home
1. Observe that "Shipping task" is displayed on Woocommerce > Home page after completing OBW.

**Test saving the store address**
* Using Atomic site (or site with PHP 8).
* Complete the Onboarding setup wizard.
* Start OBW.
* Fill Store address and Email Address.
* Click on Contiune.
* Click on Store details header.
* Observe that "Country/ Region" and "Email address" are saved properly

## Updates included in RC

### [Add a header for the "Add store details" task in woocommerce admin](https://github.com/woocommerce/woocommerce/pull/34712#top) #34712
**_Slack Workflow: WooCommerce Core Setup List_**
1. Setup a new WooCommerce store.
2. Skip the Setup Wizard.
3. Navigate to WooCommerce > Home
4. Header above "Add store details" task should look like thishttps://user-images.githubusercontent.com/4344253/191882600-9d40c30b-6ffe-4126-a02c-a24415a15311.png
5. Go to customers page or any other page with Finish Setup icon.
6. Click Finish Setup and check Header above "Add store details" task should look like https://user-images.githubusercontent.com/4344253/191882596-a2ec1f37-54f0-4831-8bca-92de857f552d.png

### [Fix wrong payment tasks display logic](https://github.com/woocommerce/woocommerce/pull/34892#top)
**_Slack Workflow: WooCommerce Core Setup List_**
1. Go to OBW
2. Choose US as store country in the step 1
3. Complete OBW with WCPay installed.
4. Go to `WooCommerce > Home`
5. Complete `Set up WooCommerce Payments` task
6. Complete the remaining tasks on task list
7. When task list is completed, please enable the task list again
8. Observe that `Set up WooCommerce Payments` task is still displayed and marked as completed while `Set up payments` task is not shown.

### [Fix: can't place orders for Saint Martin](https://github.com/woocommerce/woocommerce/pull/34920#top) #34920
**_Slack Workflow: WooCommerce Core_**
- Try to place an order from the shop with `Saint Martin (French part)` as the country in the billing or shipping address. 
- Try to also create an order in wp-admin > Orders for `Saint Martin (French part)` as the country

### [Correct the textarea name in the Product Short Description template.](https://github.com/woocommerce/woocommerce/pull/34936#top) #34936
**_Slack Workflow: WooCommerce Core_**
- In wp-admin Add New Product 
- Enter information into "Product short description"
- Save the product
- Make sure the short description was saved
- Check the product as displayed in the shop also contains the short product description
- Repeat the above steps for an existing product and make sure an updated short product description is saved and updated.
- Exploratory test the other product fields.