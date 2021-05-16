* [WooCommerce Admin Updates](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-5.4#woocommerce-admin-updates)
  - Release Testing Instructions WooCommerce Admin 2.3.0
* [WooCommerce Blocks Updates](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-5.4#woocommerce-blocks-updates)
  - Smoke testing of regular WC Blocks functionality
* [WooCommerce Core Updates](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-5.4#woocommerce-core-updates)
  - Remove set_backorders logic from external products. Closes [#29696](https://github.com/woocommerce/woocommerce/issues/29696)
  - State and Country field labels on the Checkout page should be read by screen readers. Closes [#27317](https://github.com/woocommerce/woocommerce/issues/27317)
  - On the action of deleting a product category, we want to reassign any products that have been assigned to deleted category categories to a default `Uncategorized` category. Closes [#29540](https://github.com/woocommerce/woocommerce/issues/29540)
  - Make rounding more accurate when prices are entered more than 2dp. Closes [#24184](https://github.com/woocommerce/woocommerce/issues/24184) and [#28292](https://github.com/woocommerce/woocommerce/issues/28292)
  - Fix: image size customisation controls not shown when theme doesn't define them but Woo core does. Closes [#25900](https://github.com/woocommerce/woocommerce/issues/25900)
* [WooCommerce REST API Updates](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-5.4#update-the-date_query-usage-in-the-crud-controller-to-be-consistent-generating-an-array-of-queries)
  - Update the `date_query` usage in the CRUD controller to be consistent, generating an array of queries
  - Add the `dates_are_gmt` parameters to REST API to searched posts using the `post_date_gmt` column.
  - On the action of deleting a product category, we want to reassign any products that have been assigned to deleted category categories to a default Uncategorized category.

***

## WooCommerce Admin Updates

* [Release Testing Instructions WooCommerce Admin 2.3.0](https://github.com/woocommerce/woocommerce-admin/wiki/Release-Testing-Instructions-WooCommerce-Admin-2.3.0)


***

## WooCommerce Blocks Updates

- [Smoke testing of regular WC Blocks functionality](https://github.com/woocommerce/woocommerce-gutenberg-products-block/blob/trunk/docs/testing/smoke-testing.md)


***

## WooCommerce Core Updates

### Remove set_backorders logic from external products. Closes [#29696](https://github.com/woocommerce/woocommerce/issues/29696).

PR: https://github.com/woocommerce/woocommerce/pull/29766

To test:
1. Create an Affiliated/External product.
2. Go to the product list and check the bulk edit checkbox for the external product.
3. On the `Bulk actions` dropdown select `Edit` then `Apply`
4. Go to `Backorders` dropdown and select any value.
5. Click on `Update`
6. Ensure there are no errors in your logs and the product updated without issues.

### State and Country field labels on the Checkout page should be read by screen readers. Closes [#27317](https://github.com/woocommerce/woocommerce/issues/27317).

PR: https://github.com/woocommerce/woocommerce/pull/29706

To test:
1. Add products to cart, go to checkout. 
2. Enable screen reader in operating system (on Mac, it's called "Voiceover" and is located in accessibility settings). Or you can use an actual screen reader if you have.
3. Cycle through the fields on checkout page and make sure that State and Country field labels are being read by the screen reader.

See [#27317](https://github.com/woocommerce/woocommerce/issues/27317) for the screenshots in order to understand what is expected. 

### On the action of deleting a product category, we want to reassign any products that have been assigned to deleted category categories to a default `Uncategorized` category. Closes [#29540](https://github.com/woocommerce/woocommerce/issues/29540). 

PR: https://github.com/woocommerce/woocommerce/pull/29681

To test:
1. Create a product category.
2. Create several simple products and assign them the category from step 1.
3. Now go to the product category page and delete the category you've created in step 1.
4. Go back to the products page and ensure these products have the `Uncategorized` category assigned instead of nothing.

### Make rounding more accurate when prices are entered more than 2dp. Closes [#24184](https://github.com/woocommerce/woocommerce/issues/24184) and [#28292](https://github.com/woocommerce/woocommerce/issues/28292).

PR: https://github.com/woocommerce/woocommerce/pull/29318

To test:
#### Case1: From [24184 first comment](https://github.com/woocommerce/woocommerce/issues/24184#issue-469311323)
1. Set the rounding to subtotal level, and price entered inclusive taxes from WooCommerce > Settings > Tax.
2. Add a tax rate of 20%.
3. Add a product for price 30.825. Add it to cart.
4. Checkout the cart and confirm that prices are 36.99. Without this fix, they would be 37.

#### Case 2: From [#28292](https://github.com/woocommerce/woocommerce/issues/28292)
1. Set the rounding to subtotal level, and price entered exclusive taxes from WooCommerce > Settings > Tax.
2. Add a tax rate of 23%.
3. Set the decimals displayed to `0` from WooCommerce > Settings > General
4. Add a product for 301.90909. Add it to cart.
5. Checkout the cart and confirm that prices everywhere is 302. Without this fix they would be 301.

### Fix: image size customisation controls not shown when theme doesn't define them but Woo core does. Closes [#25900](https://github.com/woocommerce/woocommerce/issues/25900).

PR: https://github.com/woocommerce/woocommerce/pull/28187

To test:
#### Case 1: with "Twenty Twenty" theme
1. Set the Twenty-Twenty theme.
2. Go to Customize » WooCommerce » Product Images and verify that now you can change the image and thumbnail sizes.
3. Here it will be great to test [Critical Flows](https://github.com/woocommerce/woocommerce/wiki/Critical-Flows) in general with the Twenty Twenty theme. 

#### Case 2: with "Twenty Twenty One" theme
1. Set the Twenty-Twenty theme.
2. Go to Customize » WooCommerce » Product Images and verify that now you can change the image and thumbnail sizes.
3. Here it will be great to test [Critical Flows](https://github.com/woocommerce/woocommerce/wiki/Critical-Flows) in general with the Twenty Twenty One theme.


***

## WooCommerce REST API Updates

### Update the `date_query` usage in the CRUD controller to be consistent, generating an array of queries.

PR: https://github.com/woocommerce/woocommerce/pull/29909

To test:
1. From the WordPress general settings page (/wp-admin/options-general.php), set the timezone of your site to "UTC +4".
2. Create a new order from WooCommerce > Orders > Add Order (/wp-admin/post-new.php?post_type=shop_order).
3. Set the date created to 2021-05-14 @ 00:00.
4. Create a REST API Key from WooCommerce > Settings > Advanced > REST API. Take note of the consumer key and secret.
5. Make a request to the orders endpoint to verify that `post_date_gmt` is used. See example below. Replace [domain], [consumer_key], and [consumer_secret]:
```
curl "https://[domain]/wp-json/wc/v3/orders?dates_are_gmt=true&after=2021-05-13T19:00:00&before=2021-05-13T22:00:00&consumer_key=[consumer_key]&consumer_secret=[consumer_secret]"
```
6. Verify that the order you created in step 2 is included in the results.

### Added the dates_are_gmt parameters to REST API to searched posts using the post_date_gmt column.

PR: https://github.com/woocommerce/woocommerce/pull/28132

To test:
1. Install WordPress/WooCommerce with testing data.
2. Generate some API Keys.
3. Make a REST API request to the 'https://localhost.com/wp-json/wc/v2/orders' end point and use the `dates_are_gmt` parameters to allow the before and after parameters to use the `post_date_gmt` column if it is true. Example: 
```
https://localhost.com/wp-json/wc/v3/orders?dates_are_gmt=true&after=2021-04-24T06:00:00&before=2021-04-24T14:00:00&consumer_key=xxx&consumer_secret=xxx
```

### On the action of deleting a product category, we want to reassign any products that have been assigned to deleted category categories to a default Uncategorized category. 

PR: https://github.com/woocommerce/woocommerce/pull/29681

To test:
1. Create a product category.
2. Create several simple products and assign them the category from step 1.
3. Now go to the product category page and delete the category you've created in step 1.
4. Go back to the products page and ensure these products have the `Uncategorized` category assigned instead of nothing.
5. Do the same test with REST API deleting the product category via `wp-json/wc/v3/products/categories/{cat_id}` endpoint using `DELETE` method. Tip make sure to have a JSON payload of `"force": true` for this to work.