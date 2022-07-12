WooCommerce 6.8 includes:
- [WooCommerce Blocks Updates](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-6.8#woocommerce-blocks-updates)
- [WooCommerce Core Updates](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-6.8#woocommerce-core-updates)

## WooCommerce Blocks Updates:

### Blocks Release 8.0.0: ([download](https://github.com/woocommerce/woocommerce-blocks/releases/download/v8.0.0/woo-gutenberg-products-block.zip))

#### Enhancements: 

##### Make form components require onChange and have a default value. (https://github.com/woocommerce/woocommerce-blocks/pull/6636)

1. Create a new page with `All Products block`, `Filter Products By Price Block` and `Filter Products By Attribute Block`.
2. Go to the `All Products` page, ensure you're able to sort products and filter products by price and attribute.
3. Add a product to the cart.
4. Go to the `Checkout block` page.
5. Ensure you're able to use radio controls.

##### Footer Template Parts use now `<footer>` instead of `<div>` and Header uses `<header>` instead of `<div>`. (https://github.com/woocommerce/woocommerce-blocks/pull/6596)

1. Go to a Woo page and view the source.
2. Check the header is wrapped in a `<header>` tag, not in a `<div>`.
3. Check the footer is wrapped in a `<footer>` tag, not in `<div>`.

<table role="table">
<tbody><tr>
<td>Before:
<br><br>
<a target="_blank" rel="noopener noreferrer" href="https://user-images.githubusercontent.com/1781226/161836409-b9b6f662-8e25-498b-940b-0e4cb74f8c79.png"><img src="https://user-images.githubusercontent.com/1781226/161836409-b9b6f662-8e25-498b-940b-0e4cb74f8c79.png" style="max-width: 100%;"></a>
</td>
<td>After:
<br><br>
<p dir="auto"><a target="_blank" rel="noopener noreferrer" href="https://user-images.githubusercontent.com/1781226/161836399-2dcc1d51-62bc-46d5-bffa-f91565b9ba78.png"><img src="https://user-images.githubusercontent.com/1781226/161836399-2dcc1d51-62bc-46d5-bffa-f91565b9ba78.png" style="max-width: 100%;"></a></p></td>
</tr>
</tbody></table>

##### Replace the ProductTag tax_query field to be the term_id instead of the id. (https://github.com/woocommerce/woocommerce-blocks/pull/6585)

1. Create a page and add a `Products by Tag block`.
2. Check that is rendered correctly in the editor.
3. Save the page and check that is rendered correctly in the frontend.

#### Bug Fixes:

##### Fix: Correctly calculate taxes for local pickups. (https://github.com/woocommerce/woocommerce-blocks/pull/6631)

1. Set store address to `123 Test Street, 90210 Beverly Hills, CA, USA`
2. Enable taxes
3. Add a "Standard" tax rates in US, CA. Set it to: `10%`
4. Add the following shipping methods: "Flat rate" for $10 and "Local pickup" for free.
5. Add a payment option (e.g., Cash on delivery).
6. Add a physical product to the cart.
7. Use an outside state address on the front-end. (e.g., `60 29th Street #343, 35005 birmingham, AL, USA`)
8. Go to the `Cart block` and select the `Local pickup` shipping method. *Check that we have a tax of 10% applied*.
9. Go to the `Checkout block` and select the `Local pickup` shipping method. *Check that we have a tax of 10% applied*.
10. Place your order. Check on the Order received page that the displayed tax is actually added to the total.
11. Go to Edit Order. Check that taxes were applied correctly there as well.
12. On Checkout again, select `flat rate`, using the same external address, and make sure taxes are not applied.

##### Fix: Ensure WooCommerce templates show correct titles. (https://github.com/woocommerce/woocommerce-blocks/pull/6452)

<table role="table">
<thead>
<tr>
<th>Before</th>
<th>After</th>
</tr>
</thead>
<tbody>
<tr>
<td><a target="_blank" rel="noopener noreferrer" href="https://user-images.githubusercontent.com/5423135/170185111-aa7cf730-1f41-43a9-87e7-51bfc1a3a138.png"><img src="https://user-images.githubusercontent.com/5423135/170185111-aa7cf730-1f41-43a9-87e7-51bfc1a3a138.png" alt="image" style="max-width: 100%;"></a></td>
<td><a target="_blank" rel="noopener noreferrer" href="https://user-images.githubusercontent.com/5423135/170185087-e8faeb77-68a9-4e44-9973-7df2ef147357.png"><img width="1616" alt="Screen Shot 2022-05-25 at 12 14 58" src="https://user-images.githubusercontent.com/5423135/170185087-e8faeb77-68a9-4e44-9973-7df2ef147357.png" style="max-width: 100%;"></a></td>
</tr>
</tbody>
</table>

1. Go to Appearance → Editor → Browse all templates
2. Make sure you have `archive-product.html` in your theme's templates directory
3. Notice the `archive-product.html` template shows the correct title and description.

## WooCommerce Core Updates: