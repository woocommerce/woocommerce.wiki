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
