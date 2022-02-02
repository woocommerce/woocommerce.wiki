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

### Fix setup wizard free features checkbox re-check itself

1. Go to Business Features tab in Setup Wizard
2. Deselect all extensions and reselect only 1
1. Click continue
1. Observe the other extensions are NOT re-selected before it navigates to the next screen

###  [Update store setup widget to use task list API #31755](https://github.com/woocommerce/woocommerce/pull/31755)

#### Testing capabilities

1. Start with a fresh site with an unfinished task list
2. Go to the WordPress Dashboard page
3. Note as an admin that you can see the `WooCommerce Setup` widget
4. Create a user role that should not be able to manage WooCommerce but can view the dashboard (e.g., Author)
5. Log in with that user and navigate to the dashboard.
6. Note that the `WooCommerce Setup` widget is not visible

#### Testing tasks

1. Navigate to the WordPress dashboard
2. Note that the correct number of tasks are shown (complete/total) for the `WooCommerce Setup` widget. The first number in the widget should indicate the next step you need to complete. For example, if you have already completed the first step (the _"Store details"_ task), you should see _"Step 2 of 6"_ in the widget.
3. Click on the action button `Start selling` and make sure you’re redirected to the correct page. Following the example from above, clicking `Start selling` should take you to the `Add my products` page.
4. Repeat this process for multiple tasks, taking special attention for the “store details/setup” task since it uses a custom URL passed via the API


## WooCommerce Blocks Updates:

