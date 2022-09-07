WooCommerce 6.9 includes:

- [WooCommerce Blocks Updates](#woocommerce-blocks-updates)
- [WooCommerce Core Updates](#woocommerce-core-updates)

---
## WooCommerce Blocks Updates

### Blocks 8.3.2 [#34543](https://github.com/woocommerce/woocommerce/pull/34543)

#### Fix Best Selling Products block ordering [(7025)](https://github.com/woocommerce/woocommerce-blocks/pull/7025)

1. Place a test order on a product if you haven't done so already on your store. Make sure you mark this order as complete in WooCommerce > Orders after checkout.
1. Create a page and add the best [best_selling_products] shortcode.
1. Create a 2nd page and add Best Selling Products block.
1. View the 1st page (the one that has the [best_selling_products] shortcode) on the frontend.
1. View the 2nd page (the one that has the Best Selling Products block) on the frontend.
1. Verify that the sorting of the items in these 2 pages are exactly the same. 

### Blocks 8.1.0-8.3.1 [#34359](https://github.com/woocommerce/woocommerce/pull/34359)

#### Blocks [8.1.0](https://github.com/woocommerce/woocommerce-blocks/blob/trunk/docs/internal-developers/testing/releases/810.md#feature-plugin-and-package-inclusion-in-woocommerce)

##### Update WooCommerce block template descriptions. ([6667](https://github.com/woocommerce/woocommerce-blocks/pull/6667))

1. Activate a block theme, like Twenty Twenty-Two.
2. Open the Appearance > Editor (Beta).
3. Using the dropdown arrow next to the Template name, select the Browse all templates button.
4. Confirm the following updated WooCommerce templates' descriptions:
    - Single Product: Displays a single product.
    - Product Catalog: Displays your products.
    - Products by Category: Displays products filtered by a category.
    - Products by Tag: Displays products filtered by a tag.
    - Product Search Results: Displays search results for your store.

##### Add filter URL support to filter blocks when filtering for All Products block. ([6642](https://github.com/woocommerce/woocommerce-blocks/pull/6642))

For each filter block (by Price, by Attribute, by Stock and Active filters) ensure:

1. No regression when used with PHP templates.
2. The URL is updated when checking or unchecking filters.
3. For filter blocks using the filter button, the URL is updated after clicking the filter button.
4. With the updated URL, all selected filters are set correctly after reloading the page. Filter blocks with or without the filter button should work the same.
5. Removing the filter from the Active Filters block should update the URL and the corresponding filter block.

##### Add: Allow choosing between single and multiple sections. ([6620](https://github.com/woocommerce/woocommerce-blocks/pull/6620))

1. Edit a page containing an attribute filter block.
2. See no "Attempt block recovery" button for that block.
3. Select that attribute filter block, and see the new setting "Allow selecting multiple options?" set to "Multiple by default".
4. Switch that setting to Single. See the Query Type setting disappear.
5. Switch back to Multiple. Set display style to Dropdown and query type to AND.
6. Save the page.
7. Visit the page on the front end, and see that we can select multiple attributes.

##### Prevent Featured Product block from breaking when product is out of stock + hidden from catalog. ([6640](https://github.com/woocommerce/woocommerce-blocks/pull/6640))

1. Add a Featured Product block to a page and save.
2. Head to the product and set the product to Out of Stock.
3. Under WooCommerce > Settings > Products > Inventory, check the box that says "Hide out of stock items from the catalog".
4. Return to the page with your Featured Product block, select it, and select "Edit" to choose a new product to feature.
5. Make sure the block can still be edited to choose a new product.

##### Contrast improvement for checkout error messages when displayed over a theme's dark mode. ([6292](https://github.com/woocommerce/woocommerce-blocks/pull/6292))

1. Use a theme that supports dark mode and enable it, e.g. Eksell. You can do this by going to Appearance > Themes > Make sure Eksell is the active theme > Click 'Customize' in the Eksell theme > Colors > Scroll down to the setting `Enable Dark Mode Color Palette` and check it.
2. Create a test page and add the checkout block.
3. Click on the checkout block and activate the option Style » Dark mode inputs in the sidebar.
4. Save that test page and go to the frontend.
5. Add a product to the cart and go to the test page with the checkout block.
6. Clear all form fields, if they're pre-filled, and click on place order.
7. See the error messages with sufficient color contrast.

**Before the contrast improvement**

![](https://user-images.githubusercontent.com/17236129/164450118-2652edf1-7b16-47c0-8d7c-df3a3f5f3404.png)

**After the contrast improvement**

![](https://user-images.githubusercontent.com/17236129/164450213-051fd1f8-274c-46e3-9018-61fca6bc2d7b.png)


#### Blocks [8.1.0](https://github.com/woocommerce/woocommerce-blocks/blob/trunk/docs/internal-developers/testing/releases/820.md#feature-plugin-and-package-inclusion-in-woocommerce)

##### Remove compatibility notice for Mini Cart block ([6803](https://github.com/woocommerce/woocommerce-blocks/pull/6803))

0. Make sure you have a blocks theme active (like Twenty Twenty-Two).
1. Clear the local storage of your browser.
2. Add the Mini Cart block to the header template part.
3. Don't see compatibility notice.
4. Create a new page > Add the Cart block to that page.
5. See the compatibility notice as normal.

##### Add new icon for mini cart block ([6784](https://github.com/woocommerce/woocommerce-blocks/pull/6784))

1. Make sure you have a blocks theme active (like Twenty Twenty-Two).
2. Navigate to **Appearance > Editor (Beta)** and add a Mini Cart block somewhere in your site.
3. Select the Mini Cart block in the editor and confirm the icon in the inserter and toolbar reflect the changes.

| Before | After |
| ------ | ----- |
|  ![CleanShot 2022-07-28 at 14 57 58](https://user-images.githubusercontent.com/481776/181622493-d618649c-e9ee-4649-9e10-a2aed6737fc5.png)  |  ![CleanShot 2022-07-28 at 15 31 41](https://user-images.githubusercontent.com/481776/181622516-4bade22f-944a-488e-aacc-6094afa97efe.png)  |

##### Fix: Replace DropdownSelector with FormTokenField from Gutenberg ([6647](https://github.com/woocommerce/woocommerce-blocks/pull/6647))

1. Add the Filter Products by Attribute block and the All Products block into a post or page.
2. Change the display type of Filter Products by Attribute to `Dropdown`.
3. Ensure the block functions normally.
4. Enable the Filter button, and ensure the block functions normally.

##### Use the archive-product template to render product attributes pages ([6776](https://github.com/woocommerce/woocommerce-blocks/pull/6776))

1. Make sure you have a blocks theme active (like Twenty Twenty-Two).
2. Navigate to `Products` > `Attributes` and edit an existing one or create a new one.
3. Click the `Enable Archives` option and save, go back.
4. Click `Configure terms` next to your attribute.
5. Hover over one of the terms and click the `View` link of one of the attributes.
6. Check that the page is rendered with a header, a footer, and using a product grid.

| Before | After |
| ------ | ----- |
| <img width="1338" alt="Screenshot 2022-07-27 at 16 38 51" src="https://user-images.githubusercontent.com/186112/181275852-03346db7-efa1-40bc-9e11-17d5c83fafe8.png"> | ![Screenshot 2022-07-27 at 16 38 41](https://user-images.githubusercontent.com/186112/181275933-3b712c54-1c6f-4578-8a25-659052cde175.png)|

##### All Products block: Migrate to block.json ([6754](https://github.com/woocommerce/woocommerce-blocks/pull/6754))

1. Add the All Products block to a post or page.
2. Verify it works as before in the editor and the frontend and there are no errors.

##### Start using block.json and convert to TS the Product by Category block ([6680](https://github.com/woocommerce/woocommerce-blocks/pull/6680))

Test that there are no regressions compared with the previous `Products by Category` block version.

1. Create a page and add a `Products by Category` block.
2. Save the page and check it renders correctly the default config in the frontend.
3. Edit the page again and make some changes to the block (hiding some content, changing columns number, ordering, etc.).
4. Save the page and check it renders properly with the new config.

##### Start using block.json and convert to TS the Product Best Sellers block ([6683](https://github.com/woocommerce/woocommerce-blocks/pull/6683))

Test that there are no regressions compared with the previous `Product Best Sellers` block version.

1. Create a page and add a `Product Best Sellers` block.
2. Save the page and check it renders correctly the default config in the frontend.
3. Edit the page again and make some changes to the block (hiding some content, changing columns number, ordering, etc.).
4. Save the page and check it renders properly with the new config.

##### Select the correct inner button for the "Featured Item" button to update its url ([6741](https://github.com/woocommerce/woocommerce-blocks/pull/6741))

1. Create a new page and add a `Featured Product` block.
2. Edit the block and select a different product.
3. Make sure the button URL on the block is updated to the new product link.
4. Duplicate the block and change the new block to a different product.
5. Make sure the button URL on the block is updated to the new product link.
6. Repeat 1-5 for the `Featured Category` block.

##### Fix: navigate through Mini Cart contents with keyboard ([6731](https://github.com/woocommerce/woocommerce-blocks/pull/6731))

1. In the site editor, add the Mini Cart block to your site header.
2. Edit the Mini Cart template part and add an image in the inner contents.
3. In the frontend, add some products to the Cart.
4. With the keyboard, open the Mini Cart.
5. With the <kbd>Tab</kbd> key try to navigate to the Mini Cart products.
6. Notice you can focus the Mini Cart products inner elements.

##### Fix: WooCommerce messages don't appear in block themes with Mini Cart block ([6728](https://github.com/woocommerce/woocommerce-blocks/pull/6728))

1. Switch to a block theme (ie: Twenty Twenty-Two), add the Mini Cart block to the header, and go to a product page.
2. Add the product to your cart.
3. Notice the add to cart success message is shown on the top of the page.

##### SearchListControl: Fix preserving case of original item ([6551](https://github.com/woocommerce/woocommerce-blocks/pull/6551))

1. Add a “Hand-picked Products” block to your page.
2. Type the name of one of your products with the incorrect case (e.g. if you have imported the sample data, type “hOoDiE”.
3. Make sure all matching products appear on the list.
4. Make sure all items on the list preserve their original case.


| Before | After |
| ------ | ----- |
| <img width="747" alt="172268138-7445fbf1-ad25-4716-8b5a-ee4b463af54b" src="https://user-images.githubusercontent.com/1847066/173202016-249f5fe1-08f1-4ab9-aec5-18507c754d68.png"> |  ![Screenshot 2022-06-11 at 21 16 42](https://user-images.githubusercontent.com/1847066/173202019-aa3659e5-0dd4-454b-95bd-f2ead03ee40d.png) |


#### Blocks [8.2.1](https://github.com/woocommerce/woocommerce-blocks/blob/trunk/docs/internal-developers/testing/releases/821.md#feature-plugin)

##### Ensure onChange is set for radio buttons in `SavedPaymentMethodOptions` ([6825](https://github.com/woocommerce/woocommerce-blocks/pull/6825))

1.  Install Stripe, set it up so you can use it at Checkout.
2. Add items to your cart and go to checkout. Add a credit/debit card via stripe and choose `Save payment information to my account for future purchases.`
3. Check out. Repeat step 2 once more with a different card number. **Ensure the new card you use ends in four different numbers than the first one!** You can see test cards here: <https://stripe.com/docs/testing>
4. Add items to your cart and go to checkout a third time. This time ensure you can switch between saved cards.
   <img width="662" alt="image" src="https://user-images.githubusercontent.com/5656702/182586601-d0cd308f-b8fa-45f3-9ce6-1b2f142d13c3.png">
5. Check out successfully, and then go to the back end of your site. Go to the orders you made (WooCommerce -> Orders) and for each order check the payment method used (you'll need to follow this through to Stripe), and ensure the card number used matches the one you chose in the Checkout block. (Click the link on the order page)
   <img width="880" alt="image" src="https://user-images.githubusercontent.com/5656702/182587320-4f8e511a-b4cc-4420-a91a-cb2732617183.png">

#### Blocks [8.3.0](https://github.com/woocommerce/woocommerce-blocks/blob/trunk/docs/internal-developers/testing/releases/830.md#feature-plugin-and-package-inclusion-in-woocommerce)

##### Enable the Cart and Checkout blocks when WooCommerce Blocks is bundled in WooCommerce Core. ([6805](https://github.com/woocommerce/woocommerce-blocks/pull/6805))

**Cart Block**:

1. In the Cart Block in the editor, ensure the shipping calculator is enabled.
2. Enable coupons on your site (WooCommerce -> Settings -> General -> Enable the use of coupon codes) and add one.
3. Add two shipping methods for different locations, e.g. two for USA and two for UK.
4. Do not add items to your cart.
5. Go to the Cart Block and ensure the empty cart is displayed.
6. Add items to your cart and revisit the Cart Block.
7. Enter your address in the shipping calculator, ensure the correct shipping prices are displayed based on your location.
8. Enter a coupon and ensure it works, and the price is modified accordingly.
9. Modify the quantities of items in your cart, ensure it works and the prices update properly.
10. If you have express payments enabled and working, try checking out from the Cart Block using GPay or Apple pay.
11. If you don't, hit proceed to checkout and ensure it works correctly.

**Checkout Block**:

1. Go to WooCommerce -> Settings -> Accounts & Privacy and enable ` Allow customers to create an account during checkout` and `Allow customers to log into an existing account during checkout`.
2. Go to Checkout Block editor, select contact information block and enable `Allow shoppers to sign up for a user account during checkout`.
3. Enable the Stripe payment method, COD, and cheque.
4. Log out of the site then add items to your cart and go to the Checkout Block.
5. Check the `create account` box when entering your details.
6. Remove the coupon added in the Cart testing steps, and try re-adding it.
7. Change shipping methods and ensure the prices update.
8. Change address, ensure shipping prices update when the country changes.
9. Leave some fields empty on the address form, ensure you get an error.
10. Re-fill them and enter an invalid ZIP code. (Set country to UK and enter 234345 as the Postcode). Ensure you see an error at the top of the block.
11. Correct the error (A valid one is `SW19 1AA` if in UK).
12. Check out and ensure it works and the order is logged correctly.
13. Ensure you received emails relating to your order (if using Local WP you can go to your site -> tools -> mailhog to check this).

##### Refactor Product Categories block to use block.json. ([6875](https://github.com/woocommerce/woocommerce-blocks/pull/6875))

**WooCommerce Blocks**:

1. Add Product Categories List block as a widget (Appearance → Widgets)
2. Open block settings
3. Test block controls, save, and review if it still renders correctly in the frontend

##### Add feedback box to the Cart & Checkout Inner Blocks in the inspector. ([6881](https://github.com/woocommerce/woocommerce-blocks/pull/6881))

1. Go to the Cart and Checkout editor pages
2. Select the Block and each of its inner blocks. You should notice the feedback box in the inspector.

![image](https://user-images.githubusercontent.com/14235870/183031149-73a4bb4b-975a-4c9e-a82f-9241a61beb8a.png)

##### Add notice to Cart and Checkout blocks' inspector controls which links to the list of compatible plugins. ([6869](https://github.com/woocommerce/woocommerce-blocks/pull/6869))

1. Go to the editor, insert the Checkout block.
2. Select it, verify you see the notice. Click through each and every inner block and ensure the notice displays for it.
3. Dismiss the notice, click back through the inner blocks and ensure the notice is gone. Reload the page, ensure the notice is still gone.
4. Go to the editor, insert the Cart block.
5. Select it, verify you see the notice. Click through each and every inner block and ensure the notice displays for it.
6. Dismiss the notice, click back through the inner blocks and ensure the notice is gone. Reload the page, ensure the notice is still gone.
7. Clear local storage again.
8. Go back to the Cart and Checkout blocks and ensure the notice is back.
9. Create a new page. Add the Checkout Block. Select it and verify the sidebar contains the default warning:
<img width="266" alt="image" src="https://user-images.githubusercontent.com/5656702/183895778-44d3d079-09a4-4806-9096-e80e2a46a318.png">.
Verify the wording says **checkout**.
10. Add the Cart Block, ensure the same notice appears but ensure it says **cart**.

##### Add the ability to register patterns by adding them under the "patterns" folder and add the new "WooCommerce Filters" pattern. ([6861](https://github.com/woocommerce/woocommerce-blocks/pull/6861))

1. Create a new page with the `All Products` block.
2. Open the block inserter, go to the patterns tab, and select the WooCommerce category from the dropdown
3. Make sure you see a pattern under that category named: `WooCommerce Filters`
4. Click on it to insert it on the page.
5. Check that all 4 filter blocks (by attribute, price, stock, and active filters) are added.
6. Complete the filter by attribute by selecting one of them.
7. Save the page and make sure all the filters are rendered on the front-end.

##### Update billing address when shipping address gets change in shipping calculator at Cart block. ([6823](https://github.com/woocommerce/woocommerce-blocks/pull/6823))

1. Add a product to the cart and go to the Cart block.
2. Add a new address with a valid zip code in the Shipping calculator, different from what you already used.
3. Click on the Update button and wait for the update.
4. Proceed to Checkout.
5. In the Checkout block, see the new address for shipping being added to the Shipping address.
6. Uncheck the checkbox for `Use same address for billing`.
7. Look at the Billing address form and confirm it has the same address which was selected in the shipping calculator.

##### Fix: Add font-weight controls to the Mini Cart block text. ([6760](https://github.com/woocommerce/woocommerce-blocks/pull/6760))

1. Make sure you have a blocks theme active (like Twenty Twenty-Two).
2. Navigate to Appearance > Editor (Beta) and add a Mini Cart block somewhere in your site.
3. In the editor, select the Mini Cart block and, in the block settings, choose Font Weight under the Typography section.
4. Adjust the font weight to something other than the Default.
5. Confirm changes are present in the editor.
6. Save changes and preview the frontend to confirm the changes have persisted.


#### Blocks [8.3.1](https://github.com/woocommerce/woocommerce-blocks/blob/trunk/docs/internal-developers/testing/releases/831.md#feature-plugin-and-package-inclusion-in-woocommerce)

##### Prevent unnecessarily showing the item names in a shipping package if it's the only package. ([6899](https://github.com/woocommerce/woocommerce-blocks/pull/6899))

1. Set up shipping zones so you have multiple methods for your country (flat rate and free is fine) and a single method for a different country.
2. Install the ["Multiple Packages for WooCommerce" plugin](https://wordpress.org/plugins/multiple-packages-for-woocommerce/)
3. Navigate to WooCommerce -> Settings -> Multiple Packages
4. Adjust the settings to work based on "Per Product"
5. Add two items that require shipping to your cart.
6. Go to the Cart block. Ensure you see the item name listed under each package.
7. Remove one of the items, ensure the list of shipping options updates and does not include the item name.
8. Change your address to one that only has a single shipping method. Repeat steps 5-7.
9. Repeat 5-7 on the Checkout block too.

### Blocks 8.0.0 [#34021](https://github.com/woocommerce/woocommerce/pull/34021)

#### Enhancement: Footer Template Parts use now `<footer>` instead of `<div>` and Header uses `<header>` instead of `<div>`. ([6596](https://github.com/woocommerce/woocommerce-blocks/pull/6596))

1. Go to a WooCommerce page and view the source.
2. Check the header is wrapped in a `<header>` tag, not in a `<div>` tag.
3. Check the footer is wrapped in a `<footer>` tag, not in a `<div>` tag.

#### Enhancement: Replace the ProductTag tax_query field to be the term_id instead of the id. ([6585](https://github.com/woocommerce/woocommerce-blocks/pull/6585))

1. Create a page and add a `Products by Tag` block.
2. Check that is rendered correctly in the editor.
3. Save the page and check that is rendered correctly in the frontend.

#### Fix: Ensure WooCommerce templates show correct titles. ([6452](https://github.com/woocommerce/woocommerce-blocks/pull/6452))

1. Install and activate the [Extendable theme](https://wordpress.org/themes/extendable/).
2. Go to `Appearance → Editor → Browse all templates`.
3. Make sure you have `archive-product.html` in your theme's templates directory.
4. Notice the templates shows the correct title and description and not the file name like e.g. `archive-product.html`.



## WooCommerce Core Updates

###  Enable WC Customizer panels in customize.php routes also for block themes [#34443](https://github.com/woocommerce/woocommerce/pull/34443)

**With a classic theme (ie: Storefront)**

1. Verify links to the Customizer are shown in the admin top bar and under Appearance (in the admin sidebar).
2. Verify you can access the Customizer normally and modify settings under the WooCommerce panel.
3. Verify once you save the settings and reload the page, they are persisted.

**With a block theme (ie: Twenty Twenty Two)**

1. Verify there are no links to the Customizer anywhere: not in the admin top bar neither under Appearance (in the admin sidebar).
2. Verify you can access the Customizer if you write (`/wp-admin/customize.php` in the URL bar of your browser).
3. Verify you can modify settings under the WooCommerce panel.
3. Verify once you save the settings and reload the page, they are persisted.

###  Update product task experiment names to re-run [#34495](https://github.com/woocommerce/woocommerce/pull/34495)

1. Navigate to **Tools > WCA Test Helper > Experiments** and add `woocommerce_products_task_layout_card_v3`  to treatment
2. Go to **WooCommerce > Home > Add products**
3. Observe the [Card UI](![GOKsL3.png](https://user-images.githubusercontent.com/4509348/188791339-f3540520-0ed6-4274-95ee-6fd61c33a328.png)) is displayed
1. Navigate to **Tools > WCA Test Helper > Experiments** and add `woocommerce_products_task_layout_card_v3`  to control and `woocommerce_products_task_layout_stacked_v3` to treatment
2. Go to **WooCommerce > Home > Add products**
3. Observe the [Stacked UI](![LJ79Wh.png](https://user-images.githubusercontent.com/4509348/188791338-5c18a1fb-153c-4492-96d3-fb88449ea555.png)) is displayed

###  Revert skip button changes on the OBW pages [#34455](https://github.com/woocommerce/woocommerce/pull/34455)

1. Start with a fresh site
3. Start OBW ane make sure skip button has been removed, except from the first page. 

### Fix store details fails to save store address after navigating back to the tab ([34426](https://github.com/woocommerce/woocommerce/pull/34426))

1. Use a fresh site
4. Install and activate Gutenberg plugins. (Optional. I've confirmed this is not related to Gutenberg)
5. Go to OBW
6. Choose a Country and enter the Store address.
8. Click on Continue button.
9. Allow tracking on usage modal
10. Navigating back to the "Store Details" tab from the "Industry" tab.
11. Observe that the "Store Details" saves the store address.
12. Change store address
13. Click on the Continue button.
14. Navigate back to the "Store Details" tab from the "Industry" tab.
15. Observe that the "Store Details" saves the store address.

### Update in-app marketplace to display localized strings [#34356](https://github.com/woocommerce/woocommerce/pull/34356) 
1.  Go to `WooCommerce > Extensions`
2. Observe that Extensions are displayed properly.
3. Change the "Site Language" to `Español` on the **Setting**  page
4. Go back to `WooCommerce > Extensions`
5. Observe that Extensions are displayed in Spanish

![Screen Shot 2022-08-17 at 14 41 19](https://user-images.githubusercontent.com/4344253/185051984-2c6d8e4a-76a3-48e6-8a3d-217d762e7402.png)

###  Update "Refund Returns" note to display localized strings [#34352](https://github.com/woocommerce/woocommerce/pull/34352)

1. Use a fresh site
2. Go to `WooCommerce > Home`
3. Skip OBW
4. Observe that `Setup a Refund and Returns Policy page to boost your store's credibility.` note is displayed
5. Change the "Site Language" to `Español` on the **Setting**  page
6. Go to `Dashboard > Updates`
7. Scroll to page bottom and make sure "Translations (Traducciones)" are all up to updated 
8. Go to `WooCommerce > Home`
9. Observe that `Connect to WooCommerce.com` note is translated to `Configura una página de política de devoluciones y reembolsos para aumentar la credibilidad de tu tienda.`.

### Fix: Smart shipping defaults bug [#34351](https://github.com/woocommerce/woocommerce/pull/34351)

1. Start with a fresh install.
2. Do not initiate OBW yet.
3. Go to `WooCommerce -> Settings -> Shiping` and create a shipping zone.
4. Complete OBW and choose a country not that is not one of the US, CA, AU, or GB.
5. Navigate to `WooCommerce -> Home`
6. Navigate to `WooCommerce -> Settings -> Shiping` and confirm no extra shipping zone exist. 
7. Confirm `woocommerce_admin_created_default_shipping_zones` option has been created.

###  Add WC Payments welcome page experiment [#34251](https://github.com/woocommerce/woocommerce/pull/34251)

#### Setup
Perform the following steps to start meeting all the requirements and have the new Payments menu visible:
- `woocommerce_admin_install_timestamp` should be at least `now-90days in seconds`, using `1` works.
- **WooCommerce → Settings → Country** must be `US`.
- **WooCommerce → Settings → Advanced → WooCommerce.com** `Enable tracking` and `Show suggestions` must be checked.
- Use [experiment](20748-explat-experiment) bookmarklet to manually set `treatment` mode.

#### Requirements
Toggle the following steps to confirm that every condition is working and show/hide the Payment menu:
- Install WCPay.
- Connect to a WCPay account. _You'll need to clear `wcpay_account_data` option to meet the condition again_.
- Update `woocommerce_admin_install_timestamp` to today date.
- Choose another WC country.
- Uncheck `Show suggestions`.
- Filter `woocommerce_allow_marketplace_suggestions` to return `false`.
- Set `wc_calypso_bridge_payments_dismissed` option to `yes`.
- Set experiment to `control`.

#### Promotion
- Accept the promotion.
- Complete the onboarding process.
- The promotion should be applied, you can check it in **Payments → Overview**.

#### Tracks
- Click on `No thanks`
- Click on `Just remove WooCommerce Payments`
- Do it again but check any option and click on `Remove and send feedback`
- Check Tracks Live View and confirm the events are properly registered [with their props](https://github.com/woocommerce/woocommerce/blob/e0f6e357bfdcecb25e08f2ab47385687a40d55f8/plugins/woocommerce-admin/client/payments-welcome/exit-survey-modal.tsx#L44-L70).

#### Design
It should match the following screenshot.
<img width="50%" alt="Screenshot 2022-08-12 at 11 58 29" src="https://user-images.githubusercontent.com/7670276/184331597-9ffb2951-3b92-4b94-83de-6055a438166c.png">

###  Deploy payments banner in settings page [#34326](https://github.com/woocommerce/woocommerce/pull/34326#top)

1. Set up a new store in WCPay-available countries such as US
2. Open developer console and run `localStorage.setItem( 'debug', 'wc-admin:*' );` to set debug for tracks
3. Make sure "Preserve log" option is checked in developer console
4. Install WCPay plugin
5. Go to WooCommerce > Settings > Payment
6. Observe the payments banner is displayed
7. Click on "Get started"
8. Make sure it attempts to connect
9. Observe `wcadmin_settings_payments_banner_connect_click` track is called

###  Remove WCPay Subscriptions offer page experiment code [#34317](https://github.com/woocommerce/woocommerce/pull/34317)

1. Ensure your store is eligible to view the WC → Subscriptions experiment page. (see collapsed content for instructions)
    <details>
    <summary>See instructions here</summary>
    1. **Plugin eligibility**: Ensure the following plugins are not installed at all: 
        - WooCommerce Subscriptions
        - WooCommerce Payments
        - Sumo Subscriptions
        - Yith Subscriptions
        - Subscriptio
        - Subscriptions For WooCommerce
    3. **Store tracking eligibility:** Your store allows tracking.
        - This checkbox should be checked: **WooCommerce → Settings → Advanced → WooCommerce.com → Enable tracking**.
    3. **Store location eligibility:** For the menu item to be displayed your store needs to based in the US. 
        - Go to **WooCommerce > Settings** and make sure your store is set to a US based address. 
    3. **Store age criteria:** To view the subscription menu item your store will need to have been active for more than 6 months - we're testing this experiment on established stores. If your store doesn't meet this criteria, you can use the following code snippet: 
        - `update_option( 'woocommerce_admin_install_timestamp', strtotime( '-6 month' ) );`
        - **_or_** change the `woocommerce_admin_install_timestamp` option to `1620866357` (timestamp from ~1 year ago) via the `/wp-admin/options.php` page.
    5. **Paid order criteria:** Only stores with at least 1 order in the last 30 days are eligible. If your store doesn't have an order in the last 30 days. Either: 
        1. Set any existing pending or failed order to processing or completed 
        3. If you don't have any order at all, you can just manually create one in **WooCommerce > Orders > Add new** and set it to processing or completed status
        4. ⚠️ **Note:** this order sale query is cached and so you may need to delete the `'woocommerce-wcpay-subscriptions_recent_sales_eligibility'` transient if this criteria failed previously.
    </details>

2. Verify that the **WooCommerce > Subscriptions (new)** menu item and page is no longer be visible.
    <p align="center">
    <img width="322" alt="Screen Shot 2022-05-11 at 2 34 56 pm" src="https://user-images.githubusercontent.com/8490476/167772790-ef299bac-7d6b-4245-a640-5022c8c23e35.png">
    </p>

###  Add Facebook Extension to Onboarding [#34303](https://github.com/woocommerce/woocommerce/pull/34303)

#### With a new site,

1. Skip the Onboarding Wizard.
2. Disable "Display suggestions within WooCommerce " in Settings > Advanced > WooCommerce.com.
3. Navigate to the Free Features section in the Onboarding Wizard.
4. See that Facebook is listed.
5. Select Facebook and complete the Onboarding Wizard.
6. On the WordPress Plugins page, confirm that Facebook for WooCommerce plugin is installed.

#### Marketing Task

1.  On the WordPress Plugins page, delete "Facebook for WooCommerce" plugin if it exists.
2. On WooCommerce Home, click the Marketing Task (Get more sales).
3. See that Facebook for WooCommerce is listed.
4. Click "Get Started" button on Facebook for WooCommerce.
5. Wait for Install.
6. See that Facebook move to "Installed marketing extensions"  
7. Click "Manage" button.
8. See that Facebook for WooCommerce manage page loads.

###  Fix review shipping option task title [#34294](https://github.com/woocommerce/woocommerce/pull/34294)

1. Start with a fresh install
2. Start OBW and choose United States as store country and fill out the "Address" field
3. Choose "Physical products"
4. Complete the OBW without installing anything from the Business Details tab.
5. Go to WooCommerce > Home
6. Observe that the shipping task appear with the title `Review shipping options` under "Things to do next"

###  Enhance/34244 update data source poller for i18n [#34247](https://github.com/woocommerce/woocommerce/pull/34247)

1. Use a fresh site
2. Go to OBW
3. Select a country where WCPay is not supported such as `Afghanistan`
4. Uncheck `Add recommended business features to my site`  in the Business details / free features step and finish the steps.
6. Go to the Setting page
7. Change site language to `Español`
8. Go to `Escritorio > Actualizaciones` (Dashboard > Updates)
9. Click on the Update Translations (`Traducciones`) button to download WooCommerce translation files.
10. Go to WooCommerce > Home
11. Click on `Configurar pagos` (payment) task 
12. Observe plugin descriptions are translated.
13. Go back to WooCommerce > Home
14. Click on `Consigue más ventas` (marketing) task
15. Observe plugin descriptions are translated.
16. Go to OBW > Business details / free features (http://localhost:8888/wp-admin/admin.php?page=wc-admin&path=%2Fsetup-wizard&step=business-details)
17. Click on `Detalles del negocio` tab
18. Expand the `Añade características de negocios recomendadas para mi sitio`
19. Observe plugin descriptions are translated.
20. Go to `Usuarios > Perfil` (User > Profile)
21. Change `Idioma` back to English
22. Repeat 10~19 and confirm that all texts are in English

![Screen Shot 2022-08-10 at 12 37 10](https://user-images.githubusercontent.com/4344253/183816934-006334b7-42f2-4741-9add-85f8ca193dfa.png)
![Screen Shot 2022-08-10 at 12 36 57](https://user-images.githubusercontent.com/4344253/183816942-3b7dad6a-ecd8-4c1c-b7d5-0b548430d4c0.png)
![Screen Shot 2022-08-10 at 12 36 47](https://user-images.githubusercontent.com/4344253/183816952-7cc7ff62-f799-44ea-8b60-028e747e4212.png)


###  Keep the user in the marketing task after installing an extension [#34241](https://github.com/woocommerce/woocommerce/pull/34241)

1. Go to `WooCommerce > Home`
2. Go to "Add sales channels" task
3. Click on either one of the "Get Started" buttons under `Recommended marketing extensions` section.
4. Observe that after the plugin is installed, you're not redirected to other pages.


###  Add product name and checkboxes for Product details [#34214](https://github.com/woocommerce/woocommerce/pull/34214)

1. Enable the new-product-management-experience feature flag by using the WCA Test Helper (Tools > WCA Test Helper > Features) and refresh the page.
1. Enable track logging by running this in your console: localStorage.setItem( 'debug', 'wc-admin:*' );
1. Navigate to Products > Add New (MVP)
2. Verify that the texts look correct.
3. Verify that the help button (next to the checkbox text) and dialog work as expected. It should open on hover and track the event `wcadmin_add_product_learn_more` after pressing `Learn more`.
4. Verify that the event `wcadmin_woocommerce-add-product__checkbox-featured` is recorded after toggling the checkbox.
5. Verify that the input and checkbox values are being saved correctly.
    ![screenshot-clean local-2022 08 11-08_30_17](https://user-images.githubusercontent.com/1314156/184124234-952c8603-aba5-40b3-b241-c80fad99d3e4.png)

###  Add product form buttons and specific product edit page [#34211](https://github.com/woocommerce/woocommerce/pull/34211)

1. Enable the `new-product-management-experience` feature flag by using the WCA Test Helper (Tools > WCA Test Helper > Features) and refresh the page.
2. Enable track logging by running this in your console: `localStorage.setItem( 'debug', 'wc-admin:*' );`
3. Navigate to **Products > Add New (MVP)** and type something in the name field
4. Click **Save draft** and a `wcadmin_product_edit` track should fire with some of the product details ( if a brand new product then these product details will be `undefined`).
5. Notice how a notice popped up with **Product successfully created** and the `path` in the url also changed to the new product id.
6. Edit the name again and click **Save draft** again, it should trigger a track again, this time with the product details defined.
7. Click **Preview** it should open a new tab with the product preview and the original tab should output a `wcadmin_product_preview_changes` track.
8. Click **Publish**, which should output a `wcadmin_product_update` track and also show a notice again **Product published.** with a **View in store** link that should open a new tab with a preview and also trigger the `wcadmin_product_preview_changes` track.
After publish the **Publish** button should also change to **Update**, the **Save draft** button should switch to **Switch to draft**
9. Click the dropdown beside the Update/Publish button and it should contain 3 options. Try each, they each should output their own tracks: `wcadmin_product_publish_and_copy`, `wcadmin_product_copy`, and `wcadmin_product_delete`
The two copy actions should create a new product with the `- Copy` tagged on to the name and redirected to it's edit screen (in draft).
10. When on an edit screen of a product click **Add New (MVP)** again, it should reset the form to pristine conditions again.

    https://user-images.githubusercontent.com/2240960/183488212-4146ab6e-4f0f-4d8a-bc72-9cffe68d86d1.mp4

###  Update "Add store details" task complete logic [#34206](https://github.com/woocommerce/woocommerce/pull/34206)

**Completes the task via onboarding wizard**

1. Use a fresh site
2. Go to OBW
3. Fills out all fields in step 1
4. Complete the onboarding wizard
5. Observe that  "Add store details" task is marked as completed

**Completes the task by filling out address fields on the setting page**

1. Use a fresh site
2. Go to OBW
3. Skips the onboarding wizard
4. Observe that "Add store details" task is not closed
5. Click the "Add store details" task
6. Fill out the **city, country, address1, and post code**
7. Go back to `WooCommerce > Home`
8. Observe that the "Add store details" task is marked as completed

###  Clear post cache after updating menu order for products. [#34195](https://github.com/woocommerce/woocommerce/pull/34195)

1. Create/publish some products and assign a category to them
2. Head over to **WooCommerce > Categories**, click on the number next to the category
3. Once you are on the category products dashboard, click on the **Sorting** link at the top
4. Drag products to reorder them
5. Refresh the page and notice the changes are saved.
    https://user-images.githubusercontent.com/3696121/131747478-a50fe0aa-e117-48a6-a34e-5fe5fc267090.mp4

#### Demo

Here's how things work **without** the fix (note how after reordering the products I click on **Sorting** to refresh the page, and the order reverts to how it was at the start of the video):

https://user-images.githubusercontent.com/3594411/182959163-804ac77a-7401-49cd-8bbb-f7cac2835b54.mov

And here is how things work **with** the fix. This time, on refreshing, the new order persists:

https://user-images.githubusercontent.com/3594411/182959179-79f2fe79-727e-46a4-8a34-a6f90a6d2867.mov

###  Fix set default homescreen layout after setup task completion or dismissal [#34191](https://github.com/woocommerce/woocommerce/pull/34191)

**Test completion**
1. Set up a new store
2. Complete setup tasklist tasks
3. Refresh on WooCommerce > Home
4. Observe the homescreen layout is set to two columns
    <img width="1097" alt="image" src="https://user-images.githubusercontent.com/3747241/182855413-e8f61712-3188-4d72-bc6a-6842f8fe466a.png">

**Test dismissal**
1. Set up a new store
2. Hide setup tasklist
3. Refresh on WooCommerce > Home
4. Observe the homescreen layout is set to two columns
    <img width="1086" alt="image" src="https://user-images.githubusercontent.com/3747241/182858147-6198f4d8-cb45-4910-9778-63884db9be5b.png">

###  Update/34063 store location skip btn [#34176](https://github.com/woocommerce/woocommerce/pull/34176)

Make sure `woocommerce_allow_tracking` option is set to `no`

1. Start with a fresh site.
2. Start OBW
3. You should see `Skip` button at the bottom of each step. 
4. Click exclamation mark. A popover should appear with text `manual setup is only recommended for experienced WooCommerce users or developers.`
5. Click `Skip` button. UsageModal should show up.
6. Click "No Thanks`
7. Confirm `woocommerce_allow_tracking` is still `no`
8. Go back to the OBW
9. Click `Skip` button again.
10. Click `Yes, count me in` button.
11. You should be redirected to `WooCommerce -> Home`
12. Confirm `woocommerce_allow_tracking` is now `yes`

**Testing tracks**

Set `woocommerce_allow_tracking` to `no`

1. Go back to OBW again
2. Open browser inspector and enable tracks debug.
3. Click `Skip` button on each page and click `Yes, count me in`
4. Confirm the track event is recorded.


#### Screenshots

**UsageModal**:
![Screen Shot 2022-08-04 at 11 54 25 AM](https://user-images.githubusercontent.com/4723145/182931206-a3953b32-deae-4f48-8c74-bd53a2b8a431.jpg)


###  Update store location profiler [#34153](https://github.com/woocommerce/woocommerce/pull/34153)

1. Use a fresh site
2. Go to OBW
3. Observe that the subheading should be `"Tell us where you run your business to help us configure currency, shipping, taxes, and more in a fully automated way."` **without a tooltip.**
4. And the fields should appear in the order of `Country / Region, Address, Post / Zip Code, City, Email Address`.
5. And the Country/Region is a mandatory field marked with an asterisk
6. And the "Continue" button should appear below the fields. But is disabled unless the mandatory field (Country / Region) is completed.
7. Completes the mandatory field (Country / Region)
8. Observe that the "Continue" button is enabled. 

###  add: store location settings tour [#34137](https://github.com/woocommerce/woocommerce/pull/34137)

1. Start with a fresh install of WooCommerce, optionally complete OBW or not (not a condition to have completed it)
2. Go to the task list and click on "You added store details" or "Add store details" in the tasklist (it might be struck through)
3. You should be redirected to the WooCommerce settings page, on the general tab and have a spotlight on the store location fields.
4. Subsequent visits should not show the spotlight


###  Add/42 new product page [#34115](https://github.com/woocommerce/woocommerce/pull/34115)

1. Turn on the feature flag by using the plugin [woocommerce-admin-test-helper](https://github.com/woocommerce/woocommerce-admin-test-helper) (link [here](https://github.com/woocommerce/woocommerce-admin-test-helper/releases/download/v0.7.6/woocommerce-admin-test-helper.zip)). You will see the option `new-product-management-experience` under `Tools > WCA Test Helper > Features`.
2. Refresh the page.
3. Verify that a blank page is shown with the title `Add product` after pressing the button `Products > Add New (MVP)`.
4. Verify that the event `view_new_product_management_experience` is being recorded when viewing the `Add product` page.
5. Verify that it works as expected using the new navigation too.

###  Add/33 two column product page layout [#34113](https://github.com/woocommerce/woocommerce/pull/34113)

1. Enable the `new-product-management-experience` feature flag by using the WCA Test Helper (Tools > WCA Test Helper > Features)
2. Refresh the page and go to **Products > Add New (MVP)** and check if the layout matches that of the new design 5sAIeTRd9Yp7nSCT33BAWz-fi-5311%3A202025, fields don't need to match yet as those would be added in the future.
Also note that some of the `onChange` functions are empty callbacks, this is because the Form component isn't hooked up yet, this relies on https://github.com/woocommerce/woocommerce/pull/34082

<img width="425" alt="Screen Shot 2022-07-28 at 4 42 41 PM" src="https://user-images.githubusercontent.com/2240960/181623868-9185f641-4311-43d4-a9a1-a4e155b3dee7.png">

<img width="1127" alt="Screen Shot 2022-07-28 at 4 33 17 PM" src="https://user-images.githubusercontent.com/2240960/181623927-3f7a3b4d-d9da-4e0d-ac98-5f5afcc04af0.png">


###  Use the default payment suggestions when woocommerce_show_marketplace_suggestions is set to no [#34083](https://github.com/woocommerce/woocommerce/pull/34083)

1. Start with a fresh install and complete OBW without installing any plugins in the business step.
2. Set `woocommerce_show_marketplace_suggestions` option to `no`
3. Go to `WooCommerce -> Home` and choose `Set up payments` task.
4. Confirm the suggestions are rendered as expected

###  Fix fatal error when bulk editing sale price to empty value in PHP 8 [#34053](https://github.com/woocommerce/woocommerce/pull/34053)

1. Create two products with a price as follows:
![image](https://user-images.githubusercontent.com/30685349/154960905-75c37341-b590-4961-af99-de5026faeb46.png)
2. Try to use bulk edit and LEAVE `ENTER SALE PRICE` FIELD **EMPTY** _( do not type anything there )_
![image](https://user-images.githubusercontent.com/30685349/154961423-a01561a5-149e-4f2a-87fe-5858767c1b46.png)
3. And now try to update
![image](https://user-images.githubusercontent.com/30685349/154961506-cc7922fd-469d-4e68-a946-d1dac9c83233.png)
4. You should not see this error: `PHP Fatal error:  Uncaught TypeError: Unsupported operand types: string - string in /xxxx/xxxx/xxxx/wp-content/plugins/woocommerce/includes/admin/class-wc-admin-post-types.php:968`

###  Fix Tracks event in Review Shipping task [#34045](https://github.com/woocommerce/woocommerce/pull/34045)

With a new store,

1. Select United States as a country.
2. Continue through the onboarding wizard without installing free business features.
3. On the "Things to do next" task list, choose "Review Shipping Options".
4. Complete the spotlight tour on the settings page.. 
5. Navigate to WooCommerce > Home
6. See that the "Review Shipping Options" task is completed.7. 
7. Navigate to WooCommercer > Status > Logs
8. Choose the Tracks log for the current date.    
9. Confirm the Tracks event is in the log:

```
2022-07-27T13:47:15+00:00 DEBUG wcadmin_extended_tasklist_task_completed
2022-07-27T13:47:15+00:00 DEBUG   - task_name: review-shipping
```

###  Update inbox notes to display localized strings when locale changed [#34038](https://github.com/woocommerce/woocommerce/pull/34038)

**Test admin notes**

1. Use a fresh site
2. Go to `WooCommerce > Home`
3. Skip OBW
4. Observe that `Connect to WooCommerce.com` note is displayed
5. Change the "Site Language" to `Español` on the **Setting**  page
6. Go to `Dashboard > Updates`
7. Scroll to page bottom and make sure "Translations (Traducciones)" are all up to updated 
8. Go to `WooCommerce > Home`
9. Observe that `Connect to WooCommerce.com` note is translated to `Conectar con WooCommerce.com`.

**Test remote inbox notes** 

1. Use a fresh site
2. Install and activate [WP File Manager](https://wordpress.org/plugins/wp-file-manager/) plugin.
1. In WP Admin, navigate to the WP File Manager page (/wp-admin/admin.php?page=wp_file_manager)
1. Using WP File Manager, navigate to `public/wp-content/plugins/woocommerce/src/Admin/RemoteInboxNotifications`
1. Right-click on the `DataSourcePoller.php` file and select `Code Editor`.
1. Look for this [line](https://github.com/woocommerce/woocommerce/blob/d8dd9853b60d6bd0c1eb0fe5426c56698bbec07b/plugins/woocommerce/src/Admin/RemoteInboxNotifications/DataSourcePoller.php#L18) (you should see a URL) and replace it with https://gist.githubusercontent.com/chihsuan/e2aff67165428d2fd749b68cb7c75e74/raw/50a5adf7250240c6e667966b098d0001ef6c8faa/test_remote_inbox_specs
1. Save the change.
4. Delete `_transient_woocommerce_admin_remote_inbox_notifications_specs` if it exists
5. Go to WooCommerce > Home
6. Skip OBW
7. Observer that `We want to know what matters most to you` note is displayed.
8. Change the "Site Language" to `Español` on the **Setting**  page
9. Go to `WooCommerce > Home`
10. Observer that `We want to know what matters most to you` note  is translated to `Queremos saber qué es lo que más te importa`.


###  Hide the customizer when the active theme is a FSE theme [#34022](https://github.com/woocommerce/woocommerce/pull/34022)

1. Enable `WooCommerce`.
2. Enable the `Storefront` theme.
3. Check that the `Customize` button appears on the `Appearance` menu and on the menu bar.
4. Enable a block theme (i.e. `Twentytwentytwo`).
5. Check that the `Customize` button does not show up on the `Appearance` menu or on the menu bar.

###  Make sure get_current_screen() is available [#33990](https://github.com/woocommerce/woocommerce/pull/33990)

1. Start with a fresh install and finish OBW as usual.
2. Add a new page with `All Products` block.
3. Open an Incognito window and access the page
4. The page should render without an error.

###  Fix free features is still rendered when no recommendation [#33923](https://github.com/woocommerce/woocommerce/pull/33923)

1. Start with a fresh install
2. Start OBW and use the following selections and click Continue

- Store Details.country/region: Afghanistan
- Industry: Food and drink
- Product Types: Physical products
- Business Details[how many products do you plan to display]: 1-10
- Business Details[currently selling else where?]: Yes, on another platform
- Business Details[How many employees do you have]: <10
- Business Details[What's your current annual revenue?]: Up to 3.000
- Business Details[Which platform is the store using?] BigCommerce

3. On the `Free features` tab, make a note of the plugins. You should see `MailPoet` and `Google Listings and Ads` only (when Jetpack is already installed).
4. Open a new tab and install and active the plugins listed on `Free features` manually.
5. Refresh `Free features` tab
6. Observe that the FreeFeatures tab is **not** rendered.

![Screen Shot 2022-07-15 at 12 28 48](https://user-images.githubusercontent.com/4344253/179153343-7aca85f6-ff20-4351-a92a-fd647eafc244.png)

###  Fix task list overlaps with the Ellipsis menu [#33882](https://github.com/woocommerce/woocommerce/pull/33882)

1. Use a fresh site
2. Complete all task
3. Click on Ellipsis menu and select "Show the setup task list again"
 
![Screen Shot 2022-07-14 at 11 34 32](https://user-images.githubusercontent.com/4344253/178895487-d793dfae-0940-4067-8602-e827f7c8ed7c.png)

Before:

![Screen Shot 2022-07-14 at 11 58 04](https://user-images.githubusercontent.com/4344253/178895339-837700ea-5ef0-4b90-97a4-40d08a75af89.png)

After:

![Screen Shot 2022-07-14 at 12 03 52](https://user-images.githubusercontent.com/4344253/178896019-82cc2ae0-ce6d-4ca4-a198-281419088ce4.png)

###  JQuery FlexSlider: Fix innerHeight computation [#33847](https://github.com/woocommerce/woocommerce/pull/33847)

1. Install Storefront.
2. Create a Product and add multiple images to the product.
3. Go to the Product Page.
4. Open the device simulation.
5. Set iPhone 12 Pro and rotate the device orientation.
6. Be sure that the first image of the product, is rendered correctly, and if you click on the page, no element changes height.

I suggest checking the attached video to understand the problem.

https://user-images.githubusercontent.com/4463174/178713007-f8938511-54d0-444a-a385-365e88b67a06.mp4

###  Fix inconsistent order total on checkout vs manual order page [#33812](https://github.com/woocommerce/woocommerce/pull/33812)

1. Create a percentage based coupon with 10% off.
    <img width="1192" alt="Screen Shot 2022-02-23 at 10 47 33 PM" src="https://user-images.githubusercontent.com/17757960/155371887-10c7eae6-930e-43ec-b7a8-22a584c36249.png">
2. Create a standard tax rate
    <img width="1020" alt="Screen Shot 2022-02-23 at 10 46 18 PM" src="https://user-images.githubusercontent.com/17757960/155371768-ecc3daa9-4c10-41c3-90fa-dd1aa33f456c.png">
3. Apply the following tax settings
    <img width="648" alt="Screen Shot 2022-02-23 at 10 56 25 PM" src="https://user-images.githubusercontent.com/17757960/155373387-24d4c8f6-958d-4a84-a857-5a25caaa05a6.png">
4. Create a simple product with regular price $120. Save the product.
1. Add this product to the cart
2. Apply the **10off** coupon
3. Go to Checkout page and observe the order total to be **$108.00**

Create an order in WP Admin:

1. Create a manual order. Add the same product that was added to the cart.
2. Apply the coupon **10off**
3. Click recalculate.
4. You should see the total to be $108.00. Without the fix, the total would be $110.00.
5. Remove the product.
6. Now repeat steps 1 and 2 but swap 3 & 4.
7. Observe the Order total to be $108.00

###  Added the border bottom of the modal's header [#33807](https://github.com/woocommerce/woocommerce/pull/33807)

1. Use a fresh site
2. Go to OBW
3. Fill out store details
4. Click "Continue"
5. Observer that the `Build a better WooCommerce` modal's header contains a bottom border 

![Screen Shot 2022-07-15 at 14 34 22](https://user-images.githubusercontent.com/4344253/179165436-9214d70c-d31c-4359-a712-e4afd14be318.png)


### Fix/33253 fix order number in notice [#33802](https://github.com/woocommerce/woocommerce/pull/33802)

1. Setup a WooCommerce store with one product
2. Navigate to `/wp-admin/edit.php?post_type=shop_order&paged=1&bulk_action=marked_completed&changed=9999`
4. Check the notice message. The order count will reflect correctly in the notice:
    <img width="1675" alt="33253-order-count-fix" src="https://user-images.githubusercontent.com/64858136/178210432-86fb296c-b44a-4db0-86e7-a44a50e7cd4e.png">

###  Product creation experience: add more context about product data [#33755](https://github.com/woocommerce/woocommerce/pull/33755)

1. Go to `Products` > `Add New`.
3. Verify an interrogation sign (`?`) icon is visible next to the product type selector, in the `Product data` area.
4. Verify that the text in the tooltip looks correct.

| Product type | Text |
| --------- | -------- |
| `simple` | Simple – covers the vast majority of any products you may sell. Simple products are shipped and have no options. For example, a book. |
| `grouped` | Grouped – a collection of related products that can be purchased individually and only consist of simple products. For example, a set of six drinking glasses. |
| `external` | External or Affiliate – one that you list and describe on your website but is sold elsewhere. |
| `variable` | Variable – a product with variations, each of which may have a different SKU, price, stock option, etc. For example, a t-shirt available in different colors and/or sizes. |

5. Install [this plugin](https://gist.github.com/octaedro/4230eac7e4395a52767392cc21778bef) (it will include a product type to the selector).
6. Verify that the product type `My product` has been added.
7. Select it and verify the tooltip shows the text `Product types define available product details and attributes, such as downloadable files and variations. They're also used for analytics and inventory management.`
    ![Screen Capture on 2022-07-15 at 13-04-52](https://user-images.githubusercontent.com/1314156/179262851-f1da34c7-653a-48ee-8cc4-27ebad1cc46d.gif)

###  Adding additional instructions around product image upload modal [#33660](https://github.com/woocommerce/woocommerce/pull/33660)

1. Go to WooCommerce -> Products and  Create Product
3. Observe the extra content in the bottom of the product image metabox.
4. Click the new link and ensure it works as expected.
    ![image](https://user-images.githubusercontent.com/444632/179618381-fa3eb2a7-f9d9-40fc-99bb-6d177dc3e85d.png)

###  Fix code standards in orders code, and check payment method name instead of title on get order totals [#30468](https://github.com/woocommerce/woocommerce/pull/30468)

**For the code standards fixes**
1. Open an order in the admin area
2. Verify that all the data in the order dettails box is rendered correctly.
1. Do some changes in the order.
1. Click "Update".
1. Verify that the changes are saved correctly.

**For the change in `get_order_item_totals`:**

1. Install the [WP Mail Logging](https://wordpress.org/plugins/wp-mail-logging/) plugin.
1. Open an order in the admin area.
2. Edit the billing details, change the payment method to "Other", save.
3. In the "Order actions" box, run the "Email invoice/order details to customer" action.
4. Verify using the WP Mail Logging plugin that the email sent **does not** contain a "payment method" row in the order details table (without the fix it will contain "Payment method: other").
