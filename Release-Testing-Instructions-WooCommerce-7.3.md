WooCommerce 7.3 includes:

- [WooCommerce Blocks Updates](#woocommerce-blocks-updates)
- [WooCommerce Core Updates](#woocommerce-core-updates)

---

## WooCommerce Blocks Updates [#36004](https://github.com/woocommerce/woocommerce/pull/36004)

**_Slack Workflow: WooCommerce Product Blocks_**

Blocks 9.1.0 [Testing instructions](https://github.com/woocommerce/woocommerce-blocks/blob/trunk/docs/internal-developers/testing/releases/910.md)

Blocks 9.1.1 [Testing instructions](https://github.com/woocommerce/woocommerce-blocks/blob/trunk/docs/internal-developers/testing/releases/911.md)

Blocks 9.1.2 [Testing instructions](https://github.com/woocommerce/woocommerce-blocks/blob/trunk/docs/internal-developers/testing/releases/912.md)

Blocks 9.1.3 [Testing instructions](https://github.com/woocommerce/woocommerce-blocks/blob/trunk/docs/internal-developers/testing/releases/913.md)

## WooCommerce Core Updates

### [Update country select control regex #36159](https://github.com/woocommerce/woocommerce/pull/36159)
1. Start OBW
2. Type a country name and confirm it matches a country
3. Type a state name and confirm it matches a state

### [Remove redundant Pinterest listing from marketing task #36158](https://github.com/woocommerce/woocommerce/pull/36158)
With a new site,

1. Disable `Display suggestions within WooCommerce` in WooCommerce > Settings > Advanced > WooCommerce.com
1. Go to WooCommerce > Home > Get more sales
2. Observe Pinterest plugin is only shown once
   <img width="693" alt="image" src="https://user-images.githubusercontent.com/3747241/209261850-5da138e2-4b5c-4b65-8429-49d7f07b9da8.png">

   Without the fix, redundant Pinterest plugin will be shown in the marketing task:
   <img width="721" alt="image" src="https://user-images.githubusercontent.com/3747241/209261554-e10a7335-b4ac-401f-9738-94c0a227cd75.png">

### [Enhancement: Tax settings conflict warning #36010](https://github.com/woocommerce/woocommerce/pull/36010)

1. Set up woocommerce and enable tax settings in general woocommerce settings
2. Go to tax settings tab
3. If any of the 3 tax display settings (Prices entered with tax , Display prices in the shop, Display prices during cart and checkout) differ, there should be a warning banner.
4. Clicking on "Use recommended settings" should change all the settings to be the same as the one set for "Prices entered with tax "

![image](https://user-images.githubusercontent.com/27843274/207850455-a906a21c-2b28-4b48-81fc-4c59260c5a17.png)

### [Add Codisto Extension to Onboarding #36009](https://github.com/woocommerce/woocommerce/pull/36009)

#### Onboarding Wizard

With a new site,

1. Skip the Onboarding Wizard.
2. Disable "Display suggestions within WooCommerce " in Settings > Advanced > WooCommerce.com.
3. Navigate to the Free Features section in the Onboarding Wizard.
4. See that Codisto is listed.
5. Seet the word Codisto links to `https://woocommerce.com/pt-br/products/amazon-ebay-integration/?quid=c247a85321c9e93e7c3c6f1eb072e6e5` in a new tab.
6. Select Codistro and complete the Onboarding Wizard.
7. On the WordPress Plugins page, confirm that "Codisto Channel Cloud" plugin is installed.

#### Marketing Task

1.  On the WordPress Plugins page, delete "Codisto Channel Cloud" plugin if it exists.
2.  On WooCommerce Home, click the Marketing Task (Get more sales).
3.  See that Codistro for WooCommerce is listed.
4.  Click "Get Started" button on Codistro for WooCommerce.
5.  Wait for Install.
6.  See that Codisto move to "Installed marketing extensions"
7.  Click "Manage" button.
8.  See that Codistro for WooCommerce manage page loads.

![image (3)](https://user-images.githubusercontent.com/9312929/207841900-0f6fda77-ab97-4260-a30d-8f036adb555d.png)
![image (2)](https://user-images.githubusercontent.com/9312929/207841932-043f5eb9-cbdc-4296-af99-91061f02d550.png)

### [Add Pinterest Extension to Onboarding Wizard #36003](https://github.com/woocommerce/woocommerce/pull/36003)

With a new site,

1. Skip the Onboarding Wizard.
2. Disable "Display suggestions within WooCommerce " in Settings > Advanced > WooCommerce.com.
3. Navigate to the Free Features section in the Onboarding Wizard.
4. See that Pinterest is listed.
5. Select Pinterest and complete the Onboarding Wizard.
6. On the WordPress Plugins page, confirm that Pinterest for WooCommerce plugin is installed.

![image](https://user-images.githubusercontent.com/9312929/207806631-b8d42ca3-16a6-4ac8-8c0a-6dbe09df44ab.png)

### [Add pagination to variations list #35979](https://github.com/woocommerce/woocommerce/pull/35979)

1. Go to `Products -> Add New` page or use and existing variable product
2. Add as much attributes you can so you can generate more than 25 variations (This is the only way to see the pagination in action). Generate more than 25 variations of that product.
3. Then copy the id of your product and then visit `/wp-admin/admin.php?page=wc-admin&path=/product/{product_id}`. Replace the `{product_id}` string with your real id.
4. Under `Options` tab and in the `Variations` section you should see the pagination component at the botton of the list if and only if the product has more than 25 variations and if the items per page is less than the total amount of variations.

**Video:** https://user-images.githubusercontent.com/13334210/207671173-d5c0418f-ab45-43cc-9464-7a4f3935189d.mov

### [Fix product tab to be shown on production build #35976](https://github.com/woocommerce/woocommerce/pull/35976)

1. Navigate to the new product management experience (Products -> Add new (MVP))
2. Click the various tabs in the header to navigate between product sections (General/Pricing/etc)
3. Make sure that all content is shown and works as expected
4. Narrow your viewport to make sure that the header placement works with various screen sizes
5. Scroll down inside a given tab and then click another tab to make sure you're scrolled back to the top

**Tab content (only MVP scope)**

- General
  - Product details
  - Images
  - Attributes
- Pricing
  - Pricing
- Inventory
  - Inventory
- Shipping
  - Shipping
- Options
  - Options
  - Variations

**Design**

<img width="601" alt="image" src="https://user-images.githubusercontent.com/79307566/203767462-e13055e2-a0df-4348-a172-21f0c997849e.png">

**Acceptance criteria**

- Users can see tabs at the top of the screen. They're part of the top navigation bar.
- The tabs are fixed at the top of the screen when users scroll up and down the page.
- On mobile, the tabs scroll horizontally. Design: `5sAIeTRd9Yp7nSCT33BAWz/%5BMaster%5D-fi-7342%3A344251&t=4r3ndH9ltPGnsjGr-4`
- The page doesn't reload when users switch between tabs.
- We don't remember the scroll position when users switch between tabs. They always start at the top.
- Each tab has multiple states: resting (default), selected (with the `Gutenberg-Blue` underline), and disabled (`Gutenberg-600`, `cursor: not-allowed;`)
- Each tab can have a suffix element, such as a badge or notification dot (not part of the MVP).
- Each tab is an identifiable element, and we can target it with the spotlight component.
- The tab bar can be expanded with custom tabs added by third-party plugins.

### [Include taxes migration in the states migrator helper method #35967](https://github.com/woocommerce/woocommerce/pull/35967)

**New Zealand**

1. Install WooCommerce 7.0.
2. Create shipping locations (Settings - Shipping) for states in New Zealand.
3. Set the store country/state (Settings - General) to a state of New Zealand.
4. Add tax rates (WooCommerce - Settings - Tax - Standard, Reduced and Zero taxes) using states in New Zealand
5. Create a few orders with shipping and billing addresses in New Zealand.
6. Update WooCommerce to 7.3.
7. Run the database update.
8. If you have a big number of orders in the database you'll need to wait for multiple Action Scheduler runs (or force it manually).
9. Verify that shipping locations, store address, tax rates, and orders are now correct (with the updated state names).

**Ukraine**
Repeat steps above using Ukraine as the country and its states.

### [Change the default currency for Croatia to Euros #35963](https://github.com/woocommerce/woocommerce/pull/35963)

1. Run the WooCommerce onboarding wizard.
   - You can do this by installing and activating WooCommerce in a brand new site.
   - Or, via the **WooCommerce ▸ Settings** screen, locate the **Help** pulldown and re-run the wizard that way:

<img width="1281" alt="run-onboarding-wizard" src="https://user-images.githubusercontent.com/3594411/207470607-dfd82ba7-de97-43c2-b691-d76c0eabc2d1.png">

2. Within the first onboarding screen, select Croatia as the country/region (most of the other settings can be ignored/you can supply the bare minimum ... and, for expediency, I recommend against installing any extras or switching theme):

<img width="1131" alt="wizard-country-region-croatia" src="https://user-images.githubusercontent.com/3594411/207470827-c3cb4858-20eb-48cc-b66e-bcf74e332303.png">

3. Now navigate to **WooCommerce ▸ Settings ▸ General**:
   - Country/state field should still be `Croatia`.
   - The currency should be `Euro (€)`.

<img width="996" alt="settings-currency-euro" src="https://user-images.githubusercontent.com/3594411/207471589-96d3dd66-9491-4ff6-83a9-242b57c5dce4.png">

### [Fix ellipsis dropdown is hidden in task list #35949](https://github.com/woocommerce/woocommerce/pull/35949)

1. Navigate to WooCommerce -> Settings -> Help, and press the Setup Wizard button.
2. Complete the OBW till Themes tab.
3. Select any Paid theme and complete the OBW.
4. Go to Woocommerce > Home.
5. Select ellipsis menu of "Add (Paid Theme) to my store" task from Set up tasklist.
6. Observe that, "Dismiss" button no longer overlaps with task list "Add (Paid Theme) to my store".

Before

<img width="1048" alt="Screen Shot 2022-12-13 at 14 26 35" src="https://user-images.githubusercontent.com/4344253/207242547-dee3ccea-287d-4b20-a225-1cae33d6006a.png">

After

<img width="896" alt="Screen Shot 2022-12-13 at 14 25 55" src="https://user-images.githubusercontent.com/4344253/207242439-09edad5d-e520-4e6d-b54a-26601a172093.png">

### [Fix wcpay benefits UI padding #35946](https://github.com/woocommerce/woocommerce/pull/35946)

1. Go to OBW
2. Continue with a WCPay eligible country such as US
3. Uncheck WCPay in the **business details** step
4. Complete OBW
5. Go to `WooCommerce > Home > Set up payments` task
6. Observe that the benefit UI is displayed properly.

before:

<img width="1352" alt="Screen Shot 2022-12-13 at 11 32 12" src="https://user-images.githubusercontent.com/4344253/207220455-5cddfe13-4f9d-4ebc-ad11-15c99e6c41f9.png">

after:

<img width="1349" alt="Screen Shot 2022-12-13 at 11 32 21" src="https://user-images.githubusercontent.com/4344253/207220469-d14da05d-f888-4a3a-9114-cc3a31e4459e.png">

### [Fix RegExp used to filter the country list dropdown on the store details step #35942](https://github.com/woocommerce/woocommerce/pull/35942)

1. Start OBW
2. On the store details step, enter "ita" as the search query.
3. Confirm the filtered result shows only countries that start with "ita".
4. Confirm that it should not show incorrect results as shown below:
   ![206674492-d371bafb-a866-451c-9290-9bff727d186c](https://user-images.githubusercontent.com/4723145/207166094-7d678362-36a9-48cb-b555-04498330a48c.png)
5. Test with other search keywords, and confirm that only relevant countries are being shown in the results.

### [Update In-App Marketplace tour wording #35929](https://github.com/woocommerce/woocommerce/pull/35929)

1. Open [`WooCommerce > Home`](http://localhost:8888/wp-admin/admin.php?page=wc-admin)
2. You should see a new Things-to-do task with the following title: `Discover where to find powerful store add-ons and integrations, with a WooCommerce Marketplace tour`
   <img width="1114" alt="01-Things-to-do" src="https://user-images.githubusercontent.com/115007291/207048278-b0537fd6-9c2f-452b-a10e-5b622c2c692f.png">

3. Click by the task, you'll be redirected to [WooCommerce In-App Marketplace page](http://localhost:8888/wp-admin/admin.php?page=wc-addons&tutorial=true)
4. You should see a guided tour UI, step 1 should contain the updated wording:

   > Power up your store by adding extra functionality using extensions, find a fresh new look with themes, or integrate your store with other software and services.
   >
   > The WooCommerce Marketplace is your go-to for all of the above, and the only place you’ll find products that have been reviewed and approved by the WooCommerce team.
   >
   > Whether you’re looking to improve your store or grow your business, you can find a solution here. There are hundreds of options available, and new products are added regularly.
   >
   > The WooCommerce Marketplace is also available at WooCommerce.com.
   > <img width="821" alt="02-Step-1-Welcome" src="https://user-images.githubusercontent.com/115007291/207048273-df64f7b0-e964-4a61-9ec9-51ebb1fd3316.png">

5. Click next, content of step 2 was appended by `or solutions` part and should sum up to:

   > Use the search box to find specific products or solutions.
   > <img width="861" alt="03-Step-2-Find-what-you-need" src="https://user-images.githubusercontent.com/115007291/207048268-2e50cd1f-092c-44ee-aa7e-9f4883e4e2b4.png">

6. Steps `3` and `4` remain the same, so go to step `5`
   <img width="1114" alt="04-Step-3-Browse-for-new-ideas" src="https://user-images.githubusercontent.com/115007291/207048263-9c511c89-2cc5-4d18-9a5b-eddaf4df0acb.png">

<img width="1284" alt="05-Step-4-Learn-more" src="https://user-images.githubusercontent.com/115007291/207048253-0b43f82e-0d13-4691-a0cf-d710f4f0d557.png">

11. The step `5` was updated to have `WooCommerce` before `Marketplace` in the last sentence (it's the only change there), as a whole it's:

    > Products purchased from the WooCommerce Marketplace can be managed in My Subscriptions, either here or on WooCommerce.com.
    >
    > Every purchase is backed by our [30-day money-back guarantee](https://woocommerce.com/refund-policy/) and includes [email and live chat support](https://woocommerce.com/my-account/create-a-ticket/).
    >
    > That’s it! We hope the WooCommerce Marketplace helps you build the business of your dreams.
    > <img width="1102" alt="06-Step-5-Manage-purchases" src="https://user-images.githubusercontent.com/115007291/207048241-a0951da6-db49-47e9-bf4f-657490fa3785.png">

12. Finish the tour by clicking "Done"
13. Open Things-to-do tasks in [WooCommerce Home](http://localhost:8888/wp-admin/admin.php?page=wc-admin), the In-App Marketplace tour task should be done
    <img width="1123" alt="07-Tour-completed" src="https://user-images.githubusercontent.com/115007291/207048228-2d08ccbb-9667-4e42-a2d4-71959d1b82df.png">

### [Fix wrong query param in onboarding product api call #35926](https://github.com/woocommerce/woocommerce/pull/35926)

1. Go to OBW
2. Go to the Product types step
3. Click on an info icon (i)
4. Observe that tooltip shows contents properly.

<img width="670" alt="Screen Shot 2022-12-12 at 16 42 01" src="https://user-images.githubusercontent.com/4344253/207000068-05409a7a-95bd-4292-9959-ab9199f71657.png">

### [Disable TikTok in OBW #35924](https://github.com/woocommerce/woocommerce/pull/35924)

1. Navigate to **WooCommerce > Settings > Advanced > woocommerce.com.**
2. Disable (untick) Enable tracking and Show Suggestions.
3. Begin the onboarding, by triggering the Help menu and clicking Setup Wizard.
4. Proceed through the onboarding. At the Business Details screen, ensure **TikTok** is **NOT** listed as a free feature under Grow Your Store.

### [Move CSS about notice outside of .woocommerce class scope #35912](https://github.com/woocommerce/woocommerce/pull/35912)

**Test this using a Block and non-block theme**

1. Install [woocommerce-gutenberg-products-block.zip](https://github.com/woocommerce/woocommerce/files/10323915/woocommerce-gutenberg-products-block.zip)
2. If you are testing a block theme, open the FSE editor and add the Mini Cart Block in the header, otherwise, open the widget area and put the Mini Cart in the footer. Save.
3. Go to the frontend and add the product to the Cart. Be sure that on Mini Cart Block, any "notice" is visible on top.
4. On the editor side, edit the product that you added and set it as out of stock. Save.
5. On the frontend side, refresh the page. Go to the Cart page and see the notice.
6. Open the Mini Cart block and be sure that the notice is visible. Please check on a WooCommerce page (`/shop`) and a WordPress page (in case of a default installation, the homepage is fine).

| Theme                   | WooCommerce Page                                                                                               | WordPress Page                                                                                                 |
| ----------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| TT3                     | ![image](https://user-images.githubusercontent.com/4463174/206734544-debebbdc-c015-4157-a5b3-b8280fc93ead.png) | ![image](https://user-images.githubusercontent.com/4463174/206734628-77119b3d-b246-47ee-8c67-fa90092fa0d8.png) |
| TT2                     | ![image](https://user-images.githubusercontent.com/4463174/206735084-1dccd57b-9e25-42cc-9302-525044104432.png) | ![image](https://user-images.githubusercontent.com/4463174/206734916-3ca6eb5e-0f09-45f8-8e64-4ae1fefeaf85.png) |
| TT1                     | ![image](https://user-images.githubusercontent.com/4463174/206735253-f8eb04f0-7cc4-4f15-88b0-2f36ff5afaf3.png) | ![image](https://user-images.githubusercontent.com/4463174/206737233-ee84a3c5-db1f-4b90-b281-e0d237c9c77f.png) |
| Twenty Twenty Ninteen   | ![image](https://user-images.githubusercontent.com/4463174/206735741-8975f569-ca49-42d2-aa82-c3f79687bcc8.png) | ![image](https://user-images.githubusercontent.com/4463174/206735654-045d9587-1dcb-486e-aad3-2e1e8273ca9a.png) |
| Twenty Twenty Seventeen | ![image](https://user-images.githubusercontent.com/4463174/206735991-2e92803c-f593-4d31-8848-8986498870e6.png) | ![image](https://user-images.githubusercontent.com/4463174/206736165-562209c3-f056-440c-ab73-d79809722406.png) |

### [Add a default placeholder title for newly added attributes and always show remove button for attributes #35904](https://github.com/woocommerce/woocommerce/pull/35904)

1. Create a new product or edit an existing one.
2. Add at least two attributes.
3. Verify that the Remove button is always visible.
4. Verify that there's a placeholder title "Custom attribute"
5. Fill in the titles and verify that the placeholder gets updated
6. Test to see if no regressions occur in saving and re-ordering

   https://user-images.githubusercontent.com/13437655/206710598-0702659b-f37b-4f5b-8a27-357260aab835.mov

### [Add product variations list to new product management experience #35889](https://github.com/woocommerce/woocommerce/pull/35889)

1. Add a product with variations using the old product experience
2. Navigate to that product in the new experience. E.g., `wp-admin/admin.php?page=wc-admin&path=/product/{product_id}`
3. Click on "Options"
4. Note that the variations section exists with the correct text and a working link
5. Note that variations show a spinner until variations are loaded
6. Note that variations appear with their attributes, price, and stock status listed

<img width="776" alt="Screen Shot 2022-12-07 at 11 50 36 AM" src="https://user-images.githubusercontent.com/10561050/206282104-30d27fb2-c4be-4e61-a8ee-ee3c197e2f6d.png">

### [Product import: Remove line breaks in keys #35880](https://github.com/woocommerce/woocommerce/pull/35880)

1. In a new site, add some products.
1. Export those products to a CSV file.
1. Change the CSV file by adding a line break inside the key `Regular price`. For example:
   ```csv
   ID,Published,"Regular
   price"
   3011,1,168
   ```
1. Change the price of some products in the CSV.
1. Keep the columns: ID, Published, Regular price, and remove the others
1. Go to the "Import Products" page (`/wp-admin/edit.php?post_type=product&page=product_importer`)
1. Upload this modified CSV file in the "Upload CSV file" step, then proceed to "Column mapping".
1. Map the 3 fields mentioned above.
   ![image](https://user-images.githubusercontent.com/108828/206227666-1d0aff2d-8276-4b46-a4e5-c087c0aa2669.png)
1. Proceed with the product import and wait for it to finish.
1. After it is done, the price should be updated. Without the fix, prices won't be updated.

### [Add product tabs to product layout #35862](https://github.com/woocommerce/woocommerce/pull/35862)

1. Navigate to the new product management experience (`Products -> Add new (MVP)`)
2. Click the various tabs in the header to navigate between product sections (General/Pricing/etc)
3. Make sure that all content is shown and works as expected
4. Narrow your viewport to make sure that the header placement works with various screen sizes
5. Scroll down inside a given tab and then click another tab to make sure you're scrolled back to the top
   <img width="643" alt="Screen Shot 2022-12-06 at 11 53 38 AM" src="https://user-images.githubusercontent.com/10561050/206011597-7bbc8cce-ff12-4ea3-be79-6599ee051184.png">

### [Add help tip for Product Image and Product Gallery meta boxes #35834](https://github.com/woocommerce/woocommerce/pull/35834)

1. Open Add/Edit product page.
2. Verify the updated UI of the Product Image and Product Gallery meta boxes
   <img width="304" alt="image" src="https://user-images.githubusercontent.com/13437655/205759951-6d434ed0-28eb-40b5-a748-7fbcd324e358.png">

<img width="306" alt="image" src="https://user-images.githubusercontent.com/13437655/205760111-2b2af113-7a63-44a1-b9e9-195526b26106.png">

### [Add \_\_experimentalSelectControl suffix prop #35809](https://github.com/woocommerce/woocommerce/pull/35809)

1. Go to `Products` > `Add new (MVP)`
2. Verify the `Categories` select control renders properly

### [Automatically show attributes in Variations #35807](https://github.com/woocommerce/woocommerce/pull/35807)

1. Go to `Products` > `Add New` > `Product data` > `Attributes`
2. Add a custom attribute by clicking on `Add custom attribute`. Also add a few `values`.
3. Press `Save attributes`.
4. Press `Variations`.
5. You'll see an alert saying the number of variations that will be added.

![Screenshot 2022-12-01 at 16 45 47](https://user-images.githubusercontent.com/1314156/205145717-9e95ba66-1284-4436-9c8e-48b221e22d1e.png)

6. Verify that the attributes have been added correctly.

![Screenshot 2022-12-01 at 16 48 13](https://user-images.githubusercontent.com/1314156/205145920-c3bf4cba-19be-4d67-ad26-c481888a46f5.png)

### [Create ProductForm component to merge duplicated UI #35783](https://github.com/woocommerce/woocommerce/pull/35783)

1. Create a new product in New Product Management Experience.
2. Fill out all fields.
3. Click on 'Publish'.
4. You will be redirected to the Edit Product page.
5. Change all/some of the fields data.
6. Click 'Update'
7. Check if the Update occurred successfully

### [Add/35126 ces exit prompt settings #35761](https://github.com/woocommerce/woocommerce/pull/35761)

1. Make sure you have the `new-product-management-experience` feature flag enabled.
2. Make sure you have tracks enabled and also outputted in the console: localStorage.setItem( 'debug', 'wc-admin:\*' );
3. Go to **WooCommerce > Settings** and make some changes
4. Now go to another page like **WooCommerce > Home** and select **Leave** when it warns you about unsaved changes.
5. A notice should show on the new page that allows you to share feedback, something to the affect of `⚙️ Did you find the right setting?`
6. Click the share feedback and submit feedback, notice how the `wcadmin_ces_snackbar_view`, `wcadmin_ces_view`, and `wcadmin_ces_feedback` include the `ces_location` prop with the `outside` value.
7. The Modal description should say something to this effect: `We noticed you started changing store settings, then left. How was it? Your feedback will help create a better experience for thousands of merchants like you.`
   You may also want to try dismissing the notice and see if the prop has been added to `wcadmin_ces_snackbar_dismiss`
8. Now delete the `woocommerce_ces_shown_for_actions` option and disable tracking under **WooCommerce > Settings > Advanced > Woocommerce.com**
9. Make sure the notice doesn't show up for the above anymore and that `customer-effort-score-exit-page` in local storage does not get updated, but stays empty.

### [Add open on focus to attribute fields #35758](https://github.com/woocommerce/woocommerce/pull/35758)

1. Make sure you have the `new-product-management-experience` feature flag enabled (you can do so using the latest version of the Beta tester within the mono repo).
2. Go to **Products > Attributes** and add some attributes
3. Go to **Product > Add New** and scroll down to the attributes field
4. Select **Add first attribute** and select the attribute input field
5. The menu should open with the initial list of attributes
6. Select an attribute that contains a couple terms
7. Once selected the attribute term field should auto focus and open, it might initially show a loading icon, but then a list of terms.

### [Move file picker by clicking card into the MediaUploader component #35738](https://github.com/woocommerce/woocommerce/pull/35738)

1. go to Products > Add New (MVP)
2. Click the _Drag and drop_ area (not the `Choose images` button).
3. A file picker should be visible. Pick an image.
4. The selected image should be visible now in the gallery.
5. The _tracks_ event `wcadmin_product_images_add_via_file_upload_area` should be recorded
6. Continue with the product creation process. Confirm that it has been created correctly.
   ![Screen Capture on 2022-11-27 at 16-03-29](https://user-images.githubusercontent.com/1314156/204154670-47d8a03e-57c0-498e-85af-931fa792b228.gif)

### [Improve element stacking in modals on tablet and mobile #35733](https://github.com/woocommerce/woocommerce/pull/35733)

1. Got to `Products -> Add New (MVP)` page
2. Under Attributes section click `Add first attribute` button
3. The `Add attribute` modal should be shown
4. When on mobile screen the table's header should be hidden, the attribute and values field have labels and are stacked in rows while the trash icon remains on the right with 8px margin right.

<img width="390" alt="image" src="https://user-images.githubusercontent.com/13334210/204028803-2bdd8436-e1b4-4489-b2e4-f6d9b18f4a0b.png">

5. When on tablet screen the table's header should be hidden, the attribute and values field have labels and are stacked in rows while the trash icon remains on the right with 8px margin right.

<img width="768" alt="image" src="https://user-images.githubusercontent.com/13334210/204028641-d97cc082-dd20-452d-ae03-ab96ceb3aac9.png">

6. When on desktop screen the table's header should be shown, the attribute and values field don't have labels and are stacked in columns as well as the trash icon that has 8px margin right.

<img width="1137" alt="image" src="https://user-images.githubusercontent.com/13334210/204028735-a5d6c1ee-08db-46dc-a4f7-613dff45120a.png">

### [Update logo icon for Google Listings and Ads in onboarding marketing task #35732](https://github.com/woocommerce/woocommerce/pull/35732)

1. Make sure marketplace suggestion is turned off in WooCommerce Settings > Advanced > WooCommerce.com: `/wp-admin/admin.php?page=wc-settings&tab=advanced&section=woocommerce_com`.
2. Go to WooCommerce Onboarding Marketing task: `/wp-admin/admin.php?page=wc-admin&task=marketing`.
3. The Google Listings and Ads icon should be the "Big G" icon.
   <img width="939" alt="image" src="https://user-images.githubusercontent.com/417342/204018556-dd6a2920-f309-454d-a7bd-a37c61ac0a12.png">

### [CES exit prompt for product editing screens #35728](https://github.com/woocommerce/woocommerce/pull/35728)

1. make sure you have the `new-product-management-experience` feature flag enabled (you can do so using the latest version of the Beta tester within the mono repo).
2. Make sure you have tracks enabled and also outputted in the console: localStorage.setItem( 'debug', 'wc-admin:\*' );
3. Go to **Product > Add New** and make some changes
4. Now go to another page like **WooCommerce > Home** and select **Leave** when it warns you about unsaved changes.
5. A notice should show on the new page that allows you to share feedback, something to the affect of `We noticed you started editing a product, then left....`
6. Click the share feedback and submit feedback, notice how the `wcadmin_ces_snackbar_view`, `wcadmin_ces_view`, and `wcadmin_ces_feedback` include the `ces_location` prop with the `outside` value.
   You may also want to try dismissing the notice and see if the prop has been added to `wcadmin_ces_snackbar_dismiss`
7. Repeat steps 4-6 for all these pages: Product edit page, New product MVP page, edit product MVP page.
8. Now delete the `woocommerce_ces_shown_for_actions` option and disable tracking under **WooCommerce > Settings > Advanced > Woocommerce.com**
9. Make sure the notice doesn't show up for the above anymore and that `customer-effort-score-exit-page` in local storage does not get updated, but stays empty.

   https://user-images.githubusercontent.com/2240960/203960252-d8a73358-ec2b-405f-a953-55819956152f.mp4

### [Surface Amazon Pay as "Additional Payment Options" for UK/EU/JP #35726](https://github.com/woocommerce/woocommerce/pull/35726)

1. Use a fresh site
2. Set `woocommerce_show_marketplace_suggestions` option to `no`.
3. Go to OBW
4. Select "UK" as the store country
5. Complete OBW
6. Set up WCPay
7. Go to `WooCommerce > Home`
8. Go to `Set up additional payment options` task
9. Observe that `Amazon Pay` is displayed

![Screen Shot 2022-11-25 at 15 00 49](https://user-images.githubusercontent.com/4344253/203925436-ba501843-2398-4b85-b6dd-db4f57567d3f.png)

### [Allow the user to select multiple images in the Media Library #35722](https://github.com/woocommerce/woocommerce/pull/35722)

1. turn on the `new-product-management-experience`.
2. Go to `Products` > `Add New (MVP)` > `Images`.
3. Press `Choose images` and select more than one image (by pressing `command` and selecting them).
4. The selected images should be added to the gallery in the image section.
5. Repeated images won't be added.
6. Verify that the storybook works correctly.

![Screenshot 2022-11-25 at 10 02 22](https://user-images.githubusercontent.com/1314156/203991544-e5c25a09-b218-478e-b11c-c75adcabcaa1.png)

### [Add a bottom padding to the whole form #35721](https://github.com/woocommerce/woocommerce/pull/35721)

1. Go to `Products -> Add New (MVP)` page
2. The form has a fixed padding-bottom of 128 px on desktop and tablet/mobile.

Mobile/Tablet

<image src="https://user-images.githubusercontent.com/13334210/203864138-6e1e15a8-c128-4cbf-9d7d-a0b252953f51.png" />

Desktop

<image src="https://user-images.githubusercontent.com/13334210/203864175-fa62c2fc-995c-41b8-b6c1-e6c0f9ed7924.png" />

### [Align the field height across the whole form #35720](https://github.com/woocommerce/woocommerce/pull/35720)

1. Go to `Products -> Add New (MVP)` page
2. All form field controls should have the same height (36px). Without the fix, the attribute dropdown's height differs from the value picker in the Attributes modal (31 vs 38 px) as shown below:
   <img width="1110" alt="image" src="https://user-images.githubusercontent.com/79307566/201639033-cec6b63c-b834-41d7-aa7e-1a8fd9696ac6.png">

### [Fix price field currency symbol position #35718](https://github.com/woocommerce/woocommerce/pull/35718)

1. Go to `Products -> Add New (MVP)`
2. Any price input field should has
3. Currency unit follows the store's locale
4. The symbol aligned always left
5. The symbol color now is `gray-700`
6. The value is aligned right
7. Field formatting respects the store's setting, including thousand and decimal separators
8. On blur, commas are added when the user enters a value
9. On focus, we highlight the field's content
10. On focus, the user can press the up and down arrow keys to increase or decrease the value by 1

<video src="https://user-images.githubusercontent.com/13334210/203852582-01598c36-46a8-4a7c-b55b-9cdbca9b5329.mov"></video>

### [Update the summary placeholder text in the product management form. #35717](https://github.com/woocommerce/woocommerce/pull/35717)

1. Enable the new product management form.
2. Go to `wp-admin/admin.php?page=wc-admin&path=%2Fadd-product`.
3. Verify that the copy in the summary section is as follows:

<img width="761" alt="Screenshot 2022-11-24 at 19 29 23" src="https://user-images.githubusercontent.com/13561163/203848046-879ebd29-bb51-48ef-aff3-913b7fa48809.png">

### [Fix the gap in the featured product checkbox #35710](https://github.com/woocommerce/woocommerce/pull/35710)

1. Go to `Products` > `Add New (MVP)` > `Product details`.
2. Verify that the gap between the icon and the text is `8px`.

Before
![Screenshot 2022-11-24 at 09 50 22](https://user-images.githubusercontent.com/1314156/203788840-ce203b06-9663-442f-9c9f-aa8873faa083.png)

After
![Screenshot 2022-11-24 at 09 49 58](https://user-images.githubusercontent.com/1314156/203788868-cce9dd74-5d7e-4ea1-aa77-a73bd6bbbcaf.png)

### [Set editor mode on initialization to prevent initial text editor focus #35701](https://github.com/woocommerce/woocommerce/pull/35701)

1. Load the new product management experience ("Products -> Add new (MVP)")
2. On page load, make sure that the rich text editor toolbars are shown
3. Make sure that neither of the editors are focused
4. Make some changes inside an editor and make sure things continue to work as expected

### [Fade the value selection field in the Attributes modal when no attribute is added #35700](https://github.com/woocommerce/woocommerce/pull/35700)

1. Go to `Products -> Add New (MVP)` page
2. Under Attributes section click on `Add first attribute` button
3. The `Add attributes` modal should be shown.
4. By default if you don't select any attribute under the attribute search field then the attribute value field should be disabled and with 50% of opacity.
5. After selecting an attribute from the search field the value field should become enable and with it's normal colors.

<img width="921" alt="image" src="https://user-images.githubusercontent.com/13334210/203645436-f5236d13-7ea4-4d4f-848b-369b5c273211.png">

### [Add a blank space between the emoji and the message within a notice popup #35698](https://github.com/woocommerce/woocommerce/pull/35698)

1. Go to `Products -> Add New (MVP)` page
2. Create, update, save as draft a product and a notice should be shown.
3. If the notice message contains an emoji, it should has a visible blank space between the emoji and the message.
4. Like: `🎉 Product successfully updated.`

### [Add/35300 ces feedback product mvp #35690](https://github.com/woocommerce/woocommerce/pull/35690)

1. make sure you have the `new-product-management-experience` feature flag enabled (you can do so using the latest version of the Beta tester within the mono repo).
2. Make sure you have tracks enabled and also outputted in the console: localStorage.setItem( 'debug', 'wc-admin:\*' );
3. Go to Products > Add New (MVP)
4. In the top right click the 3 dots and click the **Share feedback** button
5. This should show the CES modal asking **How's your experience with the product editor?**
6. Answer it with your console open, this should trigger a `ces_feedback` track with the `new_product` action.
7. Now check if the CES footer still works by making sure the `woocommerce_ces_product_mvp_ces_action` option is removed
8. Save a product which should show the CES footer bar and click the **Share feedback** this should still correctly show the CES modal.

### [Add additional question to CES modal #35680](https://github.com/woocommerce/woocommerce/pull/35680)

![image](https://user-images.githubusercontent.com/444632/203452714-f79ffc1f-11d9-4f1c-a071-1fc958a70f6e.png)

1. Run `localStorage.setItem( 'debug', 'wc-admin:tracks' );` in the console to view tracks events.
2. Complete the steps below to trigger each CES event, and then click "Give feedback" in the notice at the lower-left corner. Ensure that the modal appears as it does in the screenshot above, and the verbiage of the questions and title make sense for that event.
3. For each event, observe the console and ensure that the tracks event `wcadmin_ces_feedback` fires with the correct `action`, `score`, `score_second_question` and `score_combined` properties.

#### Change settings

- Navigate to `WooCommerce -> Settings` and change any setting.
- Click "Give feedback" in notice that appears in the bottom-left and complete steps 3-4 above.

#### Add attribute

- Go to Products > Attributes.
- Add a new attribute.
- Click "Give feedback" in notice that appears in the bottom-left and complete steps 3-4 above.

#### Add product category

- Go to Products > Categories.
- Add a new category.
- Click "Give feedback" in notice that appears in the bottom-left and complete steps 3-4 above.

#### Add product tag

- Go to Products > Tags.
- Add a new tag.
- Click "Give feedback" in notice that appears in the bottom-left and complete steps 3-4 above.

#### Add new product

- Go to Products > Add new.
- Create your first product and hit "publish."
- Click "Give feedback" in notice that appears in the bottom-left and complete steps 3-4 above.

#### Update product

- Go to Products > All Products.
- Click the product you just created.
- Update title or description in any way and hit "publish."
- Click "Give feedback" in notice that appears in the bottom-left and complete steps 3-4 above.

#### Update order

- Go to WooCommerce > Orders.
- Click "Add Order," add the product you just created, and change status to "processing."
- Click "Create."
- Click "Give feedback" in notice that appears in the bottom-left and complete steps 3-4 above.

#### Search

- Go to Products > All Products
- Enter any term into search field in top-right and hit enter.
- Click "Give feedback" in notice that appears in the bottom-left and complete steps 3-4 above.

#### Import products

- Go to Products > All Products.
- Click the "Export" button at the top.
- Click "Generate CSV."
- Go to Products > All Products.
- Click the "Import" button at the top.
- Select the CSV you just generated, and click "Continue."
- Click "Run the importer."
- Click "Give feedback" in notice that appears in the bottom-left and complete steps 3-4 above.

#### Filter Analytics

- Go to Analytics > (any report)
- Enter any filter above and click "Up- Click "Give feedback" in notice that appears in the bottom-left and complete steps 3-4 above.date."
- Click "Give feedback" in notice that appears in the bottom-left and complete steps 3-4 above.

#### Setup task list

- Complete the setup task list on the Homescreen
- You should see this simple CES component displayed:
  ![image](https://user-images.githubusercontent.com/444632/203455402-b15d934f-f33c-462b-81c8-c3ec15aa33f2.png)
- Select a score of 1-2.
- Observe the CES modal open and complete steps 3-4 above.

### [Fix/unsaved prompt #35657](https://github.com/woocommerce/woocommerce/pull/35657)

1. Go to `Products -> Add New (MVP)` page
2. After change any product field you should publish the product and get redirected to product edit page without seen any prompt modal.

### [Add Denmark postcode validation #35653](https://github.com/woocommerce/woocommerce/pull/35653)

1. Go to the checkout page to finish your order.
2. Select Denmark as the billing (or shipping) country.
3. Paste the postcode in the wrong format (like `DK-3900`).
4. Try to complete the purchase.
5. You get a notification about the wrong Postal code.
6. Change the postal code to the valid one (like `1448` or `DK-1448`).
7. You are able to complete the purchase.

### [Add/35129 product mvp ces #35652](https://github.com/woocommerce/woocommerce/pull/35652)

1. make sure you have the `new-product-management-experience` feature flag enabled (you can do so using the latest version of the Beta tester within the mono repo).
2. Make sure you have tracks enabled and also outputted in the console: localStorage.setItem( 'debug', 'wc-admin:\*' );
3. Go to Products > Add New (MVP)
4. Add a name and click Save draft
5. A bar in the footer should show up saying: `You're using the new product editor (currently in development). How is your experience so far?` and give the option to share feedback
6. Refresh the page, the bar should show up again after the product has been loaded.
7. When clicking share feedback the CES modal should show up. You can fill it out and click Send
8. This should trigger a track event with `new_product` action and the score.
9. The bar should stay put after submitting feedback
10. Now click Publish and enter feedback again, this should trigger the `new_product` action once finished.
11. The feedback footer should still show up after, even after refresh.
12. Now click the x or `Turn it off` on the notice, the notice should not show up there after, also on refresh.

If you wanted to re-test you can delete the `woocommerce_ces_product_mvp_ces_action` option.

    https://user-images.githubusercontent.com/2240960/203027445-7963d073-37a6-45ee-9e11-7a54678cd03c.mp4

### [Fix missing tooltip in admin orders table. Fixes #33228 #35638](https://github.com/woocommerce/woocommerce/pull/35638)

1. Create an order in WP Admin.
1. In WooCommerce > Orders, in the order list, hover on the status button of the order.
1. Verify that you can see that order note in the tooltip:
   ![see screen shot](![U6yDw6.png](https://user-images.githubusercontent.com/4509348/209173246-6a993aa3-206f-4efc-9802-966c7293ec2c.png)+)
   ![img](![SLKzDa.png](https://user-images.githubusercontent.com/4509348/209173247-eaea9bb4-4abd-476c-ac53-5360cf96c1d6.png)+)

### [Add a confirmation modal when the user tries to navigate away with unsaved changes #35625](https://github.com/woocommerce/woocommerce/pull/35625)

1. Go to `Products -> Add New (MVP)`
2. Change any field without saving it
3. Try to leave the page
4. A confirmation dialog should be shown preventing you from leaving the page without saving the changes first

### [Add responsiveness to product form header #35623](https://github.com/woocommerce/woocommerce/pull/35623)

1. Navigate to the new product page `Products -> Add new (MVP)`
2. Check that the header is unchanged on larger screens
3. Narrow your viewport to < 782px.
4. Note the styling changes
5. Under the "Publish" menu button group, check that Save draft / Switch to draft and Preview options are shown

<img width="282" alt="Screen Shot 2022-11-17 at 5 40 55 AM" src="https://user-images.githubusercontent.com/10561050/202502411-8f324314-5b09-49fb-abc4-91a36ad80e7e.png">
<img width="439" alt="Screen Shot 2022-11-17 at 5 40 45 AM" src="https://user-images.githubusercontent.com/10561050/202502413-6f348ea8-197f-4815-93bf-7d6830d18132.png">
<img width="437" alt="Screen Shot 2022-11-17 at 5 40 42 AM" src="https://user-images.githubusercontent.com/10561050/202502416-e3b6a879-8fc4-4e96-a786-9d0f89b57d25.png">

### [Add support for the Product by attribute template #35617](https://github.com/woocommerce/woocommerce/pull/35617)

**Non-FSE theme**

1. Enable the `Storefront` theme (or any non-FSE theme).
2. Make sure on `/wp-admin/edit.php?post_type=product&page=product_attributes` that you have an attribute with the `Enable archive?` option **checked**. Otherwise, create one.
3. On `/wp-admin/edit.php?post_type=product&page=product_attributes` access the attribute terms by clicking on `Configure terms`.
4. If it does not have terms, create one.
5. Click on the `View` option under your term to go to the frontend page of the attribute, you should see the default template loaded.
6. Go to your theme and add a template file on the root with the name `taxonomy-product_attribute.php` and add some identifiable content. Save the file.
7. Reload the page you opened on step 5. You should see the content of the new `taxonomy-product_attribute.php` template file you added to the theme.

**FSE theme**

1. Clone and enable the `trunk` version of `woocommerce-blocks` (since the work on this PR is also needed https://github.com/woocommerce/woocommerce-blocks/pull/7660)
2. Enable the `TT2` theme (or any other FSE theme).
3. Make sure on `/wp-admin/edit.php?post_type=product&page=product_attributes` that you have an attribute with the `Enable archive?` option **checked**. Otherwise, create one.
4. On `/wp-admin/edit.php?post_type=product&page=product_attributes` access the attribute terms by clicking on `Configure terms`.
5. If it does not have terms, create one.
6. Click on the `View` option under your term to go to the frontend page of the attribute, you should see the default template loaded.
7. Go to your theme and add a template file inside the `templates` folder of your theme called `taxonomy-product_attribute.html` and add some identifiable content. Save the file.
8. Reload the page you opened on step 6. You should see the content of the new `taxonomy-product_attribute.html` template file you added to the theme.

### [Add/35173 category field improvements #35606](https://github.com/woocommerce/woocommerce/pull/35606)

1. Go the Add New (MVP) product page
2. Click on Categories field
3. A dropdown menu with the category list should be shown

<video src="https://user-images.githubusercontent.com/13334210/202287612-aaa2c7dd-9390-4e26-a116-67bc40ad0bed.mov"></video>

### [Add product settings menu to new product management experience #35592](https://github.com/woocommerce/woocommerce/pull/35592)

1. Navigate to the new product management experience ( Products -> Add new (MVP) )
2. Click on the Settings cog icon in the top right inside the header.
3. Note the menu opens with the option to enable reviews and update menu order
4. Toggle the “Advanced” section to make sure that it opens and closes as expected
5. Attempt to close the settings menu with both the cross (“x”) and the settings cog button.
6. Check that “Enable reviews” is checked by default on new products
7. Update the “Enable reviews” and “Menu order” settings and update or publish the product
8. Refresh the page and make sure that your settings persist.

<img width="315" alt="Screen Shot 2022-11-05 at 11 56 48 AM" src="https://user-images.githubusercontent.com/10561050/201942852-db845283-4689-4352-acdf-16de6605673b.png">

### [Adapt the width of the pricing fields #35545](https://github.com/woocommerce/woocommerce/pull/35545)

1. Go to the new Add Product page (/wp-admin/admin.php?page=wc-admin&path=%2Fadd-product)
2. Check if the width of the pricing fields are 50% when the screen width is larger than 1032px
3. Adjust the screen width to a smaller value and check if the width of the pricing fields turn into 100%

![Image](https://user-images.githubusercontent.com/13561163/201067060-ff8e62e5-577c-437e-bc30-31642c48c059.png)

<img width="826" alt="Screenshot 2022-11-15 at 21 15 37" src="https://user-images.githubusercontent.com/13561163/202016858-554ada6c-7780-4fb4-823e-e212a903f300.png">

### [Add one-click installation for recommended extensions in multichannel Marketing page #35542](https://github.com/woocommerce/woocommerce/pull/35542)

1. Enable WooCommerce Multichannel Marketing experience in WooCommerce Settings > Advanced > Features (`/wp-admin/admin.php?page=wc-settings&tab=advanced&section=features`).
1. Go to Marketing page at `/wp-admin/admin.php?page=wc-admin&path=%2Fmarketing`.
1. In the "Discover more marketing tools", find a plugin with "Install plugin" button, and click on the button.
   - The button should become busy.
   - All the other "Install plugin" and "View details" buttons should become disabled.
   - The plugin should be installed and activated automatically.
   - There should be a successful notice message in the bottom left corner.
     - If there is an error, there should be an error notice message in the bottom left corner. You can try this out by hardcoding a non-existing plugin slug in the code.
   - The plugin should then be removed from "Discover more marketing tools" card.
   - The plugin should appear in the "Installed extensions" card.
1. In the "Discover more marketing tools", find a plugin with "View details" button, and click on the button.
   - The browser tab should navigate to the product page on WooCommerce.com

https://user-images.githubusercontent.com/417342/201116343-64597380-8ac3-42ff-9b00-6441a7ee3ae3.mp4

### [Fix unread notes count in inbox panel #35396](https://github.com/woocommerce/woocommerce/pull/35396)

1. Create a site with at least 1 or more unread notes
2. Visit the home page and scroll down to see the notes
3. Note that unread notes are marked as read on viewing
4. Note that the count of notes in the inbox panel header reflects unread notes (all unread notes, not just the visible ones prior to loading the remaining notes).

<img width="411" alt="Screen Shot 2022-10-28 at 12 44 52 PM" src="https://user-images.githubusercontent.com/10561050/198719641-d03e873e-b236-4bb9-b2aa-1444b22fbad1.png">

### [Open file picker by clicking card #35358](https://github.com/woocommerce/woocommerce/pull/35358)

1. go to Products > Add New (MVP)
2. Click the _Drag and drop_ area (not the `Choose images` button).
3. A file picker should be visible. Pick an image.
4. The selected image should be visible now in the gallery.
5. The _tracks_ event `wcadmin_product_images_add_via_file_upload_area` should be recorded
6. Continue with the product creation process. Confirm that it has been created correctly.

![Screen Capture on 2022-11-01 at 16-22-58](https://user-images.githubusercontent.com/1314156/199320786-1094e9dd-9b7f-4bf3-a160-b3ecd0fe0990.gif)

### [Remove welcome to woocommerce for store users note #35342](https://github.com/woocommerce/woocommerce/pull/35342)

1. Visit the homepage with `from_calypso` appended to the URL. `wp-admin/admin.php?page=wc-admin&from_calypso=1`
1. Install a plugin like [WP Crontrol](https://wordpress.org/plugins/wp-crontrol/)
1. Under Tools -> Cron Events, run wc_admin_daily
1. Make sure the note with a title of "Welcome to your new store management experience" has not been added

### [Create attribute within the new product MVP #35100](https://github.com/woocommerce/woocommerce/pull/35100)

1. make sure you have the `new-product-management-experience` feature flag enabled (you can do so using the latest version of the Beta tester within the mono repo).
2. Go to **Products > Add new (MVP)** and fill out some of the initial details like name and price
3. Scroll down and click **Add first attribute** in the attributes section
4. Now write a random name in the attribute search field in the table, of an attribute that doesn't exist.
5. The 'Create "your new attribute name"' should show as an option
6. Click that and the new item should show as selected and the term field should focus
7. With `localStorage.setItem( 'debug', 'wc-admin:*' );` run prior, it should show that a `product_attribute_add_custom_attribute` has been fired.
8. Start adding attribute terms, this dropdown should initial be blank and any text you put in will show up as a `Create "text"` option, allowing you to add several new items.
9. Click **Add** the custom attribute should show correctly in the main list, now hit `Update` or `Publish`
10. Go to old product editor and load the same product you just saved, check the attributes tab and make sure the custom one's show up correctly.

https://user-images.githubusercontent.com/2240960/195870763-a609958f-b3ab-4515-a498-25660423b5c9.mp4

### [Fix attribute taxonomy sort order meta key #34645](https://github.com/woocommerce/woocommerce/pull/34645)

Start with trunk/start without this change:

1. Via **Products ▸ Attributes**, create some product attributes and terms.
   - For at least two different attributes, apply custom ordering.
   - Via the **Configure Terms** screen, go ahead and re-order the terms.
2. Apply a range of those same terms (for at least two different attributes) to one of your products.
   - If you visit the single product page and open the **Additional Information** tab, you should see these terms.
   - The custom ordering you applied in the admin screen should be respected here (if you have applied the terms `a` and `b`, but `b` has been custom ordered to display before `a`, that should also apply on the frontend).

Now switch to this branch:

1. Create a new attribute and terms, apply some custom ordering, then apply this new attribute and some of those terms to the same product.
2. Edit **one** of the existing attributes (that you worked on at the start), re-order some of its terms.
3. Visit the single product page: ordering should be respected for the new attribute terms, the existing terms that you re-ordered, and the existing term where you did not change the order.

Some screenshots etc, in case helpful when trying to find some of the locations referenced above:

| Asset                                                                                                                                              | Notes                                    |
| -------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------- |
| ![Additional info tab (single product page)](https://user-images.githubusercontent.com/3594411/203642892-73543e1a-aa0f-4922-9e0e-d4039e85e4a4.png) | Single product page: additional info tab |
| ![Configure terms](https://user-images.githubusercontent.com/3594411/203642895-5c94c466-2920-4b48-add4-56ba462c2c0a.png)                           | Admin screen: configure terms link       |
| ![🎥  Reordering terms](https://user-images.githubusercontent.com/3594411/203642898-69ca8432-3d0f-41cb-b05d-11b277a5514d.mov)                      | Screencast (how re-ordering terms works) |

### [check if post_type exists #34501](https://github.com/woocommerce/woocommerce/pull/34501)

1. Enable tracking via **WooCommerce ▸ Settings ▸ Advanced ▸ WooCommerce.com**.
2. Optionally, install and activate [Query Monitor](https://wordpress.org/plugins/query-monitor/) (makes it easy to see errors—but you can use some other tool or method if you prefer).
   - If you do choose to use Query Monitor, you will probably also want to ensure you can see your admin toolbar while in the block editor.
   - To do this, configure the editor so it is **not** operating in full-screen mode:

<img width="325" alt="blocks-full-screen" src="https://user-images.githubusercontent.com/3594411/204659210-ead425e6-c5d8-4f4f-b974-d74558e2a8fb.png">

3. Try adding a new post via **Posts ▸ Add New**.
   - With this change, everything should be fine!
   - Without this change, you may observe a warning about **Undefined array key "post_type"**:

<img width="542" alt="undefined-array-key" src="https://user-images.githubusercontent.com/3594411/204659314-31125267-7ae3-4945-b024-548c5e2e7390.png">

### [Fix product attributes lookup data and filter by attribute widget with non-ASCII named attributes #34432](https://github.com/woocommerce/woocommerce/pull/34432)

1. Start with PHP 8.
1. Use Storefront theme.
1. Install the [Classic Widgets](https://wordpress.org/plugins/classic-widgets/) plugin.
2. Make sure that you have product attributes lookup table enabled, including the option for direct updates (Settings - Products - Advanced).
   ![image](https://user-images.githubusercontent.com/937723/186134938-c54b3db3-8182-45f4-b145-c69428393633.png)
3. Create a global product attribute named 大きさ with these three terms: 中 大 小
4. Go to _Appearance > Widgets_, and add a "Filter Products by Attribute" widget (not the "Filter by attribute" block) for the above anywhere in the shop (could be in the header, footer, sidebar, etc).
5. Create a variable product that uses that attribute for variations (with all three terms), but create only one variation for 大
6. Save the product.
7. Create a second variable product that uses that attribute for variations, this time with only one variation for 小
8. Go to Status - Tools and run "Regenerate the product attributes lookup table", either for the entire table or for each of the products you just created.
1. Go to WooCommerce > Status > Scheduled Actions, and wait for the action `woocommerce_run_product_attribute_lookup_regeneration_callback` to be run and completed.
9. Go to the shop page, and verify that the widget shows correct information:
   ![FilterByJapaneseSize2](https://user-images.githubusercontent.com/937723/186136107-ab4a1bb4-e4dc-4645-b9bd-cad4cc9771c2.png)
1. Repeat this test on PHP 7.4.

### [Fix payment instruction location in on-hold email (#31880) #31886](https://github.com/woocommerce/woocommerce/pull/31886)

1. Set up an offline payment method like BACS.
2. Create an order using the offline payment method.
3. Open the received on-hold email sent to the customer.

![screenshot](https://user-images.githubusercontent.com/8669864/153563844-6cbf2602-8e35-45be-ac39-903095cab5ca.png)