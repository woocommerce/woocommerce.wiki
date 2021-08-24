WooCommerce 5.7 includes:

- [WooCommerce Admin Updates](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-5.7#woocommerce-admin-updates)
- [WooCommerce Blocks Updates](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-5.7#woocommerce-blocks-updates)
- [WooCommerce Core Updates](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-5.7#woocommerce-core-updates)
- [WooCommerce Marketplace Updates](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-5.7#woocommerce-marketplace-updates)

## WooCommerce Admin Updates:

### Match stock status value in CSV download to table [#7284](https://github.com/woocommerce/woocommerce/pull/7284)
1. Add some products and set stock value.
1. Place an order and make it completed.
1. Navigate to Analytics -> Stocks
1. Click the Download button.
1. Open the downloaded file and confirm the status values match the table.



## WooCommerce Blocks Updates:


## WooCommerce Core Updates:

### Fix pages were being re-created even though not set during a db migration [#30540](https://github.com/woocommerce/woocommerce/pull/30540)
1. Install and activate WooCommerce 5.5.0. Here is a direct link to its zip file: https://downloads.wordpress.org/plugin/woocommerce.5.5.0.zip
1. Go to _WooCommerce > Settings > Advanced tab_ and unset the 'My Account page' by clicking on the "x" icon inside the drop-down box.
1. Click 'Save changes'.
1. Update WooCommerce to the latest version of 5.7.
1. Navigate to _WooCommerce > Home_. 
1. You would see a 'WooCommerce database update required' notice at the top of the page.    
1. Click 'Update WooCommerce Database' and wait for the DB update to finish.
1. Go back to _WooCommerce > Settings > Advanced tab_ and verify that the 'My Account page' is still unset.



## WooCommerce Marketplace Updates: