WooCommerce 6.7 includes:
- [WooCommerce Core Updates](#woocommerce-core-updates)

---

## WooCommerce Core Updates




###  Interactive Walkthrough - Spotlight Tour ([#33452](https://github.com/woocommerce/woocommerce/pull/33452), [#33268](https://github.com/woocommerce/woocommerce/pull/33268), [#33395](https://github.com/woocommerce/woocommerce/pull/33395), [#33448](https://github.com/woocommerce/woocommerce/pull/33448), [#33400](https://github.com/woocommerce/woocommerce/pull/33400)))
**_Workflow: WooCommerce Core_**


1. Start with a fresh install of WooCommerce
2. Install and activate the latest [WooCommerce Test Helper plugin](https://github.com/woocommerce/woocommerce-admin-test-helper/releases/tag/v0.7.6)

**Scenario 1: Spotlight tour is shown when adding a new physical product from template**
1. Enable experimental-product-tour feature flag via WooCommerce Admin Test Helper
2. Go to Woocommerce > Home
3. Click Add my products task
4. Select "Start with a template"
5. Select "Physical product"
6. Confirm spotlight tour is shown with the following features.
7. The number of steps is always visible.
8. The number of steps is reduced to 8.
9. The page scrolls up and down automatically based on the information highlighted.
10. Complete the step tour
11. Click the "Enable guided mode" button
12. Observe that the tour is shown again.
13. Create another product with another product type
14. Observe that the "Enable guided mode" button is NOT displayed.


**Scenario 2: Spotlight tour follows the referenced element even when it moves or resizes**
1. Enable experimental-product-tour feature flag via WooCommerce Admin Test Helper
2. Go to Woocommerce > Home
3. Click Add my products task
4. Select "Start with a template"
5. Select "Physical product"
6. Once the spotlight tour has started, open your browser console and enter the following snippet to move the product title in the UI:
```
document.querySelector("input.wp-tour-kit-spotlit").parentElement.insertBefore(document.createElement("p", "a"), document.querySelector("input.wp-tour-kit-spotlit"))
```
7. Check that the spotlight follows the "product title" field even though it was moved
8. Continue the walkthrough until you reach the "description" field, then enter a big text so that it exceeds the default element size
9. Check that the spotlight is resized to be aligned with the "description" field
Note: please find a [recording](https://user-images.githubusercontent.com/27843274/174014964-983b908b-8482-4852-ba73-da6c2e808780.mp4) to get a better understanding of the behaviour of this change.


**Scenario 3: Events are tracked successfully when creating a product from template using the previous walkthrough**
1. **Without** enabling the `woocommerce_products_tour` experiment
2. Open your browser console and make sure tracking is enabled
3. Enable tracking debugging with `localStorage.setItem( 'debug', 'wc-admin:*' )`
4. Go to WooCommerce > Home > Add my products > Start with a template > Physical product
5. Observe `wcadmin_walkthrough_product_view` track with props `{ spotlight: no, product_template: physical }`
6. Click on `dismiss` button, observe `wcadmin_walkthrough_product_dismissed` with props `{ step_name: 'old-product-name' }`
7. Refresh the browser to get the walkthrough again
8. Click on `Next` until finish
9. Observe `wcadmin_walkthrough_product_completed` track


**Scenario 4: Spotlight tour is shown again after skipping it and reloading the page**
1. Go to Tools > WCA Test Helper > Features
2. Enable experimental-product-tour
3. Go to Tools > WCA Test Helper > Experiments
4. Add woocommerce_products_tour to treatment
5. Go to WooCommerce > Home > Add my products > Start with a template > Physical product
6. Observe that spotlight tour is displayed and dismiss it.
7. Switch to the text tab for product description
8. Reload the page
9. Observe that spotlight tour is displayed again
10. Click "next" button
11. Switch to the Visual tab
12. Observe that the spotlight tour is still shown and no typeError is shown in dev tools.


**Scenario 5: Events are tracked successfully when creating a product from template using the new walkthrough (spotlight tour)**
1. Enable `experimental-product-tour`
2. Go to Tools > WCA Test Helper > Experiments
3. Add `woocommerce_products_tour` to treatment
4. Go to WooCommerce > Home > Add my products > Start with a template > Physical product
5. Observe `wcadmin_walkthrough_product_view` track with props `{ spotlight: yes, product_template: physical }`
6. Click on `x` button, observe `wcadmin_walkthrough_product_dismissed` with props `{ step_name: 'product-name' }`
7. Click on "Enable guided mode", observe `wcadmin_walkthrough_product_enable_button_click` track
8. Click on `Next`, observe `wcadmin_walkthrough_product_step_completed` with props `{ step_name: 'product-name', added_info: 'no' }`
9. Type in something to the product description and click on `Next`
10. Observe `wcadmin_walkthrough_product_step_completed` with props `{ step_name: 'product-description', added_info: 'yes' }`
11. Click on `Next` until finish
12. Observe `wcadmin_walkthrough_product_completed` track


