WooCommerce 6.1 includes:

- [WooCommerce Admin Updates](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-6.1#woocommerce-admin-updates)
- [WooCommerce Blocks Updates](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-6.1#woocommerce-blocks-updates)
- [WooCommerce Core Updates](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-6.1#woocommerce-core-updates)

## WooCommerce Admin Updates:

**Smoke testing**

1. Make sure the task lists and all tasks are returned as expected
2. Go to Products->Help (tab)->Setup Wizard
3. Attempt to Disable/Enable the task lists and make sure these actions work as expected
4. Smoke test the task list, viewing, snoozing, dismissing, and undoing those actions

### Inbox - Read notes

1. Go to WooCommerce home screen
2. Interact with a note by clicking on its title or action buttons.
3. Return to the WooCommerce home screen
4. See that the note is in a read state, with duller appearance.

### Inbox - Dismiss single note

1. Go to WooCommerce home screen
2. Dismiss a single note using the "Dismiss" button when hovering over a note.
3. See the "Message dismissed" notification.
4. Click "Undo" on the notification.
5. See the note returns to inbox.
6. Dismiss the note again.
7. Re-load the WooCommerce home screen.
8. See that the note no longer appears.

### Inbox - Activity menu

1. Go to WooCommerce products screen
2. On Menu bar, see that "Activity" menu item exists in top right corner.
3. Click "Activity" menu item.
4. See notes appear in panel.

### Inbox - Dismiss all notes

1. Go to WooCommerce home screen
2. On "Inbox" heading panel, click kebab menu (3 dots).
3. Click "Dismiss all".
4. On confirmation dialog, press "Cancel" button.
5. See that notes still remain.
6. Dismall all notes again and press "Yes, dismiss all" on confirmation dialog.
7. See that all notes are removed.

### Onboarding Workflow - Add number of employees field

1. Go to step 4 of the OBW (Business details).
2. Under `Currently selling elsewhere?` select any option other than "No".
3. A drop-down list with the following options should be visible:

```
It's just me
<10
10-50
50-250
+250
I'd rather not say
```

4. Select one of those options and fill out the rest of the options.
5. Open the browser devtools, go to the `Console` and enable the debug messages. You can do this by running `localStorage.setItem( 'debug', 'wc-admin:*' );` in the `Console` and looking for the verbose console messages.

![](https://user-images.githubusercontent.com/71906536/146805192-e1013b6c-daea-4664-9872-09d6236f6a81.png)

Make sure the `debug` level is selected to be able to see the messages:

![](https://user-images.githubusercontent.com/71906536/146805281-98de58c3-8be5-4f19-a14c-f607b151dffb.png)

6. Verify that the event `wcadmin_storeprofiler_store_business_details_continue_variant` is recorded with the property `number_employees` after pressing `Continue`.

## WooCommerce Blocks Updates:

### Blocks 6.4.0
- [Testing instructions](https://github.com/woocommerce/woocommerce-gutenberg-products-block/blob/trunk/docs/testing/releases/640.md#feature-plugin-and-package-inclusion-in-woocommerce)

### Blocks 6.5.0
- [Testing instructions](https://github.com/woocommerce/woocommerce-gutenberg-products-block/blob/trunk/docs/testing/releases/650.md#feature-plugin-and-package-inclusion-in-woocommerce)

## WooCommerce Core Updates:

###  Make the setting's name for default customer location more accurately reflect the effect of it. [#31383](https://github.com/woocommerce/woocommerce/pull/31383/files)

1. Go to WooCommerce > Settings and check the new string is present in the `Default customer location` section in the General settings section. Previously it was `Shop base address` in the dropdown, now it should be `Shop country/region`.
2. Check that there is no change in the Tax section under `Calculate tax based on` dropdown (it should still say `Shop base address`.

###  Fix errant stock adjustment when saving partially refunded orders. [#31172](https://github.com/woocommerce/woocommerce/pull/31172) 

1. Create an order for 2 products with set stock levels (products with manage stock enabled and an inventory quantity)
2. Refund one of the products on the order and select the "restock refunded items" option.
3. Notice the note is added confirming the stock has been restored.
4. Update the order (click "update").
5. Verify there is not a new note indicating the stock level has been reduced again.
6. Verify the product inventory levels have not changed (beyond the restocking) by checking the product edit screen.
