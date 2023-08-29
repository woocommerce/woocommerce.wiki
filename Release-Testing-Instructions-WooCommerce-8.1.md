WooCommerce 8.1 includes:

- [WooCommerce Blocks Updates](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-8.1#woocommerce-blocks-updates)
- [WooCommerce Core Updates](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-8.1#woocommerce-core-updates)

# WooCommerce Blocks Updates

_Slack Workflow: WooCommerce Blocks_

- [Blocks 10.7.0](https://github.com/woocommerce/woocommerce-blocks/blob/trunk/docs/internal-developers/testing/releases/1070.md)
- [Blocks 10.8.0](https://github.com/woocommerce/woocommerce-blocks/blob/trunk/docs/internal-developers/testing/releases/1080.md)
- [Blocks 10.8.1](https://github.com/woocommerce/woocommerce-blocks/blob/trunk/docs/internal-developers/testing/releases/1081.md)
- [Blocks 10.8.2](https://github.com/woocommerce/woocommerce-blocks/blob/trunk/docs/internal-developers/testing/releases/1082.md)
- [Blocks 10.8.3](https://github.com/woocommerce/woocommerce-blocks/blob/trunk/docs/internal-developers/testing/releases/1083.md)
- [Blocks 10.9.0](https://github.com/woocommerce/woocommerce-blocks/blob/trunk/docs/internal-developers/testing/releases/1090.md)
- [Blocks 10.9.1](https://github.com/woocommerce/woocommerce-blocks/blob/trunk/docs/internal-developers/testing/releases/1091.md)
- [Blocks 10.9.2](https://github.com/woocommerce/woocommerce-blocks/blob/trunk/docs/internal-developers/testing/releases/1092.md)
- [Blocks 10.9.3](https://github.com/woocommerce/woocommerce-blocks/blob/trunk/docs/internal-developers/testing/releases/1093.md)

# WooCommerce Core Updates

_When we link directly to a Pull Request, please use the testing instructions in that Pull Request. If it mentions something like "Load this branch" you can assume the release you are testing. If it mentions `trunk` then it is referring to the previous version of WC_

## Beta Updates

- **Fix for free shipping handling of minimum order rule** 
  - https://github.com/woocommerce/woocommerce/pull/39155 
  - Note: for step 12 this means “Confirm free shipping is still available”
  - Slack Workflow: WooCommerce Core
- **Fix Storefront recommendation link and missing image in Marketplace **
  - https://github.com/woocommerce/woocommerce/pull/39294
  - Note: https://github.com/woocommerce/woocommerce/issues/39292 has some further information on how to test this
  - Slack Workflow: WooCommerce Core
- **Create the Organization tab**
  - https://github.com/woocommerce/woocommerce/pull/39232
  - Slack Workflow: WooCommerce Admin Start Manage
- **Include post_ID in HPOS order edit screen**
  - https://github.com/woocommerce/woocommerce/pull/39321
  - Slack Workflow: WooCommerce Core
- **[Block Product Editor]: Only run name validation if the field has been edited** 
  - https://github.com/woocommerce/woocommerce/pull/39320
  - Slack Workflow: WooCommerce Admin Start Manage
- **Fix hardcoded admin colors, use admin theme colors** 
  - https://github.com/woocommerce/woocommerce/pull/39182
  - Start from the instruction “Chose a dashboard theme other than the Default under Users -> Profile” (this means Admin Color Scheme)
  - Free feel to skip sections “Update Core” and “Auth screen”
  - Slack Workflow: WooCommerce Core
- **Include postcode in Vietnam address format**
  - https://github.com/woocommerce/woocommerce/pull/39403
  - Slack Workflow: WooCommerce Core