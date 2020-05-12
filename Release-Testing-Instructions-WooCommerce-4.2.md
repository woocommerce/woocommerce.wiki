### WooCommerce Shipping Prompt

This simplifies WooCommerce Services Installation/Activation on order detail page for relevant sites.

Set up:

- Install WooCommerce 4.1+
- Set up site so prompt will appear:
    - WooCommerce Services plugin must **not** be installed
    - Install and activate Jetpack plugin and connect site to Jetpack
    - Set store address to the United State
    - Set store currency to U.S. dollars

To test:
- Create an order for a shippable product
- Open the order detail screen from orders list (WooCommerce > Orders)
- Prompt should appear

![](https://cldup.com/V3nf-V4Uwg.png)

- Prompt should be dismissible by pushing the 'x'
- Click `Create shipping label` to install/activate WooCommerce Services and open the shipping label purchase flow.