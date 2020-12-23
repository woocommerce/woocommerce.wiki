WooCommerce 4.9 includes:

- [WooCommerce Admin Updates:](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.9#woocommerce-admin-updates)
  - [Razorpay for Stores in India](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.9#razorpay-for-stores-in-india)
  - [Reviews Home Screen Panel](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.9#reviews-home-screen-panel)
  - [Stock Home Screen Panel](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.9#stock-home-screen-panel)
  - [Customer Effort Score](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.9#customer-effort-score)
- [WooCommerce Product Blocks Updates:](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.9#woocommerce-product-blocks-updates)
  - [Input appearance in IE 11 (Create IE11 SCSS mixin)](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.9#input-appearance-in-ie-11-create-ie11-scss-mixin)
- [WooCommerce Core Updates:](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.9#woocommerce-core-updates)
  - [Stock management regression fixes](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.9#stock-management-regression-fixes)
  - [Review count failure fix](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.9#review-count-failure-fix)
  - [Better error messages when coupons are stuck in a pending order](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.9#better-error-messages-when-coupons-are-stuck-in-a-pending-order)
  - [The improved performance of getting the data related to WooCommerce/Customers](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.9#the-improved-performance-of-getting-the-data-related-to-woocommercecustomers)
  - [Recetting Password functionality fix](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.9#recetting-password-functionality-fix)
  - [Remove deprecated PayPal Standard "Page style" setting](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.9#remove-deprecated-paypal-standard-page-style-setting)

## WooCommerce Admin Updates:

### Razorpay for Stores in India

A new payment setup task list option has been added in WooCommerce 4.9 for the Razorpay gateway. This option is only available to stores based in India

![Capture 2020-12-01 at 08 21 12](https://user-images.githubusercontent.com/63922/100760080-61f2bc00-33bf-11eb-88b7-b8dcdbf94918.gif)

#### Testing Razorpay Payment Setup

- Set up a new store
- Go through onboarding wizard, specify a location in India
- Enter the payments task from the setup checklist on the home screen
- Verify Razorpay is an option
- Set up Razorpay
- Verify the Razorpay plugin was installed, and that the gateway is enabled with the Key values specified (WooCommerce > Settings > Payments > Razorpay > Manage)

### Reviews Home Screen Panel

In this release, the Reviews Activity Panel, which used to be accessed via the icon on the right side of the navigation bar, has been moved to the WooCommerce home screen.

__Reviews Panel in WooCommerce 4.8 and Earlier__
![](https://i.imgur.com/QFm5TJX.png)

__Reviews Panel on Home Screen__
![](https://i.imgur.com/GExlwC3.png)

#### Testing Reviews Panel

- Create new store and add several products, make sure you have the [products reviews](https://docs.woocommerce.com/document/configuring-woocommerce-settings/#section-9) enabled.
- Go to the public product page using a different browser, or in a private browsing/incognito window. Add at least 3 reviews (in incognito so the comments show up as 'pending')
- Back in your wp-admin, go to the Woo home screen
- You should see a `Reviews to moderate` with the number of pending reviews (Reviews header panel should not be shown - awaiting feedback if just on home screen)
- Using the different reviews, test out each action flow for Approving, Marking as Spam, and deleting reviews:

![](https://i.imgur.com/Pq2bwdL.png)

- Also verify the "Manage all reviews" link takes you to the full listing of product reviews `wp-admin/edit-comments.php?comment_type=review`
- If no reviews are needing review it should not be allowed to collapse.

### Stock Home Screen Panel

In this release, the Stock Activity Panel, much like the reviews panel, has been moved to the WooCommerce Home Screen.

![Screen Shot 2020-11-24 at 9 56 33 AM](https://user-images.githubusercontent.com/63922/100126617-2c445500-2e4c-11eb-9680-1867e11fb710.png)

#### Testing the Stock Panel:

- Ensure your test store has **Manage Stock** enabled on `wp-admin/admin.php?page=wc-settings&tab=products&section=inventory`
- Also make note of the Low Stock and Out of Stock threshold numbers on that settings page as it impacts the tests.
- With no products out of stock, verify the panel says "0" and is closed
- With less than 5 products out of stock, verify the panel shows the exact number of placeholders while loading
- With more than 5 products out of stock, verify the panel shows only 5 placeholders while loading
- (Still with 5+) Update a product so it is no longer out of stock
- Verify the product dismisses and another is fetched
- Verify the count decreases
- Update another product
- Click "undo" on the snackbar notice
- Verify the changes were undone
- Verify the stock panel is no longer in the header

### Customer Effort Score

In WooCommerce 4.9, we are introducing a new customer survey utility to gather feedback from users around various product features. The following set of test cases require that the site has opted in to tracking via `WooCommerce > Settings > Advanced > WooCommerce.com`

![](https://cldup.com/v5rAdRYDGP-3000x3000.png)

#### Add Product Survey Test, Usage Tracking Disabled

1. With Usage Tracking **Disabled**
2. Navigate to the Add Product Page
3. Add some product details, and click _Publish_
4. Verify that no dialog is shown after publish asking you to participate in a survey.

#### Add Product Survey Test, Usage Tracking Enabled, feedback given

1. Enable usage tracking.
2. Navigate to the add product page, add a new product.
3. Verify the following toast dialog is shown:

![](https://i.imgur.com/wF5xizR.png)

4. Click "Give Feedback", and select an emoji in the dialog and submit.
5. Verify the following confirmation message is shown:

![](https://i.imgur.com/FG9SknX.png)

6. Add another new product, and verify the feedback prompt is **not** shown.

#### Edit Product Survey Test, Usage Tracking Enabled, No feedback given

1. Using one of the products created in a prior step, with usage tracking **enabled**
2. Edit the product, anything like the description will be fine.
3. Verify the following dialog is shown after saving the edit:

![](https://i.imgur.com/0kjHZby.png)

4. Click the [x] button on the dialog to not give feedback.
5. Make another edit to the product, and click the _Update_ button.
6. Verify the dialog asking for feedback is **not** shown.

#### Edit Order Survey Test, Usage Tracking Enabled

1. With usage tracking enabled, and at least one order available on the test site.
2. Visit the order edit page, and update some aspect of the order like the Order Status, and click the _Update_ button.
3. Verify the following dialog is shown:

![](https://i.imgur.com/R46L9Go.png)

#### Change Settings Survey Test, Usage Tracking Enabled

1. With usage tracking enabled, visit the General Settings page `/wp-admin/admin.php?page=wc-settings`
2. Change a setting, like the store address, and click _Save Changes_ at the bottom of the page.
3. Verify the following dialog is shown on the subsequent page load:

![](https://i.imgur.com/PkEhI8f.png)

#### Add Analytics Filter, Usage Tracking Enabled

1. Navigate to the Analytics Overview page `/wp-admin/admin.php?page=wc-admin&path=%2Fanalytics%2Foverview`
2. Interact with the Date Range picker at the top of the page, and change the selected date range using a preset like "Quarter to Date":

![](https://i.imgur.com/KjPT0B0.png)

3. After the new date range is loaded, verify the following dialog is shown:

![](https://i.imgur.com/P60UHEM.png)


***

## WooCommerce Product Blocks Updates:

### Input appearance in IE 11 (Create IE11 SCSS mixin)

**Setup:**

Create a Products Block, Filter by Price Block, and Checkout Block.

**Testing:**

- With IE11, check that there are no visual regressions in the Filter products by price block.
- With IE11, check that there are no visual regressions in the checkboxes of the Checkout block.

See screenshots in https://github.com/woocommerce/woocommerce-gutenberg-products-block/pull/3473.


***

## WooCommerce Core Updates:

### Stock management regression fixes

PR for reference: https://github.com/woocommerce/woocommerce/pull/28620

**To test:**

***

**Test Case #1: Product stock should be adjusted after manually deleting a product from the order**

- Place an order with a product that has stock.
- See Order Notes. Stock is reduced for that item.
- Place an order with `On-Hold` status. 
- Manually delete the product from the order (not via a refund) and save.
- See Order Notes. The stock should be adjusted back to the original count.

Screenshot of expected order notes:

![](https://cldup.com/U2X6teahYy.png)

***

**Test Case #2: Product stock should be increased when the 'Pending Payment' order is set to 'Cancelled'**

- Create a product and set its stock to 10.
- Enable PayPal Standard.
- Add product to the cart.
- Click 'Proceed to PayPal' to navigate to PayPal.
- At this point, close the window with PayPal. Don't go back to the checkout. An order in `Pending payment` status should be created in WooCommerce. 
- Navigate to the new `Pending Payment` order in WooCommerce admin.
- Change the order status to `Cancelled`.
- Product stock should be increased and become 10 again. 

Screenshot of expected order notes regarding stock:

![](https://user-images.githubusercontent.com/19143190/101995505-46799200-3c98-11eb-8c88-f2ae475ff7d2.jpg)

Please test all order statuses by repeating the steps above:

- From `Pending Payment` to `Cancelled` - can be tested using PayPal Standard (included with WooCommerce Core).
- From `Processing` to `Cancelled` - can be tested using PayPal Standard, Stripe, or any other payment gateway. 
- From `On hold` to `Cancelled` - can be tested using Bank Transfer (included in WooCommerce Core)
- From `Completed` to `Cancelled` (not via refund) - can be tested using PayPal Standard, Stripe, or any other payment gateway.
- From `Completed` to `Cancelled` (via refund) - can be tested using PayPal Standard, Stripe, or any other payment gateway.

In all cases, the product stock should be restocked back to what it was before placing the order. 

***

**Test Case #3: Product stock should not be decreased after updating an already `Cancelled` order**

- Place an order for a product that has stock enabled. PayPal Standard or Stripe can be used. 
- Change order status to `Completed`. The stock should be decreased.
- Change order status to `Cancelled` and click `Update`. The stock should be increased.
- Click the `Update` order again without making any changes to it.
- Confirm that no changes to the stock are being made at this point. It should stay as-is. 

***

### Review count failure fix

- PR for reference: https://github.com/woocommerce/woocommerce/pull/28624
- Original issue: https://github.com/woocommerce/woocommerce/issues/27688

**To test:**

- Create a product.
- Add a Comment to a product and `Update` the product.
- Open the product at the front end and scroll down to the Reviews section. 
- Review count should update on the front end when a user adds a review from the WooCommerce dashboard.

***

### Better error messages when coupons are stuck in a pending order

- PR for reference: https://github.com/woocommerce/woocommerce/pull/28592
- Original issue: https://github.com/woocommerce/woocommerce/issues/27673
- Gif showing the issue: http://g.recordit.co/2Le77QGIYM.gif

**To test:**

**Test Case #1: While logged in to the user account at the front end**

- Create a coupon with a usage limit of 1 (either per user, or a global usage limit).
- Checkout using this coupon, but use a payment method that will allow for the payment to be failed. (For example, WooCommerce Stripe Sandbox where you can use the following test Credit Card details that will result in the failed payment: credit card number: `4000 0000 0000 9995`, expiration date: `02/22`, CVC: `222`).
- Checkout using this coupon again. 
- You should see the following message: `Coupon usage limit has been reached. If you were using this coupon just now but order was not complete, you can retry or cancel the order by going to the my account page`.

***

**Test Case #2: As a Guest on the site (not being logged in)**

- Create a coupon with a usage limit of 1 (either per user, or a global usage limit).
- Checkout using this coupon, but use a payment method that will allow for the payment to be failed. (For example, WooCommerce Stripe Sandbox where you can use the following test Credit Card details that will result in the failed payment: credit card number: `4000 0000 0000 9995`, expiration date: `02/22`, CVC: `222`).
- Checkout using this coupon again. 
- You should see the following message: `Coupon usage limit has been reached. Please try again after some time, or contact us for help.`

***

### The improved performance of getting the data related to WooCommerce/Customers

PR for reference: https://github.com/woocommerce/woocommerce/pull/27352

**To test:**

- Place several orders as a logged-in customer.
- Navigate to `All Orders` view and filter orders by the customer you used to place orders in step 1:

![](https://cldup.com/ICyB2c99vh.jpg)

- Note the number of orders placed by the customer. 
- Navigate to `WooCommerce/Customers` section.
- Search for the same customer as in step 2.
- Confirm that the number of orders of the customer in the `Orders` column matches the number of orders from step 3:

![](https://cldup.com/foSQYp4Ob4.jpg)

***

### Recetting Password functionality fix

PR for reference: https://github.com/woocommerce/woocommerce/pull/28467

**To test:**

- Confirm that resetting the password using `yoursite.com/my-account/lost-password/` still works.
- You should be able to successfully reset the password. 

***

### Remove deprecated PayPal Standard "Page style" setting

PR for reference: https://github.com/woocommerce/woocommerce/pull/28499

**To test:**

Here we just need to make sure that PayPal Standard still works as expected. 

- Place a test order using PayPal Standard.
- Make sure that the order had been received in the back end. 