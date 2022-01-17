WooCommerce 6.2 includes:

- [WooCommerce Admin Updates](#woocommerce-admin-updates)
- [WooCommerce Blocks Updates](#woocommerce-blocks-updates)
- [WooCommerce Core Updates](#woocommerce-core-updates)
- [WooCommerce API Updates](#woocommerce-api-updates)

## WooCommerce Admin Updates:

### Inbox - 320 character limit

On a new site, with English language settings:

1. Go to WooCommerce home screen
2. See that all Inbox notes are short in length (aproximately less than 320 characters).

### OBW: Hide the extensions header when no available plugins in the category

1. Go to setup wizard
3. Choose "Johor - Malaysia" as store country
4. Go through all steps until "Business details"
5. Go to "Free features" tab
6. Observe the "GET THE BASICS" header is NOT shown without any plugins

### OBW: Fix free extensions list isn't updated after store location or industry is changed

**Change store Industry**

1. Go to the setup wizard
3. Choose any store location that supports WCPay, such as any state in the US
4. In the Industry step, make sure to not select CBD
5. Proceed through the setup until the Business Details step
6. Go to the "Free features" tab
7. Observe **WooCommerce Payments** is displayed in the suggested extensions
8. Without refreshing, go back to the **Industry** step
9. Select **CBD industry** and click on continue until Business Details step again
10. In the extension list, observe that WooCommerce Payments is **NOT** displayed.

**Change store country**

10. Repeat steps 2~6
12. Without refreshing, go back to the **Store Details** step
13. Choose any store location that **doesn't** supports WCPay, such as Malaysia (MY)
14. Go to Business Details step again
15. In the extension list, observe that WooCommerce Payments is **NOT** displayed.

### Fix PHP Warning on 'Add new product' page

1. Go to **WooCommerce** > **Home**.
3. Press **Add my products** in the task list.
4. Press **Add manually**.
5. No PHP warning should be visible.

## WooCommerce Blocks Updates:

### Blocks 6.7.0
- [Testing instructions](https://github.com/woocommerce/woocommerce-gutenberg-products-block/blob/trunk/docs/testing/releases/670.md#feature-plugin-and-package-inclusion-in-woocommerce)

## WooCommerce Core Updates:

###  Add an admin notice about the upcoming change in PHP requirements [#31557](https://github.com/woocommerce/woocommerce/pull/31557)
1. Create a WooCommerce test site with PHP version lower than 7.2.
1. Navigate to any admin page, e.g. Orders.
1. Verify that this notice IS SHOWN:
   ![image](https://user-images.githubusercontent.com/937723/148522801-70055bac-9800-4dc5-b8cc-9682f27b8472.png)
1. Create a WooCommerce test site with PHP version equal to 7.2.
1. Navigate to any admin page, e.g. Orders.
1. Verify that the notice in Step 3 IS NOT SHOWN.
1. Create a WooCommerce test site with PHP version higher than 7.2.
1. Navigate to any admin page, e.g. Orders.
1. Verify that the notice in Step 3 IS NOT SHOWN.


###  Fix PhotoSwipe lightbox "close" triggering elements covered by it on mobile [#31591](https://github.com/woocommerce/woocommerce/pull/31591)
1. Use Storefront or other theme that displays a menu toggle on narrow viewports
1. Use a mobile device or simulator to open a single product page
1. Open the photoswipe lightbox
1. Ensure that the close button overlaps with the menu toggle (you might need to force some CSS margins to accomplish)
1. Verify that tapping close does not trigger the menu toggle


## WooCommerce API Updates:

### Add status field in the Coupons API

1. Add a new coupon in wp-admin → Coupons → Add New.
2. Publish the coupon (since only published coupons will be available in the API response).
3. In the API, run `GET /wp-json/wc/v3/coupons`.
4. Confirm that the `status` field is available in the API response.
