_This document is in progress._

WooCommerce 4.2 includes the following new features:

* [Ghana Address Fields](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.2#ghana-address-fields)
* [Mozambique Address Fields](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.2#mozambique-address-fields)

WooCommerce 4.2 includes updates to the existing feature:

* [WooCommerce Admin](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.2#woocommerce-admin)

Features introduced earlier than 4.2 that we want to test in further in 4.2

* [WooCommerce Shipping Prompt]()
* [WooCommerce Payments]()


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

### Mozambique Address Fields
In 4.2 we made some changes for addresses in Mozambique adding the Provinces.

Add a product to your cart and go to checkout.

Select Ghana as your Country/Region on the checkout billing details.

You should see a list of Mozambique Provinces appear.
![](https://cldup.com/COvJV5naRM.png)

Please test around this.

An example Mozambique address if needed
`12345 Av. Marginal, Maputo, Maputo, Mozambique`


### WooCommerce Admin
In 4.2 the main updates to WooCommerce Admin are backend changes so we are mainly concerned with any regressions to existing functionality.

Therefore we would like to do some testing in 4.2 around the following areas and make sure everything still loads as it should ok.

* Onboarding Wizard - We can use the same steps as for the testing in 4.1 but using 4.2 [https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.1#new-onboarding-experience](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.1#new-onboarding-experience)
* WooCommerce Dashboard - We can use the same steps as for the testing in 4.0 but using 4.2
[https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.0#-woocommerce--dashboard](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.0#-woocommerce--dashboard)
* Analytics - We can use the same steps as for the testing in 4.0 but using 4.2
[https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.0#-analytics](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.0#-analytics)
* Marketplace Hub - We can use the same steps as for the testing in 4.1 **except for the section "3. Google Ads for WooCommerce"** but using 4.2
[https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.1#new-marketing-hub](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.1#new-marketing-hub)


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

### WooCommerce Payments
Instructions to follow for 
* Setting up test mode
* Settings
* Completing a purchase
* Disputes
* Deposits 