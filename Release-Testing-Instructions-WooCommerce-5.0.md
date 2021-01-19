WooCommerce 5.0 includes:

- [WooCommerce Admin Updates:](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-5.0#woocommerce-admin-updates)
- [WooCommerce Core Updates:](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-5.0#woocommerce-core-updates)
  - [Prevent duplicate new order email from being sent when changing order status](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-5.0#prevent-duplicate-new-order-email-from-being-sent-when-changing-order-status-28809)
  - [Fix incorrect product review count](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-5.0#fix-incorrect-product-review-count-28814)
  - [Add notice to deprecate old reports](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-5.0#add-notice-to-deprecate-old-reports-28799)
  - [Refactor Shipping Calculations](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-5.0#refactor-shipping-calculations-28558)
  - [Refactor Shipping Zones](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-5.0#refactor-shipping-zones-28801)
  - [Changing how we fetch featured extensions](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-5.0#changing-how-we-fetch-featured-extensions-28719)
  - [Ensure the orders status is reverted correctly when restoring it from trash](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-5.0#ensure-the-orders-status-is-reverted-correctly-when-restoring-it-from-trash-28690)
  - [Fix: Attributes on Edit Product page](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-5.0#ensure-the-orders-status-is-reverted-correctly-when-restoring-it-from-trash-28681)






## WooCommerce Admin Updates:

TBC

***

## WooCommerce Core Updates:

### Prevent duplicate new order email from being sent when changing order status [(28809)](https://github.com/woocommerce/woocommerce/pull/28809)


1. Go through checkout and use Direct bank transfer as payment gateway so the initial order status is `on-hold`.
2. Check your admin email and ensure you're seeing the `New Order` email to the admin.
3. Change the order status to `pending payment`. At this point there shouldn't be any emails sent.
4. Change the order status to `completed`.
5. Check your email and ensure the `New Order` email is not sent again.
6. Go back to the order and use the `Order Actions` to resend the new order notification.
7. Check your email and ensure now you see the `New Order` email come through.


### Fix incorrect product review count [(28814)](https://github.com/woocommerce/woocommerce/pull/28814)

1. Create a product.
1. Add a Comment to a product and Update the product.
1. Open the product at the front end and scroll down to the Reviews section.
1. Review count should update on the front end when a user adds a review from the WooCommerce dashboard.


### Add notice to deprecate old reports [(28799)](https://github.com/woocommerce/woocommerce/pull/28799)

1. Go to WooCommerce > Reports.
1. Ensure you're seeing a notice that the report is being replaced with links to documentation and the new analytics page.
1. Test that it appears throughout the pages in Reports.

### Refactoring Shipping Zones and Shipping Calculations

This are both changes that should not affect the functionality so we just want to exploratory test around the area of Shipping Zones and Shipping Calculations.

#### Refactor Shipping Zones [(28801)](https://github.com/woocommerce/woocommerce/pull/28801)

This is a change that should not affect the functionality so we just want to exploratory test around Shipping Zones.

More info on Shipping Zones here
https://docs.woocommerce.com/document/setting-up-shipping-zones/

#### Refactor Shipping Calculations [(28558)](https://github.com/woocommerce/woocommerce/pull/28558)

This is another change that should not affect the functionality so we just want to exploratory test around Shipping Calculations.
You will have needed to have setup Shipping Zones before testing.

Some scenarios to include
* If the package is not shippable, e.g. trying to ship to an invalid country, do not calculate rates.
* Trigger a recalculation of shipping for this package, e.g. changing shipping address, rates should update to reflect the new information.

### Changing how we fetch featured extensions [(28719)](https://github.com/woocommerce/woocommerce/pull/28719)

This is a change related to searching for extensions in WooCommerce > Extensions. We want to exploratory test around this.

Navigate to Extensions
More info: https://docs.woocommerce.com/document/woocommerce-menu-items/#section-7

![](https://cldup.com/-uJM9UA25Y.png)

Search for extensions without being connected to WooCommerce.com
Search for extensions when connected to WooCommerce.com
Info on connecting to WooCommerce.com: https://docs.woocommerce.com/document/managing-woocommerce-com-subscriptions/#connect-and-activate

### Ensure the orders status is reverted correctly when restoring it from trash [(28690)](https://github.com/woocommerce/woocommerce/pull/28690)

1. Create a simple product
2. Create an order
3. Make order as complete
4. Trash order
5. Restore order, it should be complete (not draft).

Also:

1. Create a product
2. Publish it
3. Trash it
4. Restore it
5. It should now be published, instead of draft.

### Fix: Attributes on Edit Product page [(28681)](https://github.com/woocommerce/woocommerce/pull/28681)

1. Create a new product and go to the Attributes tab and add an attribute from the existing attributes.
2. Select all attributes item by pressing the "Select all" button
3. Press the "Select none" button to remove them.
4. Again try to select all attributes items by pressing the "Select all" button and make sure they all are selected just like before in step 2.

