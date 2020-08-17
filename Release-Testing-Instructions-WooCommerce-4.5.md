WooCommerce 4.5 includes: 

- [Feature 1](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.5#feature-1)
- [Feature 2](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.5#feature-2)
- [Feature 3](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.5#feature-3)
- [Notable Bug Fixes](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.5#notable-bug-fixes)

***

## Feature 1

Instructions to be added here. 

***

## Feature 2

Instructions to be added here. 

***

## Feature 3

Instructions to be added here. 

***

## Notable Bug Fixes

**Bug 1: Coupon usage should be possible if canceling payment via the originally selected payment method.**  

To test:

- Create a coupon (for example, `test-30`) that gives 30% discount to the customer:

![](https://cldup.com/RQ2PaznCRW.jpg)

- Set the usage limit to 1 per coupon and 1 per user:

![](https://cldup.com/rFgWZwzPpy.jpg)

- Enable `PayPal` and `Cash on delivery` payment methods (you don't need to set up PayPal for the purpose of testing this bug. The fact that it is enabled is enough):

![](https://cldup.com/du_FGuaUmH.jpg)

- At the front-end of the site, add the product to cart and apply a coupon:

![](https://cldup.com/6qPpziL1da.jpg)

- Move on to the Checkout page. The coupon should still be there. Click on `Proceed to PayPal` for payment:

![](https://cldup.com/NO1yQahOVW.jpg)

- On the PayPal login page, cancel proceeding and go back to the site:

![](https://cldup.com/tZTlKmAyru.jpg)

- You should be redirected back to the Cart page. Verify that the coupon still exists in your cart and that if you checkout successfully (either with `PayPal` if you had it set up, or another payment method such as `Cash on delivery`), the coupon is still applied.

- Verify that after using the coupon successfully, the usage restrictions are still enforced. You should not be able to use the coupon a second time.