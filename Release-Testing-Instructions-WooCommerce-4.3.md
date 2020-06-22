WooCommerce 4.3 includes:

- [Updates to the Onboarding Checklist](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.3#updates-to-the-onboarding-checklist)
- [New WooCommerce Home section](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.3#new-woocommerce-home-section)
- [Updates to WooCommerce Product Blocks](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.3#updates-to-woocommerce-product-blocks)
- [Notable Bug Fixes](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.3#notable-bug-fixes)

***

## Updates to the onboarding checklist

WooCommerce Payments doesn't require an existing Jetpack connection anymore. It will now be recommended in the Payments section of the onboarding checklist if the site address is in US (or Puerto Rico). The UX for installing/activating WooCommerce Payments has been simplified.

- Start with a clean site, or just disconnect and deactivate Jetpack. Make sure WooCommerce Payments is not installed either.
- Go through the Setup Wizard. On the wizard, make sure that your store address is set to US (or Puerto Rico). Make sure you **don't** accept installing WooCommerce Services when prompted. Make sure you **don't** choose CBD as your current business type. Alternatively, if this is not a new site, you can go directly to `/wp-admin/admin.php?page=wc-admin` to get to the setup checklist directly.
- Once you're in the setup checklist, click "Set up payments". You should see WooCommerce Payments as the top card, and with a highlighted style.
- Click "Set up" on the WooCommerce Payments card. The WooCommerce Payments plugin should be installed and activated automatically, and you should be automatically redirected to `wordpress.com/jetpack/connect/authorize...` to complete WooCommerce Payments setup.
- There's no need to test it any further than that, since the rest of the connection and setup process is part of the WooCommerce Payments plugin and has been tested independently.

## New WooCommerce Home Screen

One of the main new features in WooCommerce 4.3 is the addition of a new **Home Screen** that is displayed when clicking on the primary WooCommerce menu item in wp-admin. Existing sites will still have the **Analytics Dashboard** shown when clicking on the WooCommerce menu item - so the same behavior that has existed in WooCommerce since 4.0. Existing sites will have to opt-in to the new Home Screen experience, and new sites will have it turned on be default.

### Test Flow 1: Fresh Install of WooCommerce 4.3

To prepare for this test flow, please setup a **new site** with WooCommerce 4.3

1. Install and activate WooCommerce 4.3, and proceed to the Onboarding Profile Wizard.
2. Complete the onboarding wizard, feel free to choose any options as it doesn't impact the testing of the home screen.
3. After you complete the onboarding wizard, you will be redirected to the new **Home Screen**

![](https://cldup.com/NocDyc134L-2000x2000.png)

4. Please note that the contents of the Inbox pictured above may vary depending on the options you selected during the onboarding wizard.
5. Test Setup Checklist Dismiss: You can either complete all items in the setup checklist, or click the ellipsis menu and hide it:

![](https://cldup.com/7wQ7JpPKpN-2000x2000.png)

6. After dismissing or completing the setup checklist, verify that the "Store Management" quick links box is now displayed in the right column

![](https://cldup.com/5U0GzJrn4f.png)

### Test Flow 2: Upgrade from 4.2

For sites that are upgrading to 4.3 from a prior version of WooCommerce, the home screen is not enabled by default. This test flow will verify the opt-in to the new home screen functions as expected.

To complete this step, you will need to have a site that is already setup running WooCommerce 4.2, and you need to do the following items to "establish" the store as up and running:

1. Install WooCommerce 4.2.
2. Go through the onboarding wizard, and setup at least one product manually. These actions will install the Woo pages, and have at least one product setup [which is what WooCommerce uses to determine if a store is new or not](https://github.com/woocommerce/woocommerce/blob/master/includes/class-wc-install.php#L388). 
3. On your WooCommerce 4.2 install, click on the WooCommerce menu item, note that it displays the **Analytics Dashboard**:

![](https://cldup.com/YpTnTa_UpC-3000x3000.png)

4. Using the [WooCommerce Beta Tester plugin](https://wordpress.org/plugins/woocommerce-beta-tester/), you can now easily update to the latest version of WooCommerce 4.3 ( beta or RC )
5. After the update has applied, click on the WooCommerce link in the wp-admin sidebar. Verify that you are still shown the Analytics Dashboard ( see above ).
6. Navigate to WooCommerce > Settings > Advanced > Features ( `/wp-admin/admin.php?page=wc-settings&tab=advanced&section=features` ) and enable/check the box for "Home Screen", and click "Save Changes":

![](https://cldup.com/8DQ3gtpklh-3000x3000.png)

7. Note after the page loads upon form submission, the first link under the WooCommerce menu should say "Home":

![](https://cldup.com/NrZBkgUaub-3000x3000.png)

8. Click on Home, and verify the new Home Screen is shown.
9. Click on the Analytics menu item, and verify the Analytics Overview screen is shown.

### Testing Home Screen Functionality

Using either of the flows above, with the home screen active, you can also test the following items.

#### Stats Overview

On the right side of the home screen you will see the new **Stats Overview** section.

![](https://cldup.com/TM-cJnZt9w-2000x2000.png)

1. The first feature to test here is to click on the ellipsis menu in the header area, and toggle "Net Sales" to the on position:

![](https://cldup.com/IjRZ0CKRPj-3000x3000.png)

2. After toggling "Net Sales", verify that it is shown along with "Total Sales" and "Orders" in the Stats Overview section now.
3. Do a full browser refresh on this page.
4. Verify your selection to display "Net Sales" has been persisted, and is still shown.
5. Next interact with the date range tabs at the top of the section:

![](https://cldup.com/nNr01katWk-2000x2000.png)

6. If you have no sales data for these periods, it might be hard to notice the difference here, but note that the loading indicator happens as the time period is changed.
7. Click on "Week to Date".
8. Then click on "Total Sales". Note that this will open the Revenue Report, with the "Total Sales" chart selected, along with setting the date range to Week to Date:

![](https://cldup.com/2DQeftVqAN-2000x2000.png)

9. Return to the Home Screen by either hitting your back button, or clicking "WooCommerce" in the wp-admin navigation menu.
10. Click the link at the bottom of the "Stats Overview" section, verify you are linked to the **Analytics Overview** page:

![](https://cldup.com/vBmD6qrzo1-2000x2000.png)

#### Store Management

From the home screen, you can also test the new **Store Management** section:

![](https://cldup.com/rktpsjewGv-3000x3000.png)

1. Open the home screen.
2. Hide the Setup Checklist if visible to expose the Store Management section.
3. Interact with each link in the Store Management section.
4. Verify the links send you to the correct location.

### Inbox Notifications
A refactor of the Inbox Notifications was made.

This refactor makes the following changes:
- Now there are 3 types of notifications.
- They are dismissable and undismissable.
- They appear also on the `Home` page.


The only way to see the Inbox Notifications was through the button `Inbox` in the navigation bar.
Now the Inbox Notifications are also on the `Home` page, so it will be necessary to test both scenarios.

### New notification types
There are 3 notification types: `plain`, `thumbnail`, and `banner`.

1. The `plain` notification will look like this:

![](https://i.imgur.com/NfaNOd0.png)

2. The `thumbnail` will look like this:

![](https://i.imgur.com/7YHfZdi.png)


3. And the `banner` like this:

![](https://i.imgur.com/EdVysH4.png)


_By default the notifications are type `plain`._


#### Helper Plugin
You can use [this plugin](https://gist.github.com/octaedro/864315edaf9c6a2a6de71d297be1ed88) to:
- Add new notifications
- Undo notification deletion.

To use it you must:
1. Install it like a normal plugin.
2. Use the buttons `Add Notes` and `Undo Delete`.

![](https://i.imgur.com/RhcEQsx.png)

3. `Add Notes` will add 3 notes (one of each type).
4. `Undo Delete` will undelete all the deleted notes.


#### Test:

- As mentioned before, the Inbox Notifications are visible on the `Home` page and in the navigation bar, and it's necessary to test both.
- To be able to see the Inbox Notifications in the navigation bar, press the `Inbox` button.


- The list of Inbox Notifications should be visible.


#### Unread notifications
- Verify that the messages have the right style for `read` and `unread` messages. To do this add a new message using the [helper plugin](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.3#helper-plugin) mentioned above.
- Verify that the number of `unread` notes corresponds with the notes not yet read.

![](https://i.imgur.com/Nfutbi6.png)


#### Dismiss
- Press the `Dismiss` button that appears at the bottom of the note.
- Choose `Dismiss this message`.
- A confirmation modal will be visible. Press `Yes, I'm sure`.
- The message shouldn't be visible anymore.
- Do the same choosing the option `Dismiss all messages`.

![](https://i.imgur.com/eRJZqnD.gif)

To undelete a notification you can press `Undo` in the Snackbar that appears after deleting or you can use the [helper plugin](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-4.3#helper-plugin).


#### Undo
1. Press `Dismiss` in any message.

**Flow A**

2. Choose `Dismiss this message`.
3. A confirmation modal will be visible. Press `Yes, I'm sure`.
4. A snackbar should be visible with the text: `Message dismissed.` and with an `Undo` button.

![](https://i.imgur.com/PVRWnCx.png)

5. Press `Undo`. A placeholder will appear (while loading) in the place where the message will be shown after it has been undismissed.

![](https://i.imgur.com/7R8u7Dv.png)

6. The message should be present in the list again.



**Flow B**
2. Choose `Dismiss all messages`.
- The behavior should be the same as choosing `Dismiss this message` but will affect all the messages.

![](https://i.imgur.com/35TaAxA.png)

Also, a placeholder will appear instead of the messages while loading.



#### Empty Inbox Panel
***Home page***
- Verify that the new design has been applied to the `Home` page when there are no messages to show.

![](https://i.imgur.com/4VI783T.png)



***Header***
- Press the `Inbox` button in the navbar to open the inbox notifications.
- Delete all the inbox messages.
- Verify that the new design for the empty inbox message list in the inbox panel is visible.

![screenshot-empty](https://user-images.githubusercontent.com/1314156/81985436-a594fc80-960c-11ea-878a-5356f40783ef.png)

## Updates to WooCommerce Product Blocks

These testing instructions are based on the testing instruction published specifically for WooCommerce Products Blocks [2.6.0](https://github.com/woocommerce/woocommerce-gutenberg-products-block/blob/release/2.7/docs/testing/releases/260.md) and [2.7.0](https://github.com/woocommerce/woocommerce-gutenberg-products-block/blob/release/2.7/docs/testing/releases/270.md).

### All Products

- All of these tests should be done in Safari, Chrome, Firefox (latest version) and Internet Explorer 11.
- Also validate the behaviour of the block in mobile views vs desktop.

* [ ] Verify the block can be added to a new page.
* [ ] Verify only one instance of the block can be added to a page/post.
* [ ] Verify the various settings and configuration for the block in the editor works as expected for the given UI.
* [ ] Verify the block functions as expected for the given configuration on the frontend of the site.
* [ ] For an instance of this block setup on a post in an earlier release, verify that upgrading to this release doesn't break the block functionality in the frontend or in the editor.

#### Specific changes to test for in this release.

* [ ]  When editing the All Products block, verify that when you change the default sorting options in the inspector controls for the block that the corresponding filter dropdown in the block preview updates as expected (see highlighted areas below):

![example affected areas](https://user-images.githubusercontent.com/2207451/71814247-15521400-307c-11ea-92da-8f4073492397.png)

* [ ] Verify that an error notice is shown in the All Products block if you try to add a product to the cart (using the Add to Cart button) if the product is out of stock or is sold individually and there is already an instance of that product in the cart.

### Filter blocks

These blocks are used in tandem with the All Products block to provide filtering options on the content rendered by the All Products block. They include:

- Filter Products By Attribute
- Filter Products By Price
- Active Product Filters

These blocks can be tested by adding them to the same page as the All Products block as the selected values in these blocks affects the products displayed by the All Products block.

* [ ] General testing involves setting up the filter blocks and verifying the the various configurations for the blocks work as expected in the editor (for settings) and the frontend (according to how the block was configured). Validate that when various filters are applied the expected results are shown in the All Products block.

#### Specific changes to test for in this release.

**Testing the price filter block with various settings around taxes and prices**

One fix in this release for this block is that when the price display setting (including or excluding tax) for WooCommerce differs from the price entered setting (prices input including or excluding tax), the displayed prices for filtered results from the entered Price Filter block might appear to be a mismatch (when it's querying based on the prices _saved to the database_). With this release, this is fixed so that no matter how WooCommerce is configured for displaying or saving prices respective to taxes, the displayed products will have prices matching the expected range set via the price filter block.

To test:
* [ ] In WooCommerce > Settings > Taxes, **choose to enter prices inclusive of tax, but display prices excluding tax.** Test that filters work as expected for the blocks.
* [ ] In WooCommerce > Settings > Taxes, **choose to enter prices exclusive of tax, but display prices including tax**. Test that filters work on products.

**And/Or labelling in Active Filters block**

* [ ] Setup various filter blocks so that some are set to `any` type filtering and others are set to `all` type filtering.
* [ ] Add the Active Filters block to the same post/page.
* [ ] Verify that when you apply filters on the frontend, the Active Filter block updates it's text to match the type of filtering being done.

**Dropdown display style to Attribute Filter block**

This release introduces a dropdown display style for the Filter Products by Attributes block (for both AND and OR type queries). Expected result:

![dropdown display style](https://user-images.githubusercontent.com/3616980/69569869-db8ee780-0fbe-11ea-80f9-52fd95c9be20.gif)

To test:

* [ ] Create a post with a Filter Products by Attribute block and select the Dropdown option in _Display style_ settings.
* [ ] Preview the post and interact with the filter (search terms, add them, remove them, repeat only using the keyboard, using a screen-reader etc).
* [ ] Verify everything works as expected for the ui/ux behaviour and for the returned results in the All Products block.
* [ ] This should work for either "and" or "or" filtering.

**Add option to display an "apply filter button" for the Filter Products by Attribute block**

* [ ] Create a post with an Filter Products by Attribute block and All products block
* [ ] For the Filter Products by Attribute block, enable the _Filter Button_ option.
* [ ] Preview the post and verify selecting/unselecting options doesn't update the _All Products_ block until you press the _Go_ button.

### All Product Grid based blocks

All of these blocks share a common ancestor for the PHP side registration, so it's good to test them together. These blocks include:

- Top Rated Products
- Best Selling Products
- On Sale Products
- Products By Attribute
- Hand-Picked Products
- Products by Category
- Products by Tag
- Newest Products

#### Specific changes to test for in these blocks for this release:

* [ ] Verify that if there are no products on sale, the On Sale Products block shows this placeholder in the editor:

![On Sale Products placeholder](https://user-images.githubusercontent.com/90977/71984453-c2fe2800-3220-11ea-9b6e-fd3c9ca2ece2.png)

* [ ] For any of the product grid blocks, verify that when a fresh instance of the block is added to the editor, it defaults to 3 rows and 3 columns for the grid.
* [ ] Verify that changing any of the values for the grid "sticks" and persists across saves. Also verify it shows as expected and configured on the frontend.
* [ ] For any of the product grid blocks, for an instance of the block setup on a post in an earlier release with no changes to it's settings, verify that upgrading to this release doesn't break the block functionality in the frontend or in the editor (However note that the grid will change from the default of 1 in the earlier release to 3 in the recent release automatically).
* [ ] Same test as above, except in the earlier release, change the grid to something other than 1 row and save. When upgrading to the new release the setting for the grid should have persisted with the block.

### Product grid vs All Product design inconsistencies
- Update a product so it has a very small image (100px or less).
- Add the All Products block and a PHP-based product grids block (Hand-picked products, for example) and verify:
	- Both of them have the same styles for prices.
	- Both of them scale up the small image.
_Handpicked products on top, All Products below:_<br>
![Product grid blocks by default](https://user-images.githubusercontent.com/3616980/83166453-3d1b4480-a10f-11ea-813f-2515b26dedac.png)
- Add the [CSS code snippets](https://github.com/woocommerce/woocommerce-gutenberg-products-block/blob/master/docs/theming/product-grid-270.md#product-grid-blocks-style-update-in-270) from the theming docs to undo the changes and verify:
	- **Note:** you can add CSS code snippets going to Customize > Additional CSS, pasting the code and then pressing Publish.
	- Hand-picked products block doesn't scale up the image anymore.
	- All Products block shows discounted prices in two lines.
_Handpicked products on top, All Products below:_<br>
![Product grid blocks with the code snippets applied](https://user-images.githubusercontent.com/3616980/83164436-828a4280-a10c-11ea-81c1-b9a62cdf52b5.png)

### Product grids in Twenty Twenty improvements
- Enable the theme Twenty Twenty:
	- Add the All Products block and the Hand-picked Products block in a page and verify:
		- That with the All Products block you can add the On Sale badge and it's correctly aligned in the editor and the frontend (before, it was always shown on top of the image).<br>
![All Products in Twenty Twenty](https://user-images.githubusercontent.com/3616980/83013870-fef22800-a01d-11ea-8ea8-21229285d10a.png)
		- The Hand-picked Products block discounted prices are not underlined.<br>
![Hand-picked Products in Twenty Twenty](https://user-images.githubusercontent.com/3616980/83013599-8e4b0b80-a01d-11ea-88ab-a1537110c4e2.png)


### Other blocks

There are a number of other specific focuses for testing for changes in this release for other blocks:

#### Featured Product Block

In this fix, when a product is changed for an existing featured product block, the link in the button updates to the page for the new product. Note, if there is a custom url applied when the product is changed, this will be replaced by the url to the product (that's expected).

To test:

* [ ] Verify any existing instance of this block in a previous release does not show any errors in the editor when updating to this release.
* [ ] Verify that if you edit the block and change the product it uses, the button url will update as well.

#### Product Categories Block

Support was added for showing category images in the Product Categories block. The following expectations:

- For the "List" display style the toggle option for showing category images is available (and is disabled by default).
- This option is not available for the "Dropdown" display style.
- When the option is toggled to "Show Category Image", images for categories are shown per category item in the list.

* [ ] Verify the new option works as expected according to the above both in the editor and in the frontend.

### Disabled blocks
- Verify you can't add any of these blocks: _Cart_, _Checkout_ and _Single Product_.

## Notable Bug Fixes

1) Fix rounding issue ([#26583](https://github.com/woocommerce/woocommerce/pull/26583))

To test:

- Set prices to be inclusive of tax with `Yes, I will enter prices inclusive of tax`
- Uncheck the option `Round tax at subtotal level, instead of rounding per line` in Tax settings:

![](https://cldup.com/d2WNVJE_KG.jpg)

- Set tax rate to 15%:

![](https://cldup.com/xCgnXjlim3.jpg)

- Create 2 products, one with a price of 99.48 and the next with the price of 108.68
- Create order in admin with 6 of each item
- Click on recalculate. You should see that the total will match the sum of item subtotal and taxes:

![](https://cldup.com/bU4XWIidYu.jpg)
