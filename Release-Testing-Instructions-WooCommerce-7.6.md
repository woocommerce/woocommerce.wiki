WooCommerce 7.6 includes:

- [WooCommerce Blocks Updates](#woocommerce-blocks-updates)
- [WooCommerce Core Updates](#woocommerce-core-updates)

---

## WooCommerce Blocks Updates

**_Slack Workflow: WooCommerce Blocks_**

TBD

---

## WooCommerce Core Updates

### _When we link directly to a Pull Request, please use the testing instructions in that Pull Request. If it mentions something like "Load this branch" you can assume the release you are testing._

### [Show message in Inventory tab for variable products](https://href.li/?https://github.com/woocommerce/woocommerce/pull/37185) #37185
**_Slack Workflow: WooCommerce Admin Start Manage_**

### [Show link to store settings when stock management is disabled](https://href.li/?https://github.com/woocommerce/woocommerce/pull/37140) #37140
**_Slack Workflow: WooCommerce Admin Start Manage_**

### [Rename “Manage stock?” label to “Stock management”](https://href.li/?https://github.com/woocommerce/woocommerce/pull/37135) #37135
**_Slack Workflow: WooCommerce Admin Start Manage_**

### [Fix duplicated global attribute](https://href.li/?https://github.com/woocommerce/woocommerce/pull/37109) #37109
**_Slack Workflow: WooCommerce Admin Start Manage_**

### [Fix the ArrayUtil::get_value_or_default method](https://href.li/?https://github.com/woocommerce/woocommerce/pull/37053) #37053
**_Slack Workflow: WooCommerce Core_**

Conduct exploratory testing of the following flows:
- Settings pages where [radio buttons](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/radio) and [checkboxes](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/checkbox) are displayed.
- The features page (WooCommerce - Settings - Advanced - Features)
- The tools page (WooCommerce - Status - Tools)

### [Fix class name in ProductDownloadsServiceProvider](https://href.li/?https://github.com/woocommerce/woocommerce/pull/37052) #37052
**_Slack Workflow: WooCommerce Core_**

(Note: this is a downloadable products regression to check that this tiny change didn't cause any issues in the main downloadable products flow):

1. As an admin, head to `WooCommerce > Settings > Payments` and enable the `Cash on delivery` payment method
2. As an admin, head to `WooCommerce > Home > Add products`, click `View more product types` and create a `Digital product`
3. As a shopper, head to the `Shop` page of your store (yourstore.com/shop/) and buy the product you created in the previous step
4. As an admin, go to `WooCommerce > Orders`, open the order you created and set the status to `Completed`
5. As a shopper, head to `My account > Downloads` (yourstore.com/my-account/downloads/) and try to download the files
6. Check that the files were successfully downloaded

### [Fix class name in ProductDownloadsServiceProvider](https://href.li/?https://github.com/woocommerce/woocommerce/pull/37052) #37052
**_Slack Workflow: WooCommerce Admin Start Manage_**

### [Add validation to enable Save attributes and Save variations buttons](https://href.li/?https://github.com/woocommerce/woocommerce/pull/37046) #37046
**_Slack Workflow: WooCommerce Admin Start Manage_**

### [Add “Create a new campaign” modal](https://href.li/?https://github.com/woocommerce/woocommerce/pull/37044) #37044
**_Slack Workflow: WooCommerce Core_**

### [Updating rest namespace for product post type to v3](https://href.li/?https://github.com/woocommerce/woocommerce/pull/37028) #37028
**_Slack Workflow: WooCommerce Admin Start Manage_**

### [Create editor skeleton on add/edit product pages](https://href.li/?https://github.com/woocommerce/woocommerce/pull/37023) #37023
**_Slack Workflow: WooCommerce Admin Start Manage_**

1. Visit the URL yourstore.com/wp-admin/admin.php?page=wc-admin&path=/add-product
2. Check that you can see the Gutenberg block editor and interact with it
3. Create a product and visit the URL yourstore.com/wp-admin/admin.php?page=wc-admin&path=/product/{productId}, where {productId} is the Id of the product that you created in the previous step
4. Check that you can see the Gutenberg block editor and interact with it

### [Fix jQuery event being erased when element was replaced after saving attributes](https://href.li/?https://github.com/woocommerce/woocommerce/pull/37019) #37019
**_Slack Workflow: WooCommerce Admin Start Manage_**

### [Fix missing padding in some buttons in TT2 with WP 5.9 and 6.0](https://href.li/?https://github.com/woocommerce/woocommerce/pull/37018) #37018
**_Slack Workflow: WooCommerce Core_**

### [[36257 redux] Add menu_order sorting option to products widget](https://href.li/?https://github.com/woocommerce/woocommerce/pull/37002) #37002
**_Slack Workflow: WooCommerce Core_**

1. Make sure you use a [theme](https://wordpress.com/support/themes/changing-themes/) compatible with widgets, like `Storefront`
2. Head to `Appearance > Widgets`
3. Add a new `Legacy Widget` block and inside the widget, select `Product list`
4. Check apart from `Date`, `Price`, `Random` and `Sales`, you can also order by `Menu order`




--