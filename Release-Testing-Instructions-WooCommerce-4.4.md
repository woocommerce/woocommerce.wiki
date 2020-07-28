WooCommerce 4.4 includes: 

- [New Centralized Coupon Management](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.4#new-centralized-coupon-management)
- [Updates to WooCommerce Product Blocks](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.4#updates-to-woocommerce-product-blocks)
- [Notable Bug Fixes](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.4#notable-bug-fixes)

***

## New Centralized Coupon Management

The existing coupon management interface in WooCommerce core is moving to be located within the Marketing Hub. 

### Flow 1 - Coupon Menu 

* Setup a new site with 4.4
* [Ensure coupon management is enabled](https://docs.woocommerce.com/document/coupon-management/) 
* Navigate to **WooCommerce > Coupons** (click the menu item)
* Confirm you are redirected to the new location **WooCommerce > Marketing > Coupons** and that the [admin notice is visible at the top of the page](https://d.pr/i/2u6aeZ ). 
* Click the action button “Remove legacy coupon menu”
* The notice should close, you should be redirected to **WooCommerce > Marketing > Coupons** and legacy menu item **WooCommerce > Coupons** should no longer be available.
* Navigate to any other admin page
* Confirm the notice no longer appears
* Navigate to **WooCommerce > Marketing > Coupons**

### Flow 2 - Add Coupons

* Setup a new site with 4.4
* [Ensure coupon management is enabled](https://docs.woocommerce.com/document/coupon-management/) 
* Navigate to **WooCommerce > Marketing > Coupons**
* [Add a coupon](https://docs.woocommerce.com/document/coupon-management/) 
* Confirm coupon is visible on **WooCommerce > Marketing > Coupons**
* Confirm able to perform coupon management actions like **search, filter, edit, trash**

### Flow 3 -  Disable Coupon Management

* Setup a new site with 4.4
* [Ensure coupon management is enabled](https://docs.woocommerce.com/document/coupon-management/) 
* Confirm **WooCommerce > Marketing > Coupons** is visible
* Now go and [disable coupon management](https://docs.woocommerce.com/document/coupon-management/)
* Confirm **WooCommerce > Marketing > Coupons** is not visible (note it will require a page refresh after saving the option for the menu items to update so you will need to click on another page or refresh - it does the same thing for the coupon menu in the existing location)

### Flow 4 - Recommended Coupon Extensions

* Setup a new site with 4.4
* [Ensure coupon management is enabled](https://docs.woocommerce.com/document/coupon-management/) 
* [Ensure Marketplace Suggestions option is enabled](https://docs.woocommerce.com/document/marketing-hub/#section-4) 
* Navigate to **WooCommerce > Marketing > Coupons**
* [Confirm Recommended Extensions card is visible and populated with recommendations](https://d.pr/i/1XidZh)
* Click on a recommendation to be given the option to purchase
* Confirm back button redirects you back to **WooCommerce > Marketing > Coupons**
* Now go and [disable Marketplace Suggestions](https://docs.woocommerce.com/document/marketing-hub/#section-4)
* Go back to **WooCommerce > Marketing > Coupons** and confirm the Recommended Extensions card is not visible

### Flow 5 - Installed Recommended Extension

* Setup a new site with 4.4
* [Ensure coupon management is enabled](https://docs.woocommerce.com/document/coupon-management/) 
* [Ensure Marketplace Suggestions option is enabled](https://docs.woocommerce.com/document/marketing-hub/#section-4) 
* Navigate to **WooCommerce > Marketing > Coupons**
* [Confirm Recommended Extensions card is visible and populated with recommendations](https://d.pr/i/1XidZh)
* Click on a recommendation and follow process to purchase and install an extension or manually upload one https://wordpress.org/support/article/managing-plugins/#manual-upload-via-wordpress-admin 
* Navigate to WooCommerce > Marketing > Coupons and confirm that the extension is no longer listed as a recommendation.

### Flow 6 - WooCommerce Knowledge Base

* Setup a new site with 4.4
* [Ensure coupon management is enabled](https://docs.woocommerce.com/document/coupon-management/) 
* Navigate to **WooCommerce > Marketing > Coupons**
* Confirm that the “Knowledgebase Articles” card is visible
* Confirm that article can be clicked on and that you are directed to the article on WooCommerce.com

### Flow 7 - Profile Colours Picked up by Marketing Pages

* Setup a new site with 4.4
* [Change your profile color scheme](https://www.siteground.com/tutorials/wordpress/color-scheme/)
* Navigate to **WooCommerce > Marketing** and **WooCommerce > Marketing > Coupons**
* Confirm color schemes are adjusted to accommodate profile color scheme changes

***

## Updates to WooCommerce Product Blocks

These testing instructions are based on the testing instruction published specifically for WooCommerce Products Blocks [2.7.1](https://github.com/woocommerce/woocommerce-gutenberg-products-block/blob/release/2.7/docs/testing/releases/271.md), [2.7.2](https://github.com/woocommerce/woocommerce-gutenberg-products-block/blob/release/2.7/docs/testing/releases/272.md), [2.8.0](https://github.com/woocommerce/woocommerce-gutenberg-products-block/blob/release/2.7/docs/testing/releases/280.md), [2.9.0](https://github.com/woocommerce/woocommerce-gutenberg-products-block/blob/release/2.7/docs/testing/releases/290.md), and [3.0.0](https://github.com/woocommerce/woocommerce-gutenberg-products-block/blob/release/2.7/docs/testing/releases/300.md).


### Product Categories List <!-- heading -->

#### Fix Product Categories List breaking when changing align attribute. <!-- heading -->

- [ ] Add a Product Categories List block to a page.
- [ ] Switch to _Full Width_ align.
- [ ] Verify the block doesn't show an error.
- [ ] If you are using Storefront or another theme with sidebar, make sure the page has the _Full Width_ template.
- [ ] Open the page in the frontend and verify the Product Categories List block is aligned as a full width block.

### Miscellaneous <!-- heading -->

- [ ] Go to Appearance > Customize > WooCommerce > Product images and change the cropping options.
- [ ] Test the Review block (for Review blocs, you might need to change its attributes so it shows the product image instead of the customer image) and verify they show the cropped image.
- [ ] Edit an old All Products block and verify the block didn't invalidate.
- [ ] Edit it and select the Product image inner block. There, toggle the _Image sizing_ attribute.
- [ ] Verify when _Cropped_ is selected, the cropped image is displayed.
- [ ] Repeat the process with the Product block.


### All Products in IE11

-   With IE11, create a page with the All Products block.
-   Verify you can add the block without problems in the editor.
-   Visit the page in the frontend, and verify the block works as expected and no JS errors are shown in the devtools console.

### PHP notices

-   Create a new product. For its type chose 'Variable Product', create one attribute and two variations. Leave both variations price to 0.
-   Create a new page with the All Products, Filter by Price and Filter by Attributes blocks.
-   Save the page and visit it in the frontend.
-   Using the Filter by Attributes block, filter the products by a specific attribute, making sure the Variable Product you created gets visible at some point.
-   Go to the PHP logs of your site and verify there isn't any PHP warning in the logs related to the steps described above.

### Lazy Loading Atomic Components

- Test the All Products block and verify that editing element blocks (the inner blocks that can be added/re-positioned for the rendered grid) on the backend and the behavior of those blocks on the frontend work as expected. The All Products block should work with existing filter blocks as well.
- Verify adding the All Products block to a new page works as expected with no errors.
- Verify loading a pre-existing page with the block from an earlier version of the blocks plugin works as expected.

### Remove Dashicon classes

Testing means ensuring there are no visual regressions in the affected blocks:
1. Attribute Filter: set Query Type: AND, Display Style: Dropdown. Then, select a value and check that the cross icon still shows up correct.
![image](https://user-images.githubusercontent.com/3616980/87140925-8cbe6580-c2a2-11ea-84da-24bd67923d0a.png)

### Unify Chip styles

0. Ideally, set your theme background to something different from white so you can verify inputs are still legible.
1. Create a page with the All Products block and the Filter Products by Attribute (set the attributes to Query Type: OR, Display Style: Dropdown) and Active Filters (Display Style: Chips).
2. Filter Products by Attribute:
  2.1. Try adding new filters.
  2.2. Verify chips have the correct styles.
  2.3. Try removing them with the keyboard (backspace or <kbd>Del</kbd>).
  2.4. Try removing them clicking on the chip name.
3. Active Filters:
  3.1 Verify chips have the correct styles.
4. Catching regressions:
  4.1. Verify there are no regression in the Filter Products by Attribute and the Active Filters blocks with other attribute combinations: verify everything is still working and there are no visual bugs.
  4.2. Verify there are no regressions with the Chips in the Cart: try adding a coupon in the Cart or Checkout blocks and verify it still looks correct.


### Disabled blocks
- Verify you can't add any of these blocks: _Cart_, _Checkout_ and _Single Product_.

***

## Notable Bug Fixes

### 1. Fix the visibility of partially out of stock variable products when using the layered nav widget (#[26260](https://github.com/woocommerce/woocommerce/pull/26260))

1. Go to Settings > Products > Inventory, mark "Hide out of stock items from the catalog".
2. Create an attribute named "Color", with the following terms: Black, Brown, Blue, Green, Pink.
3. Create the following variable products: Big shoes, Medium shoes, Small shoes, Kid shoes. Create variations for all the existing colors on all of them. Assign any regular price to all the variations. (Hint: create one product, then duplicate)
4. Modify the products so the following variations are in stock and the others are out of stock:
* Big: black, brown.
* Medium: blue, brown.
* Small: blue, green.
* Kids: green, pink.
5. Add the "Filter by attribute" widget, filtering by color with OR.
6. Try filtering by one or two colors and verify that the results make sense. For example when filtering by "blue" you should see only "Medium shoes" and "Small shoes" (without the fix you would see all four shoe types). Verify also that the results count that appear at the beginning and the end of the list is correct.
7. Change the widget filtering type to AND and try different combinations again. Verify that selecting pink and black displays the "No products available" message.

#### How to test the counters

With the same setup, verify that the counters display the following, no matter what attributes you select in the widget:

![image](https://user-images.githubusercontent.com/937723/81082993-4b04ed80-8ef4-11ea-8d0d-6e8c5a14d432.png)

Now make sure that nothing is selected, then go and change the widget operator to AND. Reload the products page and verify that the behavior is the same.

#### Testing counters with multiple attributes

1. Create an attribute named "Style" with two terms: Classic, and Sport.
2. Modify all the products so that all of them use the new style for variations, but leave the value for all variations as "Any style".
3. Modify the Big shoes product so that the Black variation is Classic, and create a new variation that is Black Sport (leave both in stock).
4. Modify the Medium shoes product so that the Brown variation is Sport (and still has stock).
5. Add the "Filter by attribute" widget, filtering by style with any logic.
6. Reload the page and verify that the counters now appear like this:

![image](https://user-images.githubusercontent.com/937723/87396534-42dfc300-c5b3-11ea-8bb0-7f040e5c2206.png)

Note how there are two variations listed for Black, since we added a new one to the Big shoes. Also note how the two classic variations and the single sport variation are listed in the style filter.

7. Select "Black" in the color filter and note how the style filter now displays a value of 1 for classic and 1 for sport, since there's one visible variation of each.
8. Unselect all and select "Blue" in the color filter and note how the style filter disappears, since there's no variation that is blue and has a style associated.
9. Unselect all in the color filter and select "Sport" in the style filter, you will see this:

![image](https://user-images.githubusercontent.com/937723/87396197-c1883080-c5b2-11ea-9720-7e86fe4d298f.png)

#### Testing visibility with multiple filters

While testing counters with multiple filters you may have noticed that regardless of what filters you selected in the style filter you were still seeing all the products in the catalog (if you don't filter by color). That's because all of the products have visible variations with "Any style" and thus they always match the style filter.

Modify the "Kid shoes" product so that all the variations have the sport style, then select "Classic" in the style filter while not filtering by color, and you'll see that the product disappears from the catalog.

### 2. Fix stock status saving for variable products on bulk and quick edit (#[26174](https://github.com/woocommerce/woocommerce/pull/26174))

1. Create a variable product with two variations. Set stock status to "Out of stock" for one of them and to "On backorder" for the other.
2. Bulk edit the product, don't change anything and save. Verify that the stock status of the variations hasn't changed (without the fix, both would have changed to "In stock").
3. Bulk edit the product again, se the stock status selector to "In stock" and save. Verify that this time the status of both variations has changed.
4. Change the stock status of both variations to anything but "In stock" again.
5. Quick edit the product. Verify that the preselected value for the stock status selector is now "No change". Leave it that way and save. Verify that the stock status of the variations hasn't changed.

![image](https://user-images.githubusercontent.com/937723/79217826-c58ba180-7e4f-11ea-8196-b7e6b3ec1a87.png)

6. Quick edit the product again. Select "In stock" in the stock status selector. Verify that this time the status of both variations has changed.

### 3. Limit stock changes for order items to status methods for consistency. (#[26642](https://github.com/woocommerce/woocommerce/pull/26642))


1. Start creating a new order in the admin view, and add a product with managed stock.
2. Product stock will only be reduced when order is saved and moved into `on-hold`, `processing`, or `completed` status.

***

