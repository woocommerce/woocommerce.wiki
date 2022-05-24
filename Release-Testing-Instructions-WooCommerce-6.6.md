WooCommerce 6.6 includes:

- [WooCommerce Core Updates](#woocommerce-core-updates)

---

## WooCommerce Core Updates

###  Payments Banner in Settings experiment ([#32662](https://github.com/woocommerce/woocommerce/pull/32662), [#32697](https://github.com/woocommerce/woocommerce/pull/32697), [#33066](https://github.com/woocommerce/woocommerce/pull/33066)))

1. Start with a fresh install of WooCommerce
2. Install and activate the latest [WooCommerce Test Helper plugin](https://github.com/woocommerce/woocommerce-admin-test-helper/releases/tag/v0.7.1)

**Scenario 1 WCPay eligible and WCPay not installed -> Should not see the banner**
1. Navigate to WooCommerce > Settings and Set the store country to an eligible WooCommerce Payments country, such as United States. (List of eligible countries here https://woocommerce.com/document/payments/countries/#section-1).
1. Navigate to WooCommerce > Settings and click Payments tab to trigger the experiment check and populate it into our helper plugin.
1. Navigate to **Tools > WCA Test Helper > Experiments** and toggle 'woocommerce_payments_settings_banner_2022_*' to control
1. Go back to WooCommerce > Settings > Payments tab.
1. WCPay eligible and WCPay not installed -> Should not see the banner
![](https://user-images.githubusercontent.com/27843274/164360930-dc67b527-6ae7-4a1f-9bc7-f1b773da7518.png)


**Scenario 2 WCPay ineligible and/or WCPay not installed -> Should not see the banner**
1. Navigate to WooCommerce > Settings and Set the store country to an ineligible WooCommerce Payments country, such as Norway. (List of eligible countries here [https://woocommerce.com/document/payments/countries/#section-1](https://woocommerce.com/document/payments/countries/#section-1)).
1. Navigate to WooCommerce > Settings and click Payments tab to trigger the experiment check and populate it into our helper plugin.
1. Navigate to **Tools > WCA Test Helper > Experiments** and toggle 'woocommerce_payments_settings_banner_2022_*' to control
1. Go back to WooCommerce > Settings > Payments tab.
1. WCPay ineligible and/or WCPay not installed -> Should not see the banner

**Scenario 3 WCPay eligible and WCPay installed but setup incomplete and assigned to 'control' -> Should not see the banner**
1. Navigate to WooCommerce > Settings and Set the store country to an eligible WooCommerce Payments country, such as United States. (List of eligible countries here https://woocommerce.com/document/payments/countries/#section-1).
1. Navigate to WooCommerce > Settings and click Payments tab to trigger the experiment check and populate it into our helper plugin.
1. Navigate to **Tools > WCA Test Helper > Experiments** and toggle 'woocommerce_payments_settings_banner_2022_*' to control
1. Install and activate the WooCommerce Payments plugin directly using the WordPress plugin screen.
1. Go back to WooCommerce > Settings > Payments tab.
1. WCPay eligible and WCPay installed but setup incomplete and assigned to 'control' -> Should not see the banner

**Scenario 4 WCPay eligible and WCPay installed but setup incomplete and assigned to 'treatment' -> Should see the banner**
1. Navigate to WooCommerce > Settings and Set the store country to an eligible WooCommerce Payments country, such as United States. (List of eligible countries here https://woocommerce.com/document/payments/countries/#section-1).
1. Navigate to WooCommerce > Settings and click Payments tab to trigger the experiment check and populate it into our helper plugin.
1. Navigate to **Tools > WCA Test Helper > Experiments** and toggle 'woocommerce_payments_settings_banner_2022_*' to treatment
1. Install and activate the WooCommerce Payments plugin directly using the WordPress plugin screen.
1. Go back to WooCommerce > Settings > Payments tab.
1. WCPay eligible and WCPay installed but setup incomplete and assigned to 'treatment' -> Should see the banner
![](https://user-images.githubusercontent.com/27843274/164361604-0bb67e2a-b1fc-44bb-9f69-bfd1591e5d46.png)

**Scenario 5 WCPay eligible and WCPay installed but setup incomplete and assigned to 'treatment' -> Should see the banner -> Skip payment welcome screen**
1. Navigate to WooCommerce > Settings and Set the store country to an eligible WooCommerce Payments country, such as United States. (List of eligible countries here https://woocommerce.com/document/payments/countries/#section-1).
1. Navigate to WooCommerce > Settings and click Payments tab to trigger the experiment check and populate it into our helper plugin.
1. Navigate to **Tools > WCA Test Helper > Experiments** and toggle 'woocommerce_payments_settings_banner_2022_*' to treatment
1. Install and activate the WooCommerce Payments plugin directly using the WordPress plugin screen.
1. Go back to WooCommerce > Settings > Payments tab.
1. WCPay eligible and WCPay installed but setup incomplete and assigned to 'treatment' -> Should see the banner
1. Click WCPay "Get Started" button in the banner
1. Confirm the button redirects you to the WC Pay connect page.
1. Go back and Click WCPay "Get Started" button in the payments table
1. Confirm the button also redirects you to the WC Pay connect page.
![](https://user-images.githubusercontent.com/4344253/168941758-75efa180-5d6d-48bb-8b56-2b69b111f18b.png)


**Scenario 6 WCPay eligible and WCPay installed and setup completed and assigned to 'treatment' -> Should not see the banner**
1. Navigate to WooCommerce > Settings and Set the store country to an eligible WooCommerce Payments country, such as United States. (List of eligible countries here https://woocommerce.com/document/payments/countries/#section-1).
1. Navigate to WooCommerce > Settings and click Payments tab to trigger the experiment check and populate it into our helper plugin.
1. Navigate to **Tools > WCA Test Helper > Experiments** and toggle 'woocommerce_payments_settings_banner_2022_*' to treatment
1. Install and activate the WooCommerce Payments plugin directly using the WordPress plugin screen. Complete the setup for WooCommerce Payments ([Developer mode information here](https://github.com/Automattic/woocommerce-payments/wiki/Resources-for-testing-WC-Payments))
1. Go back to WooCommerce > Settings > Payments tab.
1. WCPay eligible and WCPay installed and setup completed and assigned to 'treatment' -> Should not see the banner

### Change wcpay task display logic [#32923](https://github.com/woocommerce/woocommerce/pull/32923)


**Display the wcpay task when WooCommerce Payments is installed during the OBW**

1.  Use a fresh site
2. Choose a supported country like US in the `Store Details` step
3. Install WooCommerce Payments in the Business Details / Free Features step.
4. Go to `Woocommerce > Home`
5. Observe that `Get paid with WooCommerce Payments` task is displayed

**Display the wcpay task when WooCommerce Payments is installed via Plugins > Add New**

1.  Use a fresh site
2. Choose a supported country like US in the `Store Details` step
3. **Uncheck** WooCommerce Payments in the Business Details / Free Features step.
4. Install `WooCommerce Payments` via `Plugins > Add New`
5. Go to `Woocommerce > Home`
6. Observe that `Get paid with WooCommerce Payments` task is displayed

**Do not display the wcpay task when task list has been completed**

1.  Use a fresh site
2. Choose a supported country like US in the `Store Details` step
3. **Uncheck** WooCommerce Payments in the Business Details / Free Features step.
4. Go to `Woocommerce > Home`
5. Complete all tasks
6. Install `WooCommerce Payments` via `Plugins > Add New`
7. Go to `Woocommerce > Home`
8. Observe that `Get paid with WooCommerce Payments` task is **NOT** displayed

### Product Task experiment ([#32941](https://github.com/woocommerce/woocommerce/pull/32941), [#32973](https://github.com/woocommerce/woocommerce/pull/32973), [#32801](https://github.com/woocommerce/woocommerce/pull/32801), [#32779](https://github.com/woocommerce/woocommerce/pull/32779))

*Prerequisite*
1. Start with a fresh install of WooCommerce
1. Install and activate the latest [WooCommerce Test Helper plugin](https://github.com/woocommerce/woocommerce-admin-test-helper/releases/tag/v0.7.1)
1. Skip OBW
1. Navigate to **Tools > WCA Test Helper > Experiments** and toggle 'experimental-products-task', 'experimental-import-products-task' and 'experimental-fashion-sample-products' to treatment
1. Make sure your site has woocommerce_allow_tracking option set to yes

**Test no notice on the empty Products page**
1. Make sure debug is enabled or use query monitor
1. Go to the Products page
1. Observe No error/warning notices

**Testing control**
1. Navigate to WooCommerce > Home
2. Go to "Add products" task
3. Observe the old products task is displayed

**Testing card layout**
1. Go to `Tools > WCA Test Helper > Experiments`
1. Enable treatment for `woocommerce_products_task_layout_card`
1. Navigate to WooCommerce > Home
1. Go to "Add products" task
1. Observe new products task with card layout
![](https://user-images.githubusercontent.com/4344253/165481629-7f831851-a25f-41dc-a70d-45f6751df924.png)
1. Add a new product from the available templates Physical product, Digital product, Variable product, Grouped product, External product.

**Testing stacked layout**
1. Go to `Tools > WCA Test Helper > Experiments`
1. Enable treatment for `woocommerce_products_task_layout_stacked` and disable `woocommerce_products_task_layout_card` if required
1. Navigate to WooCommerce > Home
1. Go to "Add products" task
1. Observe new products task with stacked layout
![](https://user-images.githubusercontent.com/4344253/165283701-c382e9da-4fbf-415b-a85b-0e616d35165b.png)
1. Add a new product from the available templates Physical product, Digital product, Variable product, Grouped product, External product.

### Add experimental import products task ([#32835](https://github.com/woocommerce/woocommerce/pull/32835), [#33047](https://github.com/woocommerce/woocommerce/pull/33047))

1. Start with a fresh install of WooCommerce
1. Install and activate the latest [WooCommerce Test Helper plugin]
(https://github.com/woocommerce/woocommerce-admin-test-helper/releases/tag/v0.7.1)
1. Navigate to **Tools > WCA Test Helper > Experiments** and toggle 'experimental-products-task', 'experimental-import-products-task' and 'experimental-fashion-sample-products' to treatment
1. Make sure your site has woocommerce_allow_tracking option set to yes
1. Start OBW.
1. Choose Yes, on another platform in the Business Details step.
1. Navigate to WoocCommerce -> Home and click Add my products
1. You should see the new Import your products
![](https://user-images.githubusercontent.com/4723145/166078939-a5883048-ad4b-47da-94a4-fa319ac0a259.jpg)
1. Check the options work ok

### Add experimental sample products task ([#32960](https://github.com/woocommerce/woocommerce/pull/32960), [#32977](https://github.com/woocommerce/woocommerce/pull/32977), [#32815](https://github.com/woocommerce/woocommerce/pull/32815))


*Prerequisite*
1. Start with a fresh install of WooCommerce
1. Install and activate the latest [WooCommerce Test Helper plugin](https://github.com/woocommerce/woocommerce-admin-test-helper/releases/tag/v0.7.1)
1. Skip OBW
1. Navigate to **Tools > WCA Test Helper > Experiments** and toggle 'experimental-products-task'and 'experimental-import-products-task' to treatment
1. Make sure your site has woocommerce_allow_tracking option set to yes


**Testing old sample import if not treatment**
1. Install `WooCommerce Admin Test Helper`
4. Go to `Tools > WCA Test Helper > Experiments`
2. Disable both `woocommerce_products_task_layout_stacked` and `woocommerce_products_task_layout_card` for both frontend and backend experiment
3. Make sure there are no products in store (if there are in trash, empty them)
1. Go to appearance task `/wp-admin/admin.php?page=wc-admin&task=appearance`
2. Click on "Import products" button
4. Go to Products page
6. Observe 18 products are imported

**Testing sample import under treatment**
1. Go to `Tools > WCA Test Helper > Experiments`
1. Enable treatment for either `woocommerce_products_task_layout_stacked` or `woocommerce_products_task_layout_card` **for backend and frontend**
1. Trash all products & empty trash
2. Go to Products task
3. Click on "Load sample products"
4. Observe 9 products are imported


**Testing fashion sample import under treatment**
1. Go to `Tools > WCA Test Helper > Experiments`
1. Enable treatment for either `woocommerce_products_task_layout_stacked` or `woocommerce_products_task_layout_card` **for backend and frontend**
1. Enable `experimental-fashion-sample-products`
1. Trash all products & empty trash
2. Go to Products task
3. Click on "Load sample products"
4. Observe 9 fashion products are imported
