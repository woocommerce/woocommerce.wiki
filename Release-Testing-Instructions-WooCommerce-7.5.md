WooCommerce 7.5 includes:

- [WooCommerce Blocks Updates](#woocommerce-blocks-updates)
- [WooCommerce Core Updates](#woocommerce-core-updates)

---

## WooCommerce Blocks Updates

**_Slack Workflow: WooCommerce Blocks_**

Blocks 9.4.2 [Testing instructions](https://github.com/woocommerce/woocommerce-blocks/blob/trunk/docs/internal-developers/testing/releases/942.md)

Blocks 9.5.0 [Testing instructions](https://github.com/woocommerce/woocommerce-blocks/blob/trunk/docs/internal-developers/testing/releases/950.md)

Blocks 9.6.0 [Testing instructions](https://github.com/woocommerce/woocommerce-blocks/blob/trunk/docs/internal-developers/testing/releases/960.md)

Blocks 9.6.1 [Testing instructions](https://github.com/woocommerce/woocommerce-blocks/blob/trunk/docs/internal-developers/testing/releases/961.md)

Blocks 9.6.2 [Testing instructions](https://github.com/woocommerce/woocommerce-blocks/blob/trunk/docs/internal-developers/testing/releases/962.md)

Blocks 9.6.3 [Testing instructions](https://github.com/woocommerce/woocommerce-blocks/blob/trunk/docs/internal-developers/testing/releases/963.md)

Blocks 9.6.4 [Testing instructions](https://github.com/woocommerce/woocommerce-blocks/blob/release/9.6.4/docs/internal-developers/testing/releases/964.md)

Blocks 9.6.5 [Testing instructions](https://github.com/woocommerce/woocommerce-blocks/blob/release/9.6.4/docs/internal-developers/testing/releases/965.md)

---

## WooCommerce Core Updates

### _When we link directly to a Pull Request, please use the testing instructions in that Pull Request. If it mentions something like "Load this branch" you can assume the release you are testing._

### [Product editor: disable the feature in advanced Settings.](https://href.li/?https://github.com/woocommerce/woocommerce/pull/36894) #36894
**_Slack Workflow: WooCommerce Admin Start Manage_**

--
### [Fix inconsistent colors products task icons](https://href.li/?https://github.com/woocommerce/woocommerce/pull/36889) #36889
**_Slack Workflow: WooCommerce Admin Start Manage_**

--
### [Temporary remove free trial terms from Avalara tax task](https://href.li/?https://github.com/woocommerce/woocommerce/pull/36888) #36888
**_Slack Workflow: WooCommerce Core_**

--
### [Add fills prop to useSlot return object to fix task list bugs in WP 6.2](https://href.li/?https://github.com/woocommerce/woocommerce/pull/36887) #36887
**_Slack Workflow: WooCommerce Admin Start Manage_**

1. Use WP 6.1.1.
1. Start with OBW.
1. Go to the "Product Types" step.
1. Select all Product Type and Click Continue.
1. Go to "Business Details" > "Free features"
1. Uncheck "WooCommerce Payments" if it's included in business features
1. Complete OBW.
1. Go to Woocommerce > Home page
1. Click on "Add to my store" option from Task list.
1. Observe that it pops up a Would you like to add the following paid features to your store now? modal, instead of showing a blank page.
1. Navigate to wp-admin/admin.php?page=wc-admin&task=payments&id=bacs
1. Observe that the page shows the "Add your bank details" form.
1. Go to WooCommerce > Home
1. In the Home task list, click "Set up payments".
1. Notice that the "Back" button text is "Set up payments".
1. Observe that the button beside "Direct bank transfer" is labeled "Get started".

Please tests the same steps (2-14) on the latest WP 6.2 version
![image](https://user-images.githubusercontent.com/105309450/220418178-c5e76088-b823-4eb5-9d4b-afe39d84c8c4.png)
![image](https://user-images.githubusercontent.com/105309450/220418209-51f4566b-133b-4a8c-a656-35f7c30bb8f8.png)
![image](https://user-images.githubusercontent.com/105309450/220418228-2e94c64b-7ccf-41fc-beea-2ddfbd9c8ff2.png)

--
### [Remove Facebook/Meta from grow your store list](https://href.li/?https://github.com/woocommerce/woocommerce/pull/36886) #36886
**_Slack Workflow: WooCommerce Core_**

--
### [Switched matching of screen ID with the untranslated string.](https://href.li/?https://github.com/woocommerce/woocommerce/pull/36854) #36854
**_Slack Workflow: WooCommerce Core_**

--
### [Add SlotFill for marketing overview screen](https://href.li/?https://github.com/woocommerce/woocommerce/pull/36828) #36828
**_Slack Workflow: WooCommerce Core_**

--
### [Have “Grow your store” appear first in marketing task by default](https://href.li/?https://github.com/woocommerce/woocommerce/pull/36826) #36826
**_Slack Workflow: WooCommerce Core_**

--
### [Disable product info in Status Widget when stock management is disabled](https://href.li/?https://github.com/woocommerce/woocommerce/pull/36703) #36703
**_Slack Workflow: WooCommerce Core_**

--
### [Make state optional for BG and HU](https://href.li/?https://github.com/woocommerce/woocommerce/pull/36701) #36701
**_Slack Workflow: WooCommerce Core_**

--
### [FlexSlider legacy browser code clean-up](https://href.li/?https://github.com/woocommerce/woocommerce/pull/36690) #36690
**_Slack Workflow: WooCommerce Core_**

1. Go to a Single Product Page with a desktop browser.
1. Click on a slider image thumbnail different from the currently selected one and check if the slider changes images correctly.
1. Use Left/Right arrow keys to check if the slider changes images correctly.

--
### [Fixing issue preventing import products CES exit page from firing](https://href.li/?https://github.com/woocommerce/woocommerce/pull/36656) #36656
**_Slack Workflow: WooCommerce Admin Start Manage_**

--
### [Remove opinionated styles from buttons in block themes so they inherit theme styles more accurately](https://href.li/?https://github.com/woocommerce/woocommerce/pull/36651) #36651
**_Slack Workflow: WooCommerce Core_**

--
### [Show attribute creation form when there are no attributes](https://href.li/?https://github.com/woocommerce/woocommerce/pull/36606) #36606
**_Slack Workflow: WooCommerce Core_**

--
### [Update default payment gateway list](https://href.li/?https://github.com/woocommerce/woocommerce/pull/36550) #36550
**_Slack Workflow: WooCommerce Admin Start Manage_**

--
### [Add Channels card into Multichannel Marketing page](https://href.li/?https://github.com/woocommerce/woocommerce/pull/36541) #36541
**_Slack Workflow: WooCommerce Core_**

--
### [Code refactor on marketing components](https://href.li/?https://github.com/woocommerce/woocommerce/pull/36540) #36540
**_Slack Workflow: WooCommerce Core_**

--
### [Update cart form quantity and coupon code input style](https://href.li/?https://github.com/woocommerce/woocommerce/pull/29122) #29122
**_Slack Workflow: WooCommerce Core_**

1. Use Twenty Twenty One Theme
1. Go to your WooCommerce cart.
1. Check the quantity and coupon code inputs.

Before:
![image](https://user-images.githubusercontent.com/105309450/220429767-b53a1623-ecfc-43f5-911f-457221bf6bb7.png)
![image](https://user-images.githubusercontent.com/105309450/220429789-204e4dff-354b-4d58-865c-3bc3ca41893d.png)

After:
![image](https://user-images.githubusercontent.com/105309450/220429834-c8a971a4-24c1-4f28-819e-d689e7d9e030.png)
![image](https://user-images.githubusercontent.com/105309450/220429866-4672c77b-b1f7-484c-881c-131dfea5c1cc.png)

✍🏼 Note that, since this PR was originally created, there have been other changes in WooCommerce and in Twenty Twenty-One. Currently, the quantity input will generally have a size attribute set and therefore, in many cases, you may not discern a difference with that input. You should however notice the coupon code is widened:
![image](https://user-images.githubusercontent.com/105309450/220429928-3ea60e68-6259-40e5-ad55-8bde75f29e4b.png)

--