### Blocks 6.7.3
- [Testing instructions](https://github.com/woocommerce/woocommerce-gutenberg-products-block/blob/f7cff09f1d60bf129cdd2e2942127c7734f90e13/docs/testing/releases/673.md#feature-plugin-and-package-inclusion-in-woocommerce)

### Blocks 6.7.2
- [Testing instructions](https://github.com/woocommerce/woocommerce-gutenberg-products-block/blob/d73b47b741a199e21279a656905154c4130b6926/docs/testing/releases/672.md#feature-plugin-and-package-inclusion-in-woocommerce)

### Blocks 6.7.0
- [Testing instructions](https://github.com/woocommerce/woocommerce-gutenberg-products-block/blob/trunk/docs/testing/releases/670.md#feature-plugin-and-package-inclusion-in-woocommerce)

## WooCommerce Core Updates:

###  Fix PhotoSwipe lightbox "close" triggering elements covered by it on mobile [#31591](https://github.com/woocommerce/woocommerce/pull/31591)
1. Use Storefront or other theme that displays a menu toggle on narrow viewports
1. Use a mobile device or simulator to open a single product page
1. Open the photoswipe lightbox
1. Ensure that the close button overlaps with the menu toggle (you might need to force some CSS margins to accomplish)
1. Verify that tapping close does not trigger the menu toggle

###  2022 theme stylings for product and shop pages. [#31536](https://github.com/woocommerce/woocommerce/pull/31536)
1. View shop and individual product page.
4. Verify that the styling of these pages are consistent with the expected designs for the TT2 Theme.

### Style My Account Pages for 2022 Theme [#31575](https://github.com/woocommerce/woocommerce/pull/31575)
1. View all my account pages (with and without placing orders and having downloads)
1. Log out and view login form.
1. Verify that the styling of these pages are consistent with the expected designs for the TT2 Theme.

### Checkout tweaks for 2022 compatibility [#31619](https://github.com/woocommerce/woocommerce/pull/31619) and Some 2022 Checkout Form Tweaks [#31630](https://github.com/woocommerce/woocommerce/pull/31630) 
1. Go to the checkout page after adding a few products in the cart.
2. Make sure shipping and payment-related information is displayed properly.
3. Submit an empty form and make sure error messages are displayed properly.

   | Before | After |
   |--------|-------|
   | ![Screen Shot 2022-01-12 at 3 00 44 PM](https://user-images.githubusercontent.com/63922/149230106-ad6dc74d-630c-4975-8440-4207f190977c.png) | ![Screen Shot 2022-01-12 at 2 56 52 PM](https://user-images.githubusercontent.com/63922/149230012-527a9a73-90d3-4519-87e0-fa4e578b6822.png) |

   :point_up: <strong>After</strong> vertical alignment of right column fixed, (applies) prices in bold, "sold by" alignment and text decoration fixed to match cart **(Note: the vertical lines on the left of the after was a cropping mistake)**

### Basis of overlay used when processing Twenty Twenty-Two checkout. [#31633](https://github.com/woocommerce/woocommerce/pull/31633)
1. Add products to the cart and proceed to the Checkout page.
1. In the Checkout page, enter valid details to the Checkout form.
1. Pay for the order.
1. Notice that the blocked UI overlay (that 'greys out' the checkout form and displays a spinner after submitting the form) was visible.
1. Verify that the blocked UI overlay appears in other places as well.

### Fix order details table width on narrow viewports. [#31634](https://github.com/woocommerce/woocommerce/pull/31634)
1. As a customer, add products to your cart and proceed to the Checkout page.
1. Fill the Checkout form and submit. You should be taken to the Order Details page.
1. Shorten the width of your browser's viewport. 
1. Verify that the order details table width is not too short as shown in the "After" screenshot below:
   | Before | After |
   |--------|-------|
   | ![Screen Shot 2022-01-12 at 6 27 38 PM](https://user-images.githubusercontent.com/63922/149249468-c9e6cf45-df3a-4461-96ac-f1e8917326be.png) | ![Screen Shot 2022-01-12 at 6 27 16 PM](https://user-images.githubusercontent.com/63922/149249482-d20034d8-feff-4d39-ac6c-76fb5d1915f1.png) |
1. Navigate to My Account > Orders > open the order.
1. Shorten the width of your browser's viewport. 
1. Verify that the order details table width is not too short

### Modify background color for <mark> elements [#31631](https://github.com/woocommerce/woocommerce/pull/31631)
1. As a customer, create a new order.
1. Navigate to My Account > Orders > open the order.
1. Verify that text highlights have a salmon color taken from the TT2 Styles sheet.
   <img width="636" alt="salmon-highlighting-for-marks" src="https://user-images.githubusercontent.com/3594411/149235413-84ac5e3f-5cf9-4c45-99a9-70bfb3689c52.png">
1. Take note of the Order ID.
1. Login to WP Admin.
1. Navigate to Pages > Add New.
1. Add a "Shortcode" block in the page.
1. Enter the shortcode `[woocommerce_order_tracking]` and publish the page.
1. View that page.
1. Enter the order ID and the email address in the order.
1. Click "Track".
1. Verify that text highlights have the same salmon color.

### 2002 Theme: Fix font sizes in single product tabs area, review form styling. [#31632](https://github.com/woocommerce/woocommerce/pull/31632)
1. Create a simple physical product that has weight and dimensions.
1. Also make sure that reviews are enabled in this product.
1. Add a review to this product.
1. As a customer, navigate to this product's page.
1. Verify that font sizes in single product tabs area and review form styling are correct. The expected styles can be found [here](https://github.com/woocommerce/woocommerce/pull/31632/files).
   **Tabs Area:**
   | Before | After |
   |--------|-------|
   | ![Screen Shot 2022-01-12 at 4 24 06 PM](https://user-images.githubusercontent.com/63922/149238955-1444e0a5-e3de-4bca-9c8c-1029c550212b.png) | ![Screen Shot 2022-01-12 at 4 20 09 PM](https://user-images.githubusercontent.com/63922/149238997-81d30e37-889d-4f66-85f6-631026e28e77.png) |

   **Review form:**
   | Before | After |
   |--------|-------|
   | ![Screen Shot 2022-01-12 at 4 24 17 PM](https://user-images.githubusercontent.com/63922/149239077-34484629-f022-46e4-8e27-eac8cee28ea5.png) | ![Screen Shot 2022-01-12 at 4 19 55 PM](https://user-images.githubusercontent.com/63922/149239050-7eccc47d-779d-434c-98bd-2b41a88931ff.png) |

   :point_up: <strong>After</strong> vertical alignment of right column fixed, (applies) prices in bold, "sold by" alignment and text decoration fixed to match cart **(Note: the vertical lines on the left of the after was a cropping mistake)**

###  Center product cards (2022 Theme) [#31626](https://github.com/woocommerce/woocommerce/pull/31626)
1. Verify the product cards in various places in the store, like in the Products and Product Category pages. Their alignment is now centered, font family is now sans-serif for the product titles as shown in the screenshot below:

   <strong>After</strong> → centered, product title is sans-serif, color is primary accent color.
   <img width="1051" alt="after" src="https://user-images.githubusercontent.com/3594411/149205661-41ac9bec-e352-4360-aafc-521f7f7b8401.png">

   <strong>Before</strong> → left aligned, title is serif, color is black (not obviously a link).
   <img width="1073" alt="before" src="https://user-images.githubusercontent.com/3594411/149205589-719250e8-cb72-4c08-9c66-cb7bcfd9938a.png">

###  Fix styling of "pay for order" form [#31682](https://github.com/woocommerce/woocommerce/pull/31682)
1. Create a WooCommerce test site with WP 5.9 and Twenty Twenty-Two theme.
2. Login to the Admin Dashboard and create an order that has "Pending payment" status.
3. In the Order Details page, click on the "Customer payment page" link. It will take you to the "Pay for Order" page.
4. Notice how the order details table looks like.

| **Before** | **After** |
|------|-----|
| ![Screen Shot 2022-01-18 at 4 51 39 PM](https://user-images.githubusercontent.com/63922/150037615-689f75d6-f058-4d60-823e-69d8f23755c3.png) | ![Screen Shot 2022-01-18 at 4 39 15 PM](https://user-images.githubusercontent.com/63922/150037639-e696469f-19ac-4bd1-8ae9-ee42f1148fc6.png) |
| ![Screen Shot 2022-01-18 at 4 51 19 PM](https://user-images.githubusercontent.com/63922/150037690-6b3c7d69-8996-4a1e-b6c0-09f20d2f9502.png) | ![Screen Shot 2022-01-18 at 4 49 34 PM](https://user-images.githubusercontent.com/63922/150037711-72b3cf4e-83e4-4208-8795-90fad6e7e6dd.png) | 

###  2022 Theme: Fix Search Blocks [#31687](https://github.com/woocommerce/woocommerce/pull/31687)

1. Set up a WooCommerce test site using WP 5.9 and the Twenty Twenty-Two theme.
2. In either a new or existing page, add the WP "Search" block.
3. Verify how the WP Search box looks like.
4. In either a new or existing page, add the WP "Product Search" block.
5. Verify how the WP "Product Search" box looks like.
6. In the Shop page, click on one of the products.
7. Verify that the "magnifier" icon at the top right of the product image is as expected (see screenshot below).

| **Before** | **After** |
|-----|-----|
| ![Screen Shot 2022-01-19 at 12 05 04 PM](https://user-images.githubusercontent.com/63922/150197618-744dea87-60af-44da-b65e-137ccfc67ec1.png) | ![Screen Shot 2022-01-19 at 12 03 44 PM](https://user-images.githubusercontent.com/63922/150197662-5c747bd0-7889-4813-b473-2149ac08af68.png) |
| ![Screen Shot 2022-01-19 at 12 04 45 PM](https://user-images.githubusercontent.com/63922/150197793-abf73a55-8416-4845-abb0-10d4d8322745.png) | ![Screen Shot 2022-01-19 at 12 12 09 PM](https://user-images.githubusercontent.com/63922/150198518-2998bb50-1dfe-4b99-a4a2-cdf6f808742b.png) |
| ![Screen Shot 2022-01-19 at 12 04 55 PM](https://user-images.githubusercontent.com/63922/150198067-713b08fa-b22e-41a2-867b-ef53817fe8a5.png) | ![Screen Shot 2022-01-19 at 12 03 29 PM](https://user-images.githubusercontent.com/63922/150198088-4eea964e-3a4c-4acb-89d6-af5abf16a293.png) |

## WooCommerce API Updates:

### Add status field in the Coupons API

1. Add a new coupon in wp-admin → Coupons → Add New.
2. Publish the coupon (since only published coupons will be available in the API response).
3. In the API, run `GET /wp-json/wc/v3/coupons`.
4. Confirm that the `status` field is available in the API response.