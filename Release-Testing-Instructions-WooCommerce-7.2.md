WooCommerce 7.2 includes:

- [WooCommerce Blocks Updates](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-7.2#woocommerce-blocks-updates)
- [WooCommerce Core Updates](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-7.2#woocommerce-core-updates)

## WooCommerce Blocks Updates

Blocks 8.8.0 [Testing instructions](https://github.com/woocommerce/woocommerce-blocks/blob/trunk/docs/internal-developers/testing/releases/880.md)

Blocks 8.8.1 [Testing instructions](https://github.com/woocommerce/woocommerce-blocks/blob/trunk/docs/internal-developers/testing/releases/881.md)

Blocks 8.8.2 [Testing instructions](https://github.com/woocommerce/woocommerce-blocks/blob/trunk/docs/internal-developers/testing/releases/882.md)

Blocks 8.9.0 [Testing instructions](https://github.com/woocommerce/woocommerce-blocks/blob/trunk/docs/internal-developers/testing/releases/890.md)

Blocks 8.9.1 [Testing instructions](https://github.com/woocommerce/woocommerce-blocks/blob/trunk/docs/internal-developers/testing/releases/891.md)

## WooCommerce Core Updates

### Make qty input box visible when min_qty = max_qty [#34282](https://github.com/woocommerce/woocommerce/pull/34282)

1. Install a plugin that lets you [specify min/max product quantities](https://wordpress.org/plugins/wc-min-max-quantities/)
2. Create a simple product with min_qty=max_qty.
3. Go add the product page. You will be able to see the quantity input there.

### Add category field dropdown field [#34400](https://github.com/woocommerce/woocommerce/pull/34400)

1. Enable the new-product-management-experience feature flag by using the WCA Test Helper (Tools > WCA Test Helper > Features) and refresh the page.
2. Create some categories under Product > Categories
3. Click the Products > Add New (MVP) button and notice the new category field dropdown.
4. Start searching in the dropdown field and make sure your created categories show up
5. See if categories are correctly sorted by popularity first and then alphabetical order (popularity is by how many products its being used).
6. Select one of the child categories, it should auto select the parents but allow you to un-select the parents
7. You should also be able to use your keyboard by using your up and down arrows, currently I have the selected item highlighted by setting it to bold and have closed parents automatically open if they have children.

### Fix JS errors when the OBW business step is accessed directly via URL [#35045](https://github.com/woocommerce/woocommerce/pull/35045)

1. Start with a fresh site.
2. Access the business directly via http://your-site/wp-admin/admin.php?page=wc-admin&path=%2Fsetup-wizard&step=business-details
3. Confirm the page renders without any JS errors.

### Select the current new added shipping class [#35123](https://github.com/woocommerce/woocommerce/pull/35123)

1. Go to the Add new product page
2. Click on Shipping class dropdown field
3. Select Add new shipping class option from the list
4. From New shipping class modal form, add a new shipping class name then click Add button.
5. When the modal closed the new shipping class added should be shown as the selected value of the Shipping class dropdown.

![](https://user-images.githubusercontent.com/13334210/196242399-ac7f38c9-4e6a-41ff-893c-be7db4fbbf56.mov)

### Replace the trash can icon in the attribute list [#35133](https://github.com/woocommerce/woocommerce/pull/35133)

1. Locate a created product with attributes.
2. Visit /wp-admin/admin.php?page=wc-admin&path=/product/{productId} replace productId with your id
3. A close-small icon should be shown to remove the attribute instead the trash-can icon.

![](https://user-images.githubusercontent.com/13334210/196259537-54163dbc-0fb8-4bf6-928f-7b3d4a87161a.png)

### Add/34331 add attributes modal [#34999](https://github.com/woocommerce/woocommerce/pull/34999)

1. Make sure you have the new-product-management-experience feature flag enabled (you can do so using the latest version of the Beta tester within the mono repo).
2. Go to Products > Add new (MVP) and fill out some of the initial details like name and price
3. Move down to the attributes section and select Add first attribute a Modal should popup
4. A initial row should be added with an empty attribute and attribute term field, the attribute term field should be disabled and hitting the remove icon should not do anything.
5. Search for a category and select one, the attribute term field should be enabled now and you can search/select attribute terms (note that the attribute term field relies on the API for searching, it's not the smoothest at this point, but this will require separate updates to the SelectControl component, I do have a https://github.com/woocommerce/woocommerce/pull/34949 in flight for this, but it will require some updating).
6. You should be able to click + Add another which will add another row, you should be able to delete any of them except for the last one. So if you click + Add another you can remove the first row if you want.
7. Once you have added items you can click Add this should add it to the product list, any empty rows should be ignored, this includes rows with a selected attribute, but no terms selected.

![](https://user-images.githubusercontent.com/2240960/195096611-c217b1da-d983-4f83-927e-7c8f311515f1.mp4)

### Move product action buttons to header menu [#35214](https://github.com/woocommerce/woocommerce/pull/35214)

1. Go to Add new product page or Edit product page
2. The action buttons should be shown in the header and not at the bottom of the form
3. You should see the action buttons only in those pages

![](https://user-images.githubusercontent.com/13334210/197002568-828890d6-ec41-4683-aa2e-dae16fa921e6.png)

### Add manual stock management section to product management experience [#35047](https://github.com/woocommerce/woocommerce/pull/35047)

1. Navigate to Products -> Add new (MVP)
2. Toggle off the "Track quantity for this product" setting
3. Switch between various stock statuses shown
4. Make sure that the stock statuses persist on refresh
5. Toggle on the "Track quantity for this product" setting
6. Make sure the stock statuses are not shown

### Fix 'Invalid payment method' error upon double click 'Delete' #30862 [#30884](https://github.com/woocommerce/woocommerce/pull/30884)

Prerequisites
You'll need to upload and activate the WooCommerce Payments plugin, to be able to add and remove payment methods in the user's account

1. Log in with a valid shop user
2. Go to My Account > Payment Methods
3. Add a Payment method
4. On Payment methods table, double click on 'Delete' button
5.Check that the payment method is correctly removed and there are no errors displayed to the user

This the behavior with the fix applied:

![](https://user-images.githubusercontent.com/1553182/136064242-2087ad58-f615-49b1-9bd5-242b07d9b3dc.gif)

### Enhance getInputProps to allow passing of non-overridden props [#35034](https://github.com/woocommerce/woocommerce/pull/35034)

1. Navigate to the new product page Products -> Add new (MVP)
2. Check that styling for checkboxes is still correct
3. Add values to the price and dimension fields, using thousand commas and decimal separators (depending your locale)
4. Make sure they are sanitized on blur and persist correctly on save

### Show a dismissible snackbar if the server responds an error [#35160](https://github.com/woocommerce/woocommerce/pull/35160)

1. Go to Add new product page
2. If you add a new shipping class you should see a placeholder: e.g. Fragile products in the name field of the Shipping Class dialog
3. Add a category to the product and then publish it.
4. When editing that product and try to add a new shipping class the first time in the shipping class name and slug fields of the Shipping Class dialog should be filled with the name and slug of the first product category.
5. If you added that new shipping class with the prefilled category data and try to add a new shipping class again then no prefilled name and slug should happend anymore per product edition.

![](https://user-images.githubusercontent.com/13334210/196699024-f4761ef7-630e-4604-98c8-19023bfd0e29.mov)

6. If you try to add a new shipping class with any of the previous added slugs you should see a snackbar error with this message: `We couldn’t add this shipping class. Try again in a few seconds.`

![](https://user-images.githubusercontent.com/13334210/196705438-676997dc-28ef-4a24-a2eb-efe2556a8107.mov)

### Disable product inventory toggle when inventory management is disabled [#35059](https://github.com/woocommerce/woocommerce/pull/35059)

1. Disable stock management at wp-admin/admin.php?page=wc-settings&tab=products&section=inventory
2. Navigate to Products -> Add new (MVP)
3. Check that the toggle to enable inventory management is disabled
4. Hover the toggle to see the tooltip
5. Enable site-wide stock management again
6. Make sure the toggle once again works
7. Check that hovering the toggle does not display the tooltip

### Remove some placeholder values [#35267](https://github.com/woocommerce/woocommerce/pull/35267)

1. Go to Add new product page
2. Fields List price, Sale price and SKU should not have placeholder.

### Update states.php -> added Senegal Regions [#35199](https://github.com/woocommerce/woocommerce/pull/35199)

1. Verify state list is available on Checkout page after selecting Senegal as shipping destination Country.

### Improve the communication around required and optional [#35266](https://github.com/woocommerce/woocommerce/pull/35266)

1. Go the Add new product page
2. The only field with (required) hint on the right side of its label should be the Name and the (optional) hit should not be shown for any field
3. This also apply to the New shipping class dialog form

### Change the product info section title to Product Details [#35255](https://github.com/woocommerce/woocommerce/pull/35255)

1. Go to Add new product page
2. Product section title should says `Product details`

