This document is in progress. 

WooCommerce 4.2 includes the following new features:

* Ghana Address Fields
* Mozambique Address Fields

WooCommerce 4.2 includes updates to the existing feature:

* WooCommerce Admin

Features introduced earlier than 4.2 that we want to test in further in 4.2

* WooCommerce Shipping Prompt
* WooCommerce Payments



### Ghana Address Fields


### Mozambique Address Fields


### WooCommerce Shipping Prompt

This simplifies WooCommerce Services Installation/Activation on order detail page for relevant sites.

Set up:

- Install WooCommerce 4.1+
- Set up site so prompt will appear:
    - WooCommerce Services plugin must **not** be installed
    - Install and activate Jetpack plugin and connect site to Jetpack
    - Set store address to the United States 
      - (for example: Automattic Inc.
60 29th Street #343
San Francisco, CA 94110
United States of America)
    - Set store currency to U.S. dollars

To test:
- Create an order for a shippable product
- Open the order detail screen from orders list (WooCommerce > Orders)
- Prompt should appear

![](https://cldup.com/V3nf-V4Uwg.png)

- Prompt should be dismissible by pushing the 'x'
- Click `Create shipping label` to install/activate WooCommerce Services and open the shipping label purchase flow.

### WooCommerce Admin

### WooCommerce Payments