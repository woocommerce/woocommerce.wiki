WooCommerce 6.6 includes:

- [WooCommerce Blocks Updates](#woocommerce-blocks-updates)
- [WooCommerce Core Updates](#woocommerce-core-updates)

---
## WooCommerce Blocks Updates [#32940](https://github.com/woocommerce/woocommerce/pull/32940)
**_Workflow: WooCommerce Product Blocks_**


### Blocks 7.5.0

### Add PHP templates support to the Active Product Filters block. ([6295](https://github.com/woocommerce/woocommerce-gutenberg-products-block/pull/6295))
1. With a block theme (such as Twenty Twenty Two), go to Edit Site > Product Catalog.
2. Add `Active Product Filters`, `Filter Products by Stock`, `Filter Products by Attribute`, `Filter Products by Price` blocks to the template.
3. Go to the shop page on the front end.
4. Select some filters, see the page reload and the selected filters appear in the Active Products Filters block.
5. Remove an arbitrary filter, see the page reload and the removed filter doesn't appear in the Active Product Filters block. See the filtered product results updates accordingly.

### Enhanced the *Featured Category block* ([6276](https://github.com/woocommerce/woocommerce-gutenberg-products-block/pull/6276)):
1. Use a block theme (such as Twenty Twenty Two)
2. Add the ”Featured Category” block to a page and select a product.
3. Make sure that the resizable handle is a shown fully (it should be a full circle), and that is shown only when the block is selected.
4. Select the block and apply a Duotone filter.
5. Make sure the overlay color control is under the `Overlay` section and change the overlay color to a gradient.
6. Add a padding to the block and make sure the padding is added on the inside of the wrapper (i.e. no white space is created outside of the block).
7. Move around your image focal point and make sure you can actually move around the entire image and not only constrained on one dimension.
8. Apply “Image fit > Cover” and notice how the image will scale along with the container. As opposed to point 5 above, now the focal point picker is limited to one dimension.
9. Increase the `padding-top` of the block and notice that the content can't get pushed out of the container, but instead the container resizes.
10. When that's the case, try resizing the block through the handle to a lower height: the handle should move but the container should not resize. When the mouse is lifted, the handle should return to its original position.
11. For the steps 4–9 above, save the page and check that the styles are applied correctly on the front-end (as the block is rendered statically via PHP).

###  Allow adding the Filter Products by Stock block to Product Catalog templates to filter products. ([6261](https://github.com/woocommerce/woocommerce-gutenberg-products-block/pull/6261))
1. With a block theme (such as Twenty Twenty Two), go to Appearance > Editor > Template > Product Catalog.
2. Add the Filter Products by Stock block above the product grid.
3. Be sure that you have some out stock products. Check "out of stock" on the frontend.
4. Notice the page reloads and the list of products updates accordingly.
5. Add a test page to your site with the `All Products` block, and the `Filter Product by Stock` block and ensure no regressions have been introduced here.

###  Enhanced the *Featured Product block* ([6181](https://github.com/woocommerce/woocommerce-gutenberg-products-block/pull/6181)):
1. Use a block theme (such as Twenty Twenty Two)
2. Add the ”Featured Product” block to a page and select a product.
3. Make sure that the resizable handle is a shown fully (it should be a full circle), and that is shown only when the block is selected.
4. Select the block and apply a Duotone filter.
5. Make sure the overlay color control is under the `Overlay` section and change the overlay color to a gradient.
6. Add a padding to the block and make sure the padding is added on the inside of the wrapper (i.e. no white space is created outside of the block).
7. Move around your image focal point and make sure you can actually move around the entire image and not only constrained on one dimension.
8. Apply “Image fit > Cover” and notice how the image will scale along with the container. As opposed to point 5 above, now the focal point picker is limited to one dimension.
9. Increase the `padding-top` of the block and notice that the content can't get pushed out of the container, but instead the container resizes.
10. When that's the case, try resizing the block through the handle to a lower height: the handle should move but the container should not resize. When the mouse is lifted, the handle should return to its original position.
11. For the steps 4–9 above, save the page and check that the styles are applied correctly on the front-end (as the block is rendered statically via PHP).


### Store API: Allow Store API to filter products by custom taxonomies. ([6152](https://github.com/woocommerce/woocommerce-gutenberg-products-block/pull/6152))
1. Add an All Products Block to a page, add the Filter Products by Attribute Block, and Filter by Price Block too.
2. Go to the page and use the filters, ensure they update the All Products Block correctly.

### Filter Products by Attribute: Fix the page reload which happens when clicking the filter button on Woo templates using the Classic Template block. ([6287](https://github.com/woocommerce/woocommerce-gutenberg-products-block/pull/6287))
1. On a block theme, go to Edit Site >  Product Catalog template.
2. Add Active Filters and Filter Products by Attribute block to the template.
3. Choose an attribute to filter, and make sure the filter button is toggled.
4. Go to the shop page.
5. Select an attribute, a reload should not happen until you click the filter button.
6. Once the filter has been applied. Uncheck it, a reload should not happen until you click the filter button.
7. Try this again with the filter button untoggled, although these reloads should now happen as soon as you check the attribute you're filtering by
8. Check there are no regressions on All Products block.

### Add RTL support for the Mini Cart icon. ([6264](https://github.com/woocommerce/woocommerce-gutenberg-products-block/pull/6264))
1. Add Mini Cart to the site (Header for block themes, Sidebar for classic theme).
2. Set the language to an RTL language (ie: Arabic).
3. See the Mini Cart looks good on the front end.

### Fix page load problem due to incorrect URL to certain assets. ([6260](https://github.com/woocommerce/woocommerce-gutenberg-products-block/pull/6260))
1. Go to an atomic website.
1. Install WC Subscriptions. Try to open wp-admin > WooCommerce > Home (/wp-admin/admin.php?page=wc-admin).
1. Page should load normally.


### Make Filters Products by Price work with Active Filters block for the PHP rendered Classic Template. ([6245](https://github.com/woocommerce/woocommerce-gutenberg-products-block/pull/6245))
1. Add the `Filter Products by Price` block & `Active Filters` block to the **Shop** Page
2. Open the **Shop** page
3. Use the `Filter Products by Price` block, the page should reload with the filter params now being in the URL too.
4. Check the `Active Filters` block shows the active price filter.

### Fix attribute filter dropdown list z-index level. ([6294](https://github.com/woocommerce/woocommerce-gutenberg-products-block/pull/6294))
1. Create new page with Filter Products by Attribute and All Products block right under
2. Configure Filter block to use Dropdown display style and show Colour attribute (if using sample products)
3. Have products on sale in first row
4. Visit page and focus on field to see dropdown

- All Products block Placeholder elements should be under the dropdown
- Sale badge shouldn't bleed through the dropdown

### Fix Featured Product block frontend mismatch. ([6263](https://github.com/woocommerce/woocommerce-gutenberg-products-block/pull/6263))
1. Switch to a block-enabled theme (such as Twenty-twentytwo).
2. Add the Featured Product block to a page.
3. Confirm that it has a default, semi-transparent, black overlay and that a default height of 500 px or whatever the theme supports through the `featured_block::default_height` setting.
4. Publish the page.
5. Preview the page and confirm that the block looks like the one in the editor (specifically for height and overlay).
6. Play around with the styles of the block on the editor (change the overlay color, the padding, the opacity, the image fit etc.).
7. Confirm they get correctly applied on the frontend.

### Fix Customizer fatal error on PHP 8. ([6317](https://github.com/woocommerce/woocommerce-gutenberg-products-block/pull/6317))
1. Use a PHP 8 site with Storefront theme
4. Go to Appearance > Customize.
5. See no fatal error, the Customizer is loading and working as expected.

### Fix page refresh when using filters with the All Products block on non-product archive templates for WooCommerce. ([6324](https://github.com/woocommerce/woocommerce-gutenberg-products-block/pull/6324))
1. Activate Storefront
2. Add the All Products block to a newly created page, along with a filter block such as Filter by Attribute
3. Visit this page on the frontend and select some attributes to filter by.
4. Observe the filters being applied without a page refresh.

### Blocks 7.6.0


### Featured Category: Add background color option. ([6368](https://github.com/woocommerce/woocommerce-gutenberg-products-block/pull/6368))

Prerequisites:
- Install & use a block theme e.g.[ Twenty Twenty-Two](https://pcm.wordpress.org/themes/twentytwentytwo/).
1. Create a new post/page.
2. In the editor, add two `Featured Category` blocks.
3. For each block select the same category, it should have a product picture.
4. Select each block and use the Replace button in the block toolbar to add a product image smaller than the Featured Category block (for an example see screenshots above).
5. Now select the first `Featured Category` block. In the editor sidebar's `Color` section of the block select a `Background` color. The background color should be visible in the parts not covered by the product image. 
6. Save your post/page.
7. In the admin dashboard navigate to `Appearance` > `Editor` (`/wp-admin/site-editor.php`).
8. Open the Styles sidebar by clicking the round Styles icon in the top right of the editor.
9. In the Styles sidebar navigate to `Blocks` > `Featured Category` > `Colors` > `Background`.
10. Change the background color and save your changes.
11. Navigate back to the post/page you previously created.
12. The first block should still show the background color you selected in step 5. The second block should show the Global Styles color you selected in step 10.
13. Click `Preview` > `Preview in new tab` and confirm the colors appear as expected on the Frontend of your site as well.

### Featured Product: Add background color option. ([6367](https://github.com/woocommerce/woocommerce-gutenberg-products-block/pull/6367))

Prerequisites:
- Install & use a block theme e.g.[ Twenty Twenty-Two](https://pcm.wordpress.org/themes/twentytwentytwo/).
1. Create a new post/page.
2. In the editor, add two `Featured Product` blocks.
3. For each block select the same product, it should have a product picture.
4. Select each block and use the Crop tool in the block toolbar to crop the product image smaller than the Featured product block e.g. by setting the aspect ratio to 2:3.
5. Now select the first `Featured Product` block. In the editor sidebar's `Color` section of the block select a `Background` color. The background color should be visible in the parts not covered by the product image. 
6. Save your post/page.
7. In the admin dashboard navigate to `Appearance` > `Editor` (`/wp-admin/site-editor.php`).
8. Open the Styles sidebar by clicking the round Styles icon in the top right of the editor.
9. In the Styles sidebar navigate to `Blocks` > `Featured Product` > `Colors` > `Background`.
10. Change the background color and save your changes.
11. Navigate back to the post/page you previously created.
12. The first block should still show the background color you selected in step 5. The second block should show the Global Styles color you selected in step 10.
13. Click `Preview` > `Preview in new tab` and confirm the colors appear as expected on the Frontend of your site as well.

### Added media controls allowing the user to edit images within the editor on a Featured Category block. ([6360](https://github.com/woocommerce/woocommerce-gutenberg-products-block/pull/6360))

1. Add the Featured Category block
2. Choose either a category with an associated image or select an image for the block through the toolbar
3. Click on the “Crop” icon on the toolbar
4. Ensure the toolbar controls are now changed and show: `Zoom, Aspect ratio, Rotate | Apply, Cancel` controls
5. Ensure only the image is now visible instead of the whole block inside the image editor
6. Try executing edits and applying them
7. Ensure the image turns semi-transparent and a loading spinner shows in the image
8. Ensure the block now shows your edited image
9. Click on the “Crop” icon again
10. Click away from the block
11. Ensure the block exits “Edit mode”

### Added media controls allowing the user to edit images within the editor on a Featured Product block. ([6348](https://github.com/woocommerce/woocommerce-gutenberg-products-block/pull/6348))

1. Add the Featured Product block
2. Choose a product with an image or select an image for the block through the toolbar
3. Click on the “Crop” icon on the toolbar
4. Ensure the toolbar controls are now changed and show: `Zoom, Aspect ratio, Rotate | Apply, Cancel` controls
5. Ensure only the image is now visible instead of the whole block inside the image editor
6. Try executing edits and applying them
7. Ensure the image turns semi-transparent and a loading spinner shows in the image
8. Ensure the block now shows your edited image
9. Click on the “Crop” icon again
10. Click away from the block
11. Ensure the block exits “Edit mode”

### Add the alt text control to the Featured Category block media settings. ([6341](https://github.com/woocommerce/woocommerce-gutenberg-products-block/pull/6341))

1. Create a new page and add a `Featured Category`.
2. On the block settings go to `Media Settings` and check the `Alt text` textarea appears empty.
3. Add an `alt` text, save the block and check it renders on the frontend with the specified `alt` text.
4. Edit the block again, remove the `alt` text and save it.
5. Check the `alt` rendered on the frontend corresponds to the category name.

### Hide the Product Tag Cloud from the Widgets screen in classic themes. ([6327](https://github.com/woocommerce/woocommerce-gutenberg-products-block/pull/6327))

1. With a classic theme (ie: Storefront), go to Appearance > Widgets.
2. Open the block inserter and make sure the Product Tag Cloud (isn't showing up)

### Add the alt text control to the Featured Product block media settings. ([6308](https://github.com/woocommerce/woocommerce-gutenberg-products-block/pull/6308))

1. Create a new page and add a `Featured Product`.
2. On the block settings go to `Media Settings` and check the `Alt text` textarea appears empty.
3. Add an `alt` text, save the block and check it renders on the frontend with the specified `alt` text.
4. Edit the block again, remove the `alt` text and save it.
5. Check the `alt` rendered on the frontend corresponds to the product name.

### GridContentControl: Add product image control. ([6302](https://github.com/woocommerce/woocommerce-gutenberg-products-block/pull/6302))

1. Activate a **block** theme, like Twenty Twenty Two
2. Create a new page, and add all the aforementioned, affected blocks (Handpicked Products etc.)
 - Hand-picked Products
 - Products by Tag
 - Products by Attribute
 - Products by Category
 - Best Selling Products
 - Newest Products
 - On Sale Products
 - Top Rated Products
3. Check if the **Product image** toggle is present under **Content**
4. Verify that the toggle shows/hides product Images both in the editor and the frontend

### Remove the Template panel from the Setting Sidebar for Shop page. ([6366](https://github.com/woocommerce/woocommerce-gutenberg-products-block/pull/6366))

1. Active Twenty Twenty-Two.
2. Make sure WooCommerce is setup (WC pages are installed).
3. Edit the Shop Page, don't see the Template panel.
5. Edit other pages, see the Template panel as normal.

### Parse categories coming from the back-end as a json array. ([6358](https://github.com/woocommerce/woocommerce-gutenberg-products-block/pull/6358))

1. Create two products assigned to two different categories and add one review to each of them.
2. Create a new page and add a `Reviews by Category` block.
3. Select only one category on the block (corresponding to one of the previous products/reviews) and save it.
4. Check that it renders the expected reviews only on the edit mode.
5. Publish the page, go to the frontend and check it renders the same expected reviews.
6. Edit the block and select multiple categories.
7. Check that it renders the expected reviews only on the edit mode.
8. Update the page, go to the frontend and check it renders the same expected reviews.
9. Edit again the block and deselect all the categories.
10. Check that it renders **all** the reviews only on the edit mode.
11. Update the page, go to the frontend and check it renders also **all** the reviews.

### Fix: Mini Cart block is not available from the Edit template screen. ([6351](https://github.com/woocommerce/woocommerce-gutenberg-products-block/pull/6351))

1. With Twenty Twenty-Two, add the Mini Cart block to the header template part.
2. Edit a page using Block Editor.
3. From the Page sidebar, edit the template.
<img src="https://user-images.githubusercontent.com/3616980/165728750-2d1863e7-b268-4074-9d4d-fdd7b97d4e88.png" width="288" alt=""/>
4. Notice the Mini Cart block works as expected.

### Fix Filter Products by Attribute block not working on PHP templates when Filter button was enabled. ([6332](https://github.com/woocommerce/woocommerce-gutenberg-products-block/pull/6332))

1. With a block theme, go to Appearance > Site Editor.
2. Go to Templates and edit the Product Catalog template.
3. Above the WooCommerce Classic Template block, add the Filter Products by Attribute block (making sure you only have one Filter Products by Attribute block) and set its _Filter button_ attribute to true.
4. In the frontend, filter by attribute.
5. Verify the page reloads and the filter is applied.


## WooCommerce Core Updates

###  Payments Banner in Settings experiment ([#32662](https://github.com/woocommerce/woocommerce/pull/32662), [#32697](https://github.com/woocommerce/woocommerce/pull/32697), [#33066](https://github.com/woocommerce/woocommerce/pull/33066)))
**_Workflow: WooCommerce Core_**


1. Start with a fresh install of WooCommerce
2. Install and activate the latest [WooCommerce Test Helper plugin](https://github.com/woocommerce/woocommerce-admin-test-helper/releases/tag/v0.7.5)

**Scenario 1 WCPay eligible and WCPay not installed -> Should not see the banner**
1. Navigate to WooCommerce > Settings and Set the store country to an eligible WooCommerce Payments country, such as United States. (List of eligible countries here https://woocommerce.com/document/payments/countries/#section-1).
1. Navigate to WooCommerce > Settings and click Payments tab to trigger the experiment check and populate it into our helper plugin.
1. Navigate to **Tools > WCA Test Helper > Experiments** and toggle 'woocommerce_payments_settings_banner_2022_*' to control
1. Go back to WooCommerce > Settings > Payments tab.
1. WCPay eligible and WCPay not installed -> Should not see the banner
![](https://user-images.githubusercontent.com/27843274/164360930-dc67b527-6ae7-4a1f-9bc7-f1b773da7518.png)


**Scenario 2 WCPay ineligible and/or WCPay not installed -> Should not see the banner**
1. Navigate to WooCommerce > Settings and Set the store country to an ineligible WooCommerce Payments country, such as Norway. (List of eligible countries here [https://woocommerce.com/document/payments/countries/#section-1](https://woocommerce.com/document/payments/countries/#section-1)).
1. Navigate to WooCommerce > Settings and click Payments tab to trigger the experiment check and populate it into our helper plugin.
1. Navigate to **Tools > WCA Test Helper > Experiments** and toggle 'woocommerce_payments_settings_banner_2022_*' to control
1. Go back to WooCommerce > Settings > Payments tab.
1. WCPay ineligible and/or WCPay not installed -> Should not see the banner

**Scenario 3 WCPay eligible and WCPay installed but setup incomplete and assigned to 'control' -> Should not see the banner**
1. Navigate to WooCommerce > Settings and Set the store country to an eligible WooCommerce Payments country, such as United States. (List of eligible countries here https://woocommerce.com/document/payments/countries/#section-1).
1. Navigate to WooCommerce > Settings and click Payments tab to trigger the experiment check and populate it into our helper plugin.
1. Navigate to **Tools > WCA Test Helper > Experiments** and toggle 'woocommerce_payments_settings_banner_2022_*' to control
1. Install and activate the WooCommerce Payments plugin directly using the WordPress plugin screen.
1. Go back to WooCommerce > Settings > Payments tab.
1. WCPay eligible and WCPay installed but setup incomplete and assigned to 'control' -> Should not see the banner

**Scenario 4 WCPay eligible and WCPay installed but setup incomplete and assigned to 'treatment' -> Should see the banner**
1. Navigate to WooCommerce > Settings and Set the store country to an eligible WooCommerce Payments country, such as United States. (List of eligible countries here https://woocommerce.com/document/payments/countries/#section-1).
1. Navigate to WooCommerce > Settings and click Payments tab to trigger the experiment check and populate it into our helper plugin.
1. Navigate to **Tools > WCA Test Helper > Experiments** and toggle 'woocommerce_payments_settings_banner_2022_*' to treatment
1. Install and activate the WooCommerce Payments plugin directly using the WordPress plugin screen.
1. Go back to WooCommerce > Settings > Payments tab.
1. WCPay eligible and WCPay installed but setup incomplete and assigned to 'treatment' -> Should see the banner
![](https://user-images.githubusercontent.com/27843274/164361604-0bb67e2a-b1fc-44bb-9f69-bfd1591e5d46.png)

**Scenario 5 WCPay eligible and WCPay installed but setup incomplete and assigned to 'treatment' -> Should see the banner -> Skip payment welcome screen**
1. Navigate to WooCommerce > Settings and Set the store country to an eligible WooCommerce Payments country, such as United States. (List of eligible countries here https://woocommerce.com/document/payments/countries/#section-1).
1. Navigate to WooCommerce > Settings and click Payments tab to trigger the experiment check and populate it into our helper plugin.
1. Navigate to **Tools > WCA Test Helper > Experiments** and toggle 'woocommerce_payments_settings_banner_2022_*' to treatment
1. Install and activate the WooCommerce Payments plugin directly using the WordPress plugin screen.
1. Go back to WooCommerce > Settings > Payments tab.
1. WCPay eligible and WCPay installed but setup incomplete and assigned to 'treatment' -> Should see the banner
1. Click WCPay "Get Started" button in the banner
1. Confirm the button redirects you to the WC Pay connect page.
1. Go back and Click WCPay "Get Started" button in the payments table
1. Confirm the button also redirects you to the WC Pay connect page.
![](https://user-images.githubusercontent.com/4344253/168941758-75efa180-5d6d-48bb-8b56-2b69b111f18b.png)


**Scenario 6 WCPay eligible and WCPay installed and setup completed and assigned to 'treatment' -> Should not see the banner**
1. Navigate to WooCommerce > Settings and Set the store country to an eligible WooCommerce Payments country, such as United States. (List of eligible countries here https://woocommerce.com/document/payments/countries/#section-1).
1. Navigate to WooCommerce > Settings and click Payments tab to trigger the experiment check and populate it into our helper plugin.
1. Navigate to **Tools > WCA Test Helper > Experiments** and toggle 'woocommerce_payments_settings_banner_2022_*' to treatment
1. Install and activate the WooCommerce Payments plugin directly using the WordPress plugin screen. Complete the setup for WooCommerce Payments ([Developer mode information here](https://github.com/Automattic/woocommerce-payments/wiki/Resources-for-testing-WC-Payments))
1. Go back to WooCommerce > Settings > Payments tab.
1. WCPay eligible and WCPay installed and setup completed and assigned to 'treatment' -> Should not see the banner

### Change wcpay task display logic [#32923](https://github.com/woocommerce/woocommerce/pull/32923)
**_Workflow: WooCommerce Core Setup List_**


**Display the wcpay task when WooCommerce Payments is installed during the OBW**

1.  Use a fresh site
2. Choose a supported country like US in the `Store Details` step
3. Install WooCommerce Payments in the Business Details / Free Features step.
4. Go to `Woocommerce > Home`
5. Observe that `Get paid with WooCommerce Payments` task is displayed

**Display the wcpay task when WooCommerce Payments is installed via Plugins > Add New**

1.  Use a fresh site
2. Choose a supported country like US in the `Store Details` step
3. **Uncheck** WooCommerce Payments in the Business Details / Free Features step.
4. Install `WooCommerce Payments` via `Plugins > Add New`
5. Go to `Woocommerce > Home`
6. Observe that `Get paid with WooCommerce Payments` task is displayed

**Do not display the wcpay task when task list has been completed**

1.  Use a fresh site
2. Choose a supported country like US in the `Store Details` step
3. **Uncheck** WooCommerce Payments in the Business Details / Free Features step.
4. Go to `Woocommerce > Home`
5. Complete all tasks
6. Install `WooCommerce Payments` via `Plugins > Add New`
7. Go to `Woocommerce > Home`
8. Observe that `Get paid with WooCommerce Payments` task is **NOT** displayed
---

### Product Task experiment ([#32941](https://github.com/woocommerce/woocommerce/pull/32941), [#32973](https://github.com/woocommerce/woocommerce/pull/32973), [#32801](https://github.com/woocommerce/woocommerce/pull/32801), [#32779](https://github.com/woocommerce/woocommerce/pull/32779))
**_Workflow: WooCommerce Core Setup List_**

*Prerequisite*
1. Start with a fresh install of WooCommerce
1. Install and activate the latest [WooCommerce Test Helper plugin](https://github.com/woocommerce/woocommerce-admin-test-helper/releases/tag/v0.7.5)
1. Skip OBW
1. Navigate to **Tools > WCA Test Helper > Experiments** and add `woocommerce_products_task_layout_stacked` to treatment
1. Make sure your site has woocommerce_allow_tracking option set to yes

**Test no notice on the empty Products page**
1. Make sure debug is enabled or use query monitor
1. Go to the Products page
1. Observe No error/warning notices

**Testing control**
1. Navigate to WooCommerce > Home
2. Go to "Add products" task
3. Observe the old products task is displayed

**Testing card layout**
1. Go to `Tools > WCA Test Helper > Experiments`
1. Enable treatment for `woocommerce_products_task_layout_card`
1. Navigate to WooCommerce > Home
1. Go to "Add products" task
1. Observe new products task with card layout
![](https://user-images.githubusercontent.com/4344253/165481629-7f831851-a25f-41dc-a70d-45f6751df924.png)
1. Add a new product from the available templates Physical product, Digital product, Variable product, Grouped product, External product.

**Testing stacked layout**
1. Go to `Tools > WCA Test Helper > Experiments`
1. Enable treatment for `woocommerce_products_task_layout_stacked` and disable `woocommerce_products_task_layout_card`
1. Navigate to WooCommerce > Home
1. Go to "Add products" task
1. Observe new products task with stacked layout
![](https://user-images.githubusercontent.com/4344253/165283701-c382e9da-4fbf-415b-a85b-0e616d35165b.png)
1. Add a new product from the available templates Physical product, Digital product, Variable product, Grouped product, External product.

### Add experimental import products task ([#32835](https://github.com/woocommerce/woocommerce/pull/32835), [#33047](https://github.com/woocommerce/woocommerce/pull/33047))

1. Start with a fresh install of WooCommerce
1. Install and activate the latest [WooCommerce Test Helper plugin](https://github.com/woocommerce/woocommerce-admin-test-helper/releases/tag/v0.7.5)
1. Navigate to **Tools > WCA Test Helper > Experiments** and toggle `woocommerce_products_task_layout_stacked` to treatment
1. Make sure your site has woocommerce_allow_tracking option set to yes
1. Start OBW.
1. Choose Yes, on another platform in the Business Details step.
1. Navigate to WoocCommerce -> Home and click Add my products
1. You should see the new Import your products
![](https://user-images.githubusercontent.com/4723145/166078939-a5883048-ad4b-47da-94a4-fa319ac0a259.jpg)
1. Check the options work ok

### Add experimental sample products task ([#32960](https://github.com/woocommerce/woocommerce/pull/32960), [#32977](https://github.com/woocommerce/woocommerce/pull/32977), [#32815](https://github.com/woocommerce/woocommerce/pull/32815))


*Prerequisite*
1. Start with a fresh install of WooCommerce
1. Install and activate the latest [WooCommerce Test Helper plugin](https://github.com/woocommerce/woocommerce-admin-test-helper/releases/tag/v0.7.5)
1. Skip OBW
1. Navigate to **Tools > WCA Test Helper > Experiments** and toggle `woocommerce_products_task_layout_stacked` to treatment
1. Make sure your site has woocommerce_allow_tracking option set to yes


**Testing old sample import if not treatment**
1. Install `WooCommerce Admin Test Helper`
4. Go to `Tools > WCA Test Helper > Experiments`
2. Disable both `woocommerce_products_task_layout_stacked` and `woocommerce_products_task_layout_card` experiment
3. Make sure there are no products in store (if there are in trash, empty them)
1. Go to appearance task `/wp-admin/admin.php?page=wc-admin&task=appearance`
2. Click on "Import products" button
4. Go to Products page
6. Observe 18 products are imported

**Testing sample import under treatment**
1. Go to `Tools > WCA Test Helper > Experiments`
1. Enable treatment for either `woocommerce_products_task_layout_stacked` or `woocommerce_products_task_layout_card`
1. Trash all products & empty trash
2. Go to Products task
3. Click on "Load sample products"
3. Observe that a confirmation dialog is displayed
3. Click Import sample products button
4. Observe 9 products are imported


**Testing fashion sample import under treatment**
1. Go to `Tools > WCA Test Helper > Experiments`
1. Enable treatment for either `woocommerce_products_task_layout_stacked` or `woocommerce_products_task_layout_card`
1. Trash all products & empty trash
2. Go to Products task
3. Click on "Load sample products"
3. Observe that a confirmation dialog is displayed
3. Click Import sample products button
4. Observe 9 fashion products are imported
---

### Add WooCommerce > Subscriptions admin menu item and empty state offer screen [#32957](https://github.com/woocommerce/woocommerce/pull/32957)
**_Workflow: WooCommerce Core_**


1. Start with a fresh install of WooCommerce
1. Install and activate the latest [WooCommerce Test Helper plugin](https://github.com/woocommerce/woocommerce-admin-test-helper/releases/tag/v0.7.5)
2. **Plugin eligibility**: Ensure the following plugins are not installed at all: 
    - WooCommerce Subscriptions
    - WooCommerce Payments
    - Sumo Subscriptions
    - Yith Subscriptions
    - Subscripto
    - Subscriptions For WooCommerce
3. **Store tracking eligibility:** Your store allows tracking.
    - This checkbox should be checked: **WooCommerce → Settings → Advanced → WooCommerce.com → Enable tracking**.
3. **Store location eligibility:** For the menu item to be displayed your store needs to based in the US. 
     - Go to **WooCommerce > Settings** and make sure your store is set to a US based address. 
3. **Store age criteria:** To view the subscription menu item your store will need to have been active for more than 6 months - we're testing this experiment on established stores. If your store doesn't meet this criteria, you can use the following code snippet with the [code snippet plugin](https://wordpress.org/plugins/code-snippets/): 
    - `update_option( 'woocommerce_admin_install_timestamp', strtotime( '-6 month' ) );`
    - **_or_** change the `woocommerce_admin_install_timestamp` option to `1620866357` (timestamp from ~1 year ago) via the `/wp-admin/options.php` page.
5. **Paid order criteria:** Only stores with at least 1 order in the last 30 days are eligible. If your store doesn't have an order in the last 30 days. Either: 
     1. Set any existing pending or failed order to processing or completed 
     2. If you don't have any order at all, you can just manually create one in **WooCommerce > Orders > Add new** and set it to processing or completed status 
6. If you meet all the criteria above you should see a **WooCommerce > Subscriptions (new)** menu item.
7. View the **WooCommerce > Subscriptions (new)** page. 
     - The 'new' badge should disappear on subsequent page loads.

<p align="center">
<img width="322" alt="Screen Shot 2022-05-11 at 2 34 56 pm" src="https://user-images.githubusercontent.com/8490476/167772790-ef299bac-7d6b-4245-a640-5022c8c23e35.png">
</p>

#### The error scenario

If an error occurs during plugin installation and activation an error message will be displayed directing the user to install the WooCommerce Payments plugin manually. 

To test this flow:

1. Add the following code snippet to your site. 
2. Go to **WooCommerce -> Subscriptions**
4. Click **"Get started"**
5. An error should occur installing the plugin. See example below. 

```
define( 'DISALLOW_FILE_MODS', true );
```

<p align="center">
<img width="1200" alt="Screen Shot 2022-05-11 at 3 00 59 pm" src="https://user-images.githubusercontent.com/8490476/167772680-233c53f2-5871-4f29-b7e3-3a66d5a5ca75.png">
</p>

❗**Note:** The link takes the user to the [WooCommerce Payments wp.org page](https://wordpress.org/plugins/woocommerce-payments/).

#### The success scenario

1. Go to **WooCommerce > Subscriptions**
2. Click **"Get started"**
3. WooCommerce Payments will be installed and activated in the background
4. Once complete, you will be directed to the “Add new product” page or to the WCPay onboarding flow depending on which experiment treatment you were assigned to. Please see the "Testing the treatments" section below for more instructions.

#### The dismiss scenario

1. Go to **WooCommerce > Subscriptions**
2. Click **"No thanks"**
3. You should be redirected to the **WooCommerce > Home** screen and the subscriptions menu item should no longer be displayed.

**Note:** If you need to bring the menu item back, delete or change the `woocommerce-wcpay-subscriptions_dismissed` wp option.

#### Testing the treatments

Download, install and activate the [WooCommerce Admin Test Helper](https://github.com/woocommerce/woocommerce-admin-test-helper/releases/tag/v0.7.5) plugin.

Navigate to **Tools → WCA Test Helper → Experiments**. This page should contain a row for the "woocommerce_wcpay_subscriptions_page_202207_v1" experiment.

Here you can toggle between the control (treatment A) and the treatment (treatment B).

#### Treatment A

1. Toggle to the control experience from **Tools → WCA Test Helper → Experiments**.
2. Navigate to **WooCommerce → Subscriptions**.
3. Observe the following step headers in the "You’re only steps away from selling subscriptions" section.
     1. Create a subscription
     2. Create and connect your account
     3. Provide a few business details
4. Click the "Get started" button.
5. The WooCommerce Payments plugin will be installed & activated and you will be redirected to the “Add new product” page.

#### Treatment B

1. Toggle to the treatment experience from **Tools → WCA Test Helper → Experiments**.
2. Navigate to **WooCommerce → Subscriptions**.
3. Observe the following step headers in the "You’re only steps away from selling subscriptions" section.
     1. Create and connect your account
     2. Provide a few business details
     3. Create subscriptions
4. Click the "Get started" button.
5. The WooCommerce Payments plugin will be installed & activated and you will be redirected to the WCPay onboarding flow.

---

### Update add product task to only show "subscriptions" product type for stores in the US [#33068](https://github.com/woocommerce/woocommerce/pull/33068)
**_Workflow: WooCommerce Core Setup List_**


1. Start with a fresh install of WooCommerce
1. Install and activate the latest [WooCommerce Test Helper plugin](https://github.com/woocommerce/woocommerce-admin-test-helper/releases/tag/v0.7.5)
1. Navigate to **Tools > WCA Test Helper > Experiments** and toggle `woocommerce_products_task_layout_stacked` to treatment
1. Make sure your site has `woocommerce_allow_tracking` option set to `yes`
4. Go to OBW
5. Set `Country` to the US
6. Select "Subscriptions" in the `Product Types` step.
7. Navigate to `WooCommerce > Home`
8. Go to "Add products" task
9. Observe that the subscriptions product type is shown
10. Go to `woocommmerce > Settings`
11. Change `Country / State` to another country.
12. Go back to "Add products" task
13. Observe that the subscriptions product type is hidden.


-------

### Add TikTok marketing task [#32850](https://github.com/woocommerce/woocommerce/pull/32850)
**_Workflow: WooCommerce Core Setup List_**

1. Start with a fresh install of WooCommerce
1. Skip OBW
1. Navigate to WooCommerce > Settings > Advanced > woocommerce.com.
1. Disable (untick) Enable tracking and Show Suggestions.
1. Navigate to WooCommerce > Home and begin the Set up marketing tools task.
1. Confirm the TikTok plugin is listed under GROW YOUR STORE
![](https://user-images.githubusercontent.com/9312929/169266617-d11c5250-9351-4b3e-8871-2563b1db9a76.png)
1. Go back to OBW and change the store country to that is not one of in the [list](https://github.com/woocommerce/woocommerce/pull/32850/files#diff-f508723b8f4a18b29a46152942aa4b58d21a5ddf06866e1238a734bd458f4eb6R473). for example Brunei.
1. Go back to the marketing task and confirm the plugin is no longer visible.
1. Go back to OBW and change the store country back.
1. Go back to the marketing task and click GET STARTED for the TikTok plugin. Make sure the plugin gets installed without any errors.

-----

### Adding badge to legacy admin menu to indicate remaining onboarding tasks [#32611](https://github.com/woocommerce/woocommerce/pull/32611)
**_Workflow: WooCommerce Core Setup List_**


1. Start with a fresh install of WooCommerce
3. Notice that no badge is displayed before completing any tasks (Unless one is auto-completed, which is true for at least one of the experiments)
4. Complete the setup wizard, and notice that the badge is now displayed indicated remaining tasks
![image](https://user-images.githubusercontent.com/444632/163244183-66822cfc-0f7b-47af-b0c3-6de266fcb47a.png)
5. Complete a couple other tasks, notice that the badge is updated properly. (don't complete all of them)
6. Hide the task list, and notice that the badge disappears
7. Display the task list again through Help -> Setup Wizard -> Task List -> Enable
8. Notice badge reappears
9. Complete the setup task list.
10. Notice the badge now disappears again.

------

### Update react-dates to 21.8.0 [#32954](https://github.com/woocommerce/woocommerce/pull/32954)
**_Workflow: WooCommerce Admin**

1. Navigate to Analytics -> Overview
1. Click Date range: and make sure the date range works as expected.

-----

### Remove memoize-one from woo admin & update it to ^6.0.0 for woo components [#32936](https://github.com/woocommerce/woocommerce/pull/32936)
**_Workflow: WooCommerce Admin_**

1. Go to Analytics > Overview
1. Confirm that all charts should be rendered without errors.

-----

### Allow removal of all zone regions from a shipping zone [#32828](https://github.com/woocommerce/woocommerce/pull/32630)
**_Workflow: WooCommerce Core_**

1. Go to WC > Settings > Shipping.
1. Give it a name and choose a region.
1. Save changes.
1. Remove all the zone regions and click "Save Changes" again.
1. Confirm that changes are saved correctly.

------

### Mark marketing task as complete when an extension is installed [#32630](https://github.com/woocommerce/woocommerce/pull/32630)
**_Workflow: WooCommerce Core Setup List_**


1. In a brand new store, go through the OBW, and in step 4 (Business Details), go to `Free features` and install the `MailPoet` extension.
2. Finish the OBW.
3. Go to the `Home` screen and verify that the marketing task is marked as completed.
4. Delete the `MailPoet` extension.
5. Verify that the marketing task is not marked as completed now.

------

### Remove WCAdmin deactivation note [#33028](https://github.com/woocommerce/woocommerce/pull/33028)
**_Workflow: WooCommerce Admin_**


1. In a fresh site, install & activate [WooCommerce 6.4.1](https://downloads.wordpress.org/plugin/woocommerce.6.4.1.zip)
2. Install & activate [WooCommerce Admin 3.2.1](https://github.com/woocommerce/woocommerce-admin/releases/download/v3.2.1/woocommerce-admin.zip)
3. Go to Home > WooCommerce
4. Observe the note "Deactivate old WooCommerce Admin version" exists
![](https://user-images.githubusercontent.com/3747241/168200994-264f8d03-5572-47d5-9fb3-ccd33c975de2.png)
5. Upgrade to WooCommerce 6.6
7. Observe the note is removed after upgrade and WooCommerce Admin has been deactivated

-----

### Fix get_options function deprecation notice in WC 6.5 RC [#32891](https://github.com/woocommerce/woocommerce/pull/32891)
**_Workflow: WooCommerce Core_**

4. Go to **WooCommerce > Settings**
5. Confirm no deprecation notice in the PHP error log - `The Automattic\WooCommerce\Admin\API\Options::get_options function is deprecated since version 3.1`

-----

### Use the price decimal separator to format product weight and dimensions [#32746](https://github.com/woocommerce/woocommerce/pull/32746)
**_Workflow: WooCommerce Core_**


1. Set your thousand separator as a dot (.) and decimal separator as a comma (,):
 ![image](https://user-images.githubusercontent.com/38109855/164837691-b1f9cff5-59c8-467d-8b20-0013d678f0c3.png)
2. Edit a product or create a new, and try to add a dot as decimal in the weight and any of dimensions fields (you shouldn't be able to):
 ![image](https://user-images.githubusercontent.com/38109855/164838082-db66793c-40c4-46c2-95c7-5ed67056951d.png)
3. Save your changes and check if they're still using the comma as separator:
 ![image](https://user-images.githubusercontent.com/38109855/164838064-b321cb09-0f1d-473b-bdbc-b88f6b257ce6.png)
4. Set your thousand separator as a comma (,) and decimal separator as a dot (.) and check if the weight and dimensions values follows your new settings:
 ![image](https://user-images.githubusercontent.com/38109855/164838139-4971b5a5-130e-4fff-9542-1de3896c2909.png)
5. Now, the warning will appear if you try to use a comma instead:
 ![image](https://user-images.githubusercontent.com/38109855/164838342-2122aab1-5ffd-4abc-bda1-f3492b23960b.png)

-----

### Fix progress header title [#32786](https://github.com/woocommerce/woocommerce/pull/32786)
**_Workflow: WooCommerce Core Setup List_**


1. Start with a fresh install
2. Install and activate the latest [WooCommerce Test Helper plugin](https://github.com/woocommerce/woocommerce-admin-test-helper/releases/tag/v0.7.5)
3. Navigate to **Tools > WCA Test Helper > Experiments** and toggle `woocommerce_tasklist_setup_experiment_2_2022_*` to treatment.
4. Navigate to **WooCommerce > Home**, start the onboarding wizard, and press skip.
5. The progress header should show up with a `Welcome to <site name>` above the task list.
6. Now start and finish the OBW.
7. The progress header should stay the same.
8. Finish another task.
9. Now the progress header should say `Let's get you started :rocket:`.
10. Finish all the tasks.
11. The message `You've completed store setup` will be visible.
12. Refresh the page or select `Show setup task list` in the kebab menu. 
13. Now the progress header should show: `Welcome to <site name>`.

------

### Add Preview store button to Home screen [#32739](https://github.com/woocommerce/woocommerce/pull/32739)
**_Workflow: WooCommerce Admin_**


2. Go to the Home screen and verify the `Preview store` button is visible in the Activity panel. 
![](https://user-images.githubusercontent.com/79307566/155334635-61f5e507-6d9a-49c0-8caa-1ea6b3163e34.png)
3. Press the button.
4. The store's URL should be opened in a new tab.

------

### Cleanup and fix translation path changes [#33226](https://github.com/woocommerce/woocommerce/pull/33226)
**_Workflow: WooCommerce Admin_**


1. Install Woocommerce and set the site language to a language with good translation coverage such as French (France) or German
Go to: Dashboard > Settings > General and change the Site language.
Go to:  Dashboard > Updates and click on the button to update translations
2. Check that translations are working, both in the onboarding wizard and analytics screens

![image](https://user-images.githubusercontent.com/27843274/170637577-868d7bf5-5565-449b-bef8-fc23f35cecd4.png)

![image](https://user-images.githubusercontent.com/27843274/170637637-f1b267a7-d3c4-40ba-bfc0-8682807f3b3b.png)

------

### Add check for post_types key [#33180](https://github.com/woocommerce/woocommerce/pull/33180)
**_Workflow: WooCommerce Blocks**



1. Install and active `Quadrat` theme. [https://en-gb.wordpress.org/themes/quadrat/](https://en-gb.wordpress.org/themes/quadrat/)
2. Go on the page for adding a product (`/wp-admin/post-new.php?post_type=product`)
3. Be sure that it is not raised the warning: `Warning: in_array() expects parameter 2 to be array, null given in /plugins/woocommerce/includes/admin/class-wc-admin-meta-boxes.php on line 279`
