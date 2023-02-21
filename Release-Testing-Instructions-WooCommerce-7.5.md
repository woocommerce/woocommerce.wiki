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
**_Slack Workflow: WooCommerce Admin Start Manage_**

--
### [Add SlotFill for marketing overview screen](https://href.li/?https://github.com/woocommerce/woocommerce/pull/36828) #36828
**_Slack Workflow: WooCommerce Admin Start Manage_**

1. Install marketing plugins such as [Google Listings & Ads](https://woocommerce.com/products/google-listings-and-ads/)
1. Go to WooCommmerce > Marketing > Overview
1. Observe the demo fill should look like the above screencap
https://user-images.githubusercontent.com/4344253/218641327-2c9c0f85-7565-4857-93c2-291207bd8c51.mov

--
### [Have “Grow your store” appear first in marketing task by default](https://href.li/?https://github.com/woocommerce/woocommerce/pull/36826) #36826
**_Slack Workflow: WooCommerce Admin Start Manage_**

--
### [Disable product info in Status Widget when stock management is disabled](https://href.li/?https://github.com/woocommerce/woocommerce/pull/36703) #36703
**_Slack Workflow: WooCommerce Admin Start Manage_**

--
### [Make state optional for BG and HU](https://href.li/?https://github.com/woocommerce/woocommerce/pull/36701) #36701
**_Slack Workflow: WooCommerce Admin Start Manage_**

--
### [FlexSlider legacy browser code clean-up](https://href.li/?https://github.com/woocommerce/woocommerce/pull/36690) #36690
**_Slack Workflow: WooCommerce Admin Start Manage_**

--
### [Fixing issue preventing import products CES exit page from firing](https://href.li/?https://github.com/woocommerce/woocommerce/pull/36656) #36656
**_Slack Workflow: WooCommerce Admin Start Manage_**

--
### [Remove opinionated styles from buttons in block themes so they inherit theme styles more accurately](https://href.li/?https://github.com/woocommerce/woocommerce/pull/36651) #36651
**_Slack Workflow: WooCommerce Admin Start Manage_**

--
### [Show attribute creation form when there are no attributes](https://href.li/?https://github.com/woocommerce/woocommerce/pull/36606) #36606
**_Slack Workflow: WooCommerce Admin Start Manage_**

--
### [Update default payment gateway list](https://href.li/?https://github.com/woocommerce/woocommerce/pull/36550) #36550
**_Slack Workflow: WooCommerce Admin Start Manage_**

--
### [Add Channels card into Multichannel Marketing page](https://href.li/?https://github.com/woocommerce/woocommerce/pull/36541) #36541
**_Slack Workflow: WooCommerce Admin Start Manage_**

--
### [Code refactor on marketing components](https://href.li/?https://github.com/woocommerce/woocommerce/pull/36540) #36540
**_Slack Workflow: WooCommerce Admin Start Manage_**

--
### [Add date sorting configuration for Analytics](https://href.li/?https://github.com/woocommerce/woocommerce/pull/36492) #36492
**_Slack Workflow: WooCommerce Admin Start Manage_**

--
### [Update cart form quantity and coupon code input style](https://href.li/?https://github.com/woocommerce/woocommerce/pull/29122) #29122
**_Slack Workflow: WooCommerce Admin Start Manage_**

--