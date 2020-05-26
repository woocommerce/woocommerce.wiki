WooCommerce 4.2 includes: 

- Updates to the existing feature: [WooCommerce Admin](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.2#woocommerce-admin)
- Enhancements:
  - [Ghana Address Fields](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.2#ghana-address-fields)
  - [Mozambique Address Fields](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.2#mozambique-address-fields)
- Features introduced earlier than 4.2 that we want to test in further in 4.2: 
  - [WooCommerce Payments](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.2#woocommerce-payments)
  - [WooCommerce Shipping Prompt](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.2#woocommerce-shipping-prompt)
- Other:
  - [The Storefront theme is aligning its 2.5.7 release with WooCommerce 4.2](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.2#storefront)
***

## WooCommerce Admin

### Regression Tests

In 4.2 the main updates to WooCommerce Admin are backend changes so we are mainly concerned with any regressions to existing functionality.

Therefore we would like to do some testing in 4.2 around the following areas and make sure everything still loads as it should ok.

* Onboarding Wizard - We can use [the same steps as for the testing in 4.1](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.1#new-onboarding-experience) but using 4.2
* WooCommerce Dashboard - We can use [the same steps as for the testing in 4.0](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.0#-woocommerce--dashboard) but using 4.2
* Analytics - We can use [the same steps as for the testing in 4.0](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.0#-analytics) but using 4.2
* Marketplace Hub - We can use [the same steps as for the testing in 4.1](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.1#new-marketing-hub)  but using 4.2

### Onboarding Jetpack Connection Flow Test

In 4.2 we will be adding back in the flow to connect a WooCommerce site to Jetpack at the end of the onboarding wizard.

To setup properly for this test, **please be sure to do the following**:

- If Jetpack is installed, please disconnect and deactivate the plugin. For instructions on how to disconnect Jetpack from WordPress.com please see [this page](https://jetpack.com/support/disconnect-jetpack-sites/) and the section titled *Disconnect an active Jetpack site, using wp-admin.*
- If WooCommerce Services is installed, please deactivate it.

#### Flow 1: Skip Jetpack/WooCommerce Services Install
1. Launch the Onboarding Wizard by visiting `wp-admin/admin.php?page=wc-admin&reset_profiler=1`
2. Be sure to use a US-based address, and do not click "CBD" on the industries page. But otherwise select any options you please.
3. After selecting a theme, you should see the following screen:

![](https://cldup.com/spFFHOzjfx-3000x3000.png)

4. Click "No thanks"
5. Verify you are directed to the dashboard and the setup checklist is shown:

![](https://cldup.com/8xsMiSrkSi-3000x3000.png)

#### Flow 2: Jetpack Connection 

Verify you have reset your test site and Jetpack and WooCommerce Services are not active. 

1. Repeat steps 1-3 above, but on the Jetpack and WooCommerce Services screen, click "Yes please!"
2. This flow will redirect you to WordPress.com and depending on your session, you will either need to create a new WordPress.com account, or proceed with the one you are already logged in with.

Please note that sometimes the initial connection will fail, and you will be shown a retry box on the following screen, just click retry, and there is no need to report this sort of issue:

![](https://cldup.com/icK_gh9gbD-2000x2000.png)

3. Once you see a screen like the above, click "Approve", and verify you are redirected back to the WooCommerce Dashboard with the setup checklist shown.

### Onboarding Tracks Opt In/Out Test

1. Open your browser's developer tools ([Chrome Instructions](https://developers.google.com/web/tools/chrome-devtools/open#chrome), [Safari Instructions](https://support.apple.com/en-gb/guide/safari/sfri20948/mac)) and open the network tab and search for `t.gif`

![](https://cldup.com/qE-kgl5OeM.png)

2. After filing in store details on the first of the Onboarding Wizard, you will see this confirmation modal.

![](https://cldup.com/ymKGwtACGC.png)

3. Continue on and check that no further requests for t.gif are made after the checkbox is unticked.

4. Also check that requests for t.gif ARE made after the checkbox is ticked.


***

## Ghana Address Fields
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

## Mozambique Address Fields
In 4.2 we made some changes for addresses in Mozambique adding the Provinces.

Add a product to your cart and go to checkout.

Select Ghana as your Country/Region on the checkout billing details.

You should see a list of Mozambique Provinces appear.
![](https://cldup.com/COvJV5naRM.png)

Please test around this.

An example Mozambique address if needed
`12345 Av. Marginal, Maputo, Maputo, Mozambique`

***


## WooCommerce Payments

### Setting up test mode
- Create a new site, and activate and connect Jetpack
- Follow the instructions here to enable WooCommerce Payments Developer Mode https://docs.woocommerce.com/document/payments/testing/dev-mode/#section-1 
  - As an alternative to editing wp-config.php, the line can be added in a new snippet after installing and activating the “Code Snippets” plugin
- Follow the instructions here to confirm Developer Mode is active and set up a test account https://docs.woocommerce.com/document/payments/testing/dev-mode/#section-3
  - Note: You cannot re-use a site for this. It must be a fresh site. Once established, WooCommerce Payments account information is hard-wired to a site on Automattic servers. While it is possible to break that connection, it requires a manual step by Automattic engineers.

### Reviewing Settings, Completing Purchases
- Navigate to wp-admin > Payments > Settings
- Verify you can toggle Enable WooCommerce Payments to off.
  - Verify after doing so that WooCommerce Payments is no longer available as a payment option on checkout
- Verify you can toggle Enable WooCommerce Payments to on.
  - Verify after doing so that WooCommerce Payments is again available in checkout. In checkout, WooCommerce Payments appears as follows:
![](https://cldup.com/B_t-9KBpve.png)
- Verify that the View and edit account details link takes you to a hosted account details page on stripe.com and that it includes a return link (in the header) to your site settings
- Verify that your Account status is presented and shows all is complete
![](https://cldup.com/zSPklvCx2B.png)
- With Manual capture unchecked (the default), complete a test purchase using WooCommerce Payments. Toggle Manual Capture to checked and complete another purchase. Toggle it back to Manual Capture unchecked.
- For a test card, use 4242 4242 4242 4242 with exp 12/23 and CVC 123
- You’ll validate that the transactions were captured vs authorized in a later test.

### Viewing All Transactions, A Specific Transaction
- Navigate to wp-admin > Payments > Transactions
- Verify you see your test purchases in the list, except for any authorization only orders which should NOT appear (yet)
![](https://cldup.com/k1p_x0BOn3.png)
- Navigate to wp-admin > WooCommerce > Orders
- Capture the funds for the authorization only order (for that order, under Order Options, choose Capture Charge and then Update) 
![](https://cldup.com/VP01tYJsOt.png) should update to ![](https://cldup.com/o0OlIWD8lo.png)
- Navigate to wp-admin > Payments > Transactions
- Verify you see your test purchases in the list, including the order you just captured
![](https://cldup.com/EN9nLUmZVA.png)
  - Click anywhere on any transaction row (except the Deposit details link) and verify you can view details for it, e.g. ![](https://cldup.com/qfotzdHl4G.png)


### Completing a Purchase That Results in a Dispute
- Repeat checkout as above, but use test card 4000 0000 0000 0259 12/23 123 to have the transaction immediately flagged as fraudulent
- Navigate to wp-admin > Payments > Disputes and ensure the transaction appears there
![](https://cldup.com/hydxB65Ozz.png)

### Viewing All Disputes, A Specific Dispute
- Repeat the above transaction if desired to get more disputes in the list view
- Verify you can click anywhere on a dispute row (except the order number link) to navigate to a detail view, e.g ![](https://cldup.com/7PK0uYSC4j.png)

### Accepting a dispute
- Verify you can click the Accept dispute button to accept the dispute and that the status is updated to “Lost” in the list, e.g.: ![](https://cldup.com/nJRbTCSfDM.png)

### Challenging a dispute
- Repeat the process above as needed to get another disputed transaction to work with. This time click on the Challenge dispute button to see the evidence form, e.g. ![](https://cldup.com/LTrxi45kAE.png)
- Complete the form. If you enter “winning_evidence” here, you’ll win the dispute: ![](https://cldup.com/_zB0jrAKdw.png)
- Won disputes look like this: ![](https://cldup.com/j10fBn3OGX.png)
- If you enter “losing_evidence” instead, you’ll lose the dispute

### Viewing All Deposits, A Specific Deposit
- Navigate to wp-admin > Payments > Deposits
- Ensure you see a list of deposits (you should have at least one) ![](https://cldup.com/YOhtZi5Vrb.png)
- Verify you can click anywhere on a deposit row to see details for that deposit ![](https://cldup.com/e5Sl7MMzhC.png)

***

## WooCommerce Shipping Prompt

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

***

## Storefront
Instructions can be found here [here on the Storefront wiki](https://github.com/woocommerce/storefront/wiki/Release-testing-instructions:-Storefront-2.5.7)
