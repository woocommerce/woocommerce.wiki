WooCommerce 4.4 includes: 

- [New Centralized Coupon Management](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.4#new-centralized-coupon-management)
- [Updates to WooCommerce Product Blocks](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.4#updates-to-woocommerce-product-blocks)
- [Notable Bug Fixes](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.4#notable-bug-fixes)

***

## New Centralized Coupon Management

The existing coupon management interface in WooCommerce core is moving to be located within the Marketing Hub. 

### Flow 1 - Coupon Menu 

* Setup a new site with 4.x
* [Ensure coupon management is enabled](https://docs.woocommerce.com/document/coupon-management/) 
* Navigate to **WooCommerce > Coupons** (click the menu item)
* Confirm you are redirected to the new location **WooCommerce > Marketing > Coupons** and that the [admin notice is visible at the top of the page](https://d.pr/i/2u6aeZ ). 
* Click the action button “Remove legacy coupon menu”
* The notice should close, you should be redirected to **WooCommerce > Marketing > Coupons** and legacy menu item **WooCommerce > Coupons** should no longer be available.
* Navigate to any other admin page
* Confirm the notice no longer appears
* Navigate to **WooCommerce > Marketing > Coupons**

### Flow 2 - Add Coupons

* Setup a new site with 4.x
* [Ensure coupon management is enabled](https://docs.woocommerce.com/document/coupon-management/) 
* Navigate to **WooCommerce > Marketing > Coupons**
* [Add a coupon](https://docs.woocommerce.com/document/coupon-management/) 
* Confirm coupon is visible on **WooCommerce > Marketing > Coupons**
* Confirm able to perform coupon management actions like **search, filter, edit, trash**

### Flow 3 -  Disable Coupon Management

* Setup a new site with 4.x
* [Ensure coupon management is enabled](https://docs.woocommerce.com/document/coupon-management/) 
* Confirm **WooCommerce > Marketing > Coupons** is visible
* Now go and [disable coupon management](https://docs.woocommerce.com/document/coupon-management/)
* Confirm **WooCommerce > Marketing > Coupons** is not visible (note it will require a page refresh after saving the option for the menu items to update so you will need to click on another page or refresh - it does the same thing for the coupon menu in the existing location)

### Flow 4 - Recommended Coupon Extensions

**Recommended extensions icons are currently a default grey icon - we can update remotely.**

* Setup a new site with 4.x
* [Ensure coupon management is enabled](https://docs.woocommerce.com/document/coupon-management/) 
* [Ensure Marketplace Suggestions option is enabled](https://docs.woocommerce.com/document/marketing-hub/#section-4) 
* Navigate to **WooCommerce > Marketing > Coupons**
* [Confirm Recommended Extensions card is visible and populated with recommendations](https://d.pr/i/1XidZh)
* Click on a recommendation to be given the option to purchase
* Confirm back button redirects you back to **WooCommerce > Marketing > Coupons**
* Now go and [disable Marketplace Suggestions](https://docs.woocommerce.com/document/marketing-hub/#section-4)
* Go back to **WooCommerce > Marketing > Coupons** and confirm the Recommended Extensions card is not visible

### Flow 5 - Installed Recommended Extension

* Setup a new site with 4.x
* [Ensure coupon management is enabled](https://docs.woocommerce.com/document/coupon-management/) 
* [Ensure Marketplace Suggestions option is enabled](https://docs.woocommerce.com/document/marketing-hub/#section-4) 
* Navigate to **WooCommerce > Marketing > Coupons**
* [Confirm Recommended Extensions card is visible and populated with recommendations](https://d.pr/i/1XidZh)
* Click on a recommendation and follow process to purchase and install an extension or manually upload one https://wordpress.org/support/article/managing-plugins/#manual-upload-via-wordpress-admin 
* Navigate to WooCommerce > Marketing > Coupons and confirm that the extension is no longer listed as a recommendation.

### Flow 6 - WooCommerce Knowledge Base

**Currently on 3 Coupon related posts.**

* Setup a new site with 4.x
* [Ensure coupon management is enabled](https://docs.woocommerce.com/document/coupon-management/) 
* Navigate to **WooCommerce > Marketing > Coupons**
* Confirm that the “Knowledgebase Articles” card is visible
* Confirm that article can be clicked on and that you are directed to the article on WooCommerce.com

### Flow 7 - Profile Colours Picked up by Marketing Pages

* Setup a new site with 4.x
* [Change your profile color scheme](https://www.siteground.com/tutorials/wordpress/color-scheme/)
* Navigate to **WooCommerce > Marketing** and **WooCommerce > Marketing > Coupons**
* Confirm color schemes are adjusted to accommodate profile color scheme changes

***

## Updates to WooCommerce Product Blocks

***

## Notable Bug Fixes

***

