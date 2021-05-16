* [WooCommerce Admin Updates](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-5.4#woocommerce-admin-updates)
* [WooCommerce Blocks Updates](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-5.4#woocommerce-blocks-updates)
* [WooCommerce Core Updates](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-5.4#woocommerce-core-updates)


***

## WooCommerce Admin Updates

* [Release Testing Instructions WooCommerce Admin 2.3.0](https://github.com/woocommerce/woocommerce-admin/wiki/Release-Testing-Instructions-WooCommerce-Admin-2.3.0)


***

## WooCommerce Blocks Updates

- [Smoke testing of regular WC Blocks functionality](https://github.com/woocommerce/woocommerce-gutenberg-products-block/blob/trunk/docs/testing/smoke-testing.md)


***

## WooCommerce Core Updates

**1. Remove set_backorders logic from external products closes [#29696](https://github.com/woocommerce/woocommerce/issues/29696)**

To test:
1. Create an Affiliated/External product.
2. Go to the product list and check the bulk edit checkbox for the external product.
3. On the `Bulk actions` dropdown select `Edit` then `Apply`
4. Go to `Backorders` dropdown and select any value.
5. Click on `Update`
6. Ensure there are no errors in your logs and the product updated without issues.

***
