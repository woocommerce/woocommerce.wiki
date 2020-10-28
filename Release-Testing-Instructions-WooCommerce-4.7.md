WooCommerce 4.7 includes:

- WooCommerce Admin Updates:
  - [WooCommerce Admin testing instructions](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.7#woocommerce-admin-testing-instructions)
- WooCommerce Product Blocks Updates:
  - [WooCommerce Blocks testing instructions](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.7#woocommerce-blocks-testing-instructions)
- WooCommerce Core Updates:
  - [Improvements to `My Account > Lost password` endpoint](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.7#improvements-to-my-account--lost-password-endpoint)
  - [Stock is being reduced if item is added to an already processing order](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.7#stock-is-being-reduced-if-item-is-added-to-an-already-processing-order)
  - [Variable products can be created and filtered without any issues](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.7#variable-products-can-be-created-and-filtered-without-any-issues)
  - [WooCommerce Core Critical Flows](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.7#woocommerce-core-critical-flows)


***

## WooCommerce Admin Updates:

### WooCommerce Admin testing instructions:

Please use [the same testing instructions that we used for testing WooCommerce Admin in WooCommerce 4.6](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.6#woocommerce-admin-improvements). If possible, please perform more of the exploratory testing around the flows listed there.

#### WooCommerce Payments setup from Inbox notification

With the "WooCommerce Payments" plugin not installed, and WooCommerce » Settings » Country set to "United States":

Install & activate "Code Snippets" plugin, navigate to Snippets » Add New, and click "Activate" after pasting this code:

```php
// Set WC Admin installation time back.
add_filter( 'option_woocommerce_admin_install_timestamp', function() {
	return time() - WEEK_IN_SECONDS;
} );

// Trigger note update job.
add_action( 'init', function() {
	do_action( 'wc_admin_daily' );
} );
```

Go to WooCommerce » Home, under Inbox » "Try the new way to get paid", click "Get started", and verify redirect into WooCommerce Payments connection flow.

## WooCommerce Product Blocks Updates:

### WooCommerce Blocks testing instructions:

Please use [the same testing instructions that we used for testing blocks in WooCommerce 4.4](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.4#updates-to-woocommerce-product-blocks). If possible, please perform more of the exploratory testing around the flows listed there. 

## WooCommerce Core Updates:

### Improvements to `My Account > Lost password` endpoint

https://github.com/woocommerce/woocommerce/pull/27898

The `Lost Password` endpoint has two changes allowing it to be used in the create account flow in the new checkout block in WooCommerce Blocks.

1. The lost password reset form can now be used even if the user is logged in (previously required logged-out user).
1. The page title can now be overridden, via an `action` url parameter.

#### Test normal "forgot password" flow
1. In an incognito window, visit `my-account/` and click `Lost your password?`?
2. Enter a username or email for a user account and click `Reset password`.
3. Open the reset password email and click the `Click here to reset your password` link.
4. Enter a new password and log in to the account to confirm password change success.

This flow should work the same in WooCommerce 4.7.

In addition, in step 3-4 you can now reset the password in a logged-in browser session. The password reset should not be possible if the logged-in user not the user that triggered the password reset.

#### Test custom `Set password` title
This flow will be used for setting a password in new accounts. The [relevant changes in WooCommerce Blocks](https://github.com/woocommerce/woocommerce-gutenberg-products-block/pull/3236) will be [released in WooCommerce Blocks 3.7](https://github.com/woocommerce/woocommerce-gutenberg-products-block/issues/3286). 

To test with WooCommerce Blocks, [follow the instructions here](https://github.com/woocommerce/woocommerce-gutenberg-products-block/blob/main/docs/testing/releases/370.md#sign-up-for-a-customer-account-in-checkout-block).

Alternatively, you can simulate this part of the flow by setting an `action=` URL param in the above reset flow.

1. In an incognito window, visit `my-account/` and click `Lost your password?`?
2. Enter a username or email for a user account and click `Reset password`.
3. Open the reset password email and click the `Click here to reset your password` link.
4. Edit the url and set the action param to `newaccount`, for example `http://teststore.com/my-account/lost-password/?show-reset-form=true&action=newaccount`. Reload the page.
5. Page title and navigation breadcrumb should now show `Set password`.
6. Enter a new password and log in to the account to confirm password change success.


***


### Stock is being reduced if item is added to an already processing order:

https://github.com/woocommerce/woocommerce/pull/27763

To test:

1) Create a product with a managed inventory:

![](https://cldup.com/6LCSxef8Dg.jpg)

2) Start creating a new manual order. Add the product from step 1 to that manual order.
3) Click on the `Create` button to create an order. The stock of the product should be adjusted based on the number of items added to the order.

***

### Variable products can be created and filtered without any issues:

https://github.com/woocommerce/woocommerce/pull/27748

Please test as per the testing instructions [here](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.5#order-details-page-not-displaying-variationattribute-name) (`Order details page not displaying variation/attribute name` bug fix). 

***

### WooCommerce Core Critical Flows:

If time allows, please perform exploratory testing of the [WooCommerce Core Critical Flows](https://github.com/woocommerce/woocommerce/wiki/Critical-Flows). 