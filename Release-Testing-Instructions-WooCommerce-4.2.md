WooCommerce 4.2 includes: 

- Updates to the existing feature: [WooCommerce Admin](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.2#woocommerce-admin)
- Enhancements:
  - [Ghana Address Fields](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.2#ghana-address-fields)
  - [Mozambique Address Fields](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.2#mozambique-address-fields)
- A feature introduced earlier than 4.2 that we want to test in further in 4.2: [WooCommerce Shipping Prompt](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.2#woocommerce-shipping-prompt)

***

### WooCommerce Admin
In 4.2 the main updates to WooCommerce Admin are backend changes so we are mainly concerned with any regressions to existing functionality.

Therefore we would like to do some testing in 4.2 around the following areas and make sure everything still loads as it should ok.

#### Onboarding Jetpack Connection Flow Test

In 4.2 we will be adding back in the flow to connect a WooCommerce site to Jetpack at the end of the onboarding wizard.

To setup properly for this test, **please be sure to do the following**:

- If Jetpack is installed, please disconnect and deactivate the plugin. For instructions on how to disconnect Jetpack from WordPress.com please see [this page](https://jetpack.com/support/disconnect-jetpack-sites/) and the section titled *Disconnect an active Jetpack site, using wp-admin.*
- If WooCommerce Services is installed, please deactivate it.

##### Flow 1: Skip Jetpack/WooCommerce Services Install
1. Launch the Onboarding Wizard by visiting `wp-admin/admin.php?page=wc-admin&reset_profiler=1`
2. Be sure to use a US-based address, and do not click "CBD" on the industries page. But otherwise select any options you please.
3. After selecting a theme, you should see the following screen:

![](https://cldup.com/spFFHOzjfx-3000x3000.png)

4. Click "No thanks"
5. Verify you are directed to the dashboard and the setup checklist is shown:

![](https://cldup.com/8xsMiSrkSi-3000x3000.png)

##### Flow 2: Jetpack Connection 

Verify you have reset your test site and Jetpack and WooCommerce Services are not active. 

1. Repeat steps 1-3 above, but on the Jetpack and WooCommerce Services screen, click "Yes please!"
2. This flow will redirect you to WordPress.com and depending on your session, you will either need to create a new WordPress.com account, or proceed with the one you are already logged in with.

Please note that sometimes the initial connection will fail, and you will be shown a retry box on the following screen, just click retry, and there is no need to report this sort of issue:

![](https://cldup.com/icK_gh9gbD-2000x2000.png)

3. Once you see a screen like the above, click "Approve", and verify you are redirected back to the WooCommerce Dashboard with the setup checklist shown.

#### Onboarding Tracks Opt In/Out Test

1. Open the network tab and search for `t.gif`

![](https://cldup.com/qE-kgl5OeM.png)

2. After filing in store details on the first of the Onboarding Wizard, you will see this confirmation modal.

![](https://cldup.com/ymKGwtACGC.png)

3. Continue on and check that no further requests for t.gif are made after the checkbox is unticked.

4. Also check that requests for t.gif ARE made after the checkbox is ticked.

#### Other Tests

* Onboarding Wizard - We can use [the same steps as for the testing in 4.1](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.1#new-onboarding-experience) but using 4.2
* WooCommerce Dashboard - We can use [the same steps as for the testing in 4.0](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.0#-woocommerce--dashboard) but using 4.2
* Analytics - We can use [the same steps as for the testing in 4.0](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.0#-analytics) but using 4.2
* Marketplace Hub - We can use [the same steps as for the testing in 4.1](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.1#new-marketing-hub)  but using 4.2

***

### Ghana Address Fields
In 4.2 we made some changes for addresses in Ghana adding the Regions and making the Postcode / Zip optional.

Add a product to your cart and go to checkout.

Select Ghana as your Country/Region on the checkout billing details.

You should see a list of Ghana Regions appear

![](https://cldup.com/7A_f8YLq2i.png)

You should also see the Postcode / Zip field become optional.

![](https://cldup.com/wGr1DynL8j.png)

Please test around this.

An example Ghana address if needed
`1234 Quartey Papafio Ave, Accra, Greater Accra, Ghana`

***

### Mozambique Address Fields
In 4.2 we made some changes for addresses in Mozambique adding the Provinces.

Add a product to your cart and go to checkout.

Select Ghana as your Country/Region on the checkout billing details.

You should see a list of Mozambique Provinces appear.
![](https://cldup.com/COvJV5naRM.png)

Please test around this.

An example Mozambique address if needed
`12345 Av. Marginal, Maputo, Maputo, Mozambique`

***

### WooCommerce Shipping Prompt

This simplifies WooCommerce Services Installation/Activation on order detail page for relevant sites.

Set up:

- Install WooCommerce 4.1+
- Set up site so prompt will appear:
    - WooCommerce Services plugin must **not** be installed
    - Install and activate Jetpack plugin and connect site to Jetpack
    - Set store address to the United States 
      - (for example: `Automattic Inc.`
`60 29th Street #343`
`San Francisco, CA 94110`
`United States of America`)
    - Set store currency to U.S. dollars

To test:
- Create an order for a shippable product
- Open the order detail screen from orders list (WooCommerce > Orders)
- Prompt should appear

![](https://cldup.com/V3nf-V4Uwg.png)

- Prompt should be dismissible by pushing the 'x'
- Click `Create shipping label` to install/activate WooCommerce Services and open the shipping label purchase flow.

<!-- WC Payments Instructions Hidden until RC  -->
<!--
### WooCommerce Payments
Instructions to follow for 
* Setting up test mode
* Settings
* Completing a purchase
* Disputes
* Deposits 
-->

<!-- Storefront Instructions Hidden until RC  -->
<!--
### Storefront
Instructions to follow 
-->
