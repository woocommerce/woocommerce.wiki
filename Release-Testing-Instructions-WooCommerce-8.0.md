WooCommerce 8.0 includes:

- [WooCommerce Blocks Updates](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-8.0#woocommerce-blocks-updates)
- [WooCommerce Core Updates](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-8.0#woocommerce-core-updates)

# WooCommerce Blocks Updates

_Slack Workflow: WooCommerce Blocks_

- [Blocks 10.5.0](https://github.com/woocommerce/woocommerce-blocks/blob/trunk/docs/internal-developers/testing/releases/1050.md)
- [Blocks 10.6.0](https://github.com/woocommerce/woocommerce-blocks/blob/trunk/docs/internal-developers/testing/releases/1060.md)
- [Blocks 10.6.1](https://github.com/woocommerce/woocommerce-blocks/blob/trunk/docs/internal-developers/testing/releases/1061.md)
- [Blocks 10.6.2](https://github.com/woocommerce/woocommerce-blocks/blob/trunk/docs/internal-developers/testing/releases/1062.md)
- [Blocks 10.6.3](https://github.com/woocommerce/woocommerce-blocks/blob/trunk/docs/internal-developers/testing/releases/1063.md)
- [Blocks 10.6.4](https://github.com/woocommerce/woocommerce-blocks/blob/trunk/docs/internal-developers/testing/releases/1064.md)

# WooCommerce Core Updates

_When we link directly to a Pull Request, please use the testing instructions in that Pull Request. If it mentions something like "Load this branch" you can assume the release you are testing. If it mentions `trunk` then it is referring to the previous version of WC_

## Beta Updates

**Note** Core Profiler will be enabled by default (so no steps are required to enable this feature)

### [Fix/ Decrease product total_sales when an order is reversed #23796](https://href.li/?https://github.com/woocommerce/woocommerce/pull/37842)
_Slack Workflow: WooCommerce Core_

### [[HPOS] Add action for order_edit_form_top as a replacement to edit_form_top](https://github.com/woocommerce/woocommerce/pull/39165)
_Slack Workflow: WooCommerce Core_

### [On-/offboarding copy updates](https://github.com/woocommerce/woocommerce/pull/39055)
_Slack Workflow: WooCommerce Core Setup Wizard_

### [Create variations block with empty state](https://github.com/woocommerce/woocommerce/pull/39038)
_Slack Workflow: WooCommerce Admin Start Manage_

### [Remove Tiktok from the onboarding plugin suggestion list](https://github.com/woocommerce/woocommerce/pull/39135)
_Slack Workflow: WooCommerce Core Setup Wizard_

### [Core profiler -- fix the gap at the top on iPad and iPad Mini](https://github.com/woocommerce/woocommerce/pull/39108)
_Slack Workflow: WooCommerce Core Setup Wizard_
- To view iPad and iPad Mini, open Developer Tools, turn on Device Toolbar, select Edit then ensure iPad and iPad Mini are selected in Emulated Devices
![image](https://github.com/woocommerce/woocommerce/assets/105309450/b84168f1-93ff-4beb-b5b6-2ec219369b73)

### [Add button on toolbar to toggle show/hide block inspector](https://github.com/woocommerce/woocommerce/pull/39090)
_Slack Workflow: WooCommerce Admin Start Manage_

### [Add Klaviyo into default free extensions for onboarding task list](https://github.com/woocommerce/woocommerce/pull/39087)
_Slack Workflow: WooCommerce Core Setup Wizard_

### [Rename "Install plugin" button text to "Install extension" in Marketing page](https://github.com/woocommerce/woocommerce/pull/39130)
_Slack Workflow: WooCommerce Admin Start Manage_
- To see the "Create a new campaign" modal, after step 1, click Install on the 'Google Listings & Ads', click Create a New Campaign then expand the 'Add channels for other campaign types'

### [Closing and opening tags must match.](https://github.com/woocommerce/woocommerce/pull/39053)
_Slack Workflow: WooCommerce Core Setup Wizard_

### [Tourkit: focus the step after opening](https://github.com/woocommerce/woocommerce/pull/38963)
_Slack Workflow: WooCommerce Core Setup Wizard_
- Test the 2nd section of tests 1-6 (ignore first set of storybook related tests 1-6)

### [Console Errors when the New Product Editor is enabled](https://github.com/woocommerce/woocommerce/pull/39027)
_Slack Workflow: WooCommerce Core Setup Wizard_

### [Fix grey background when menu collapsed](https://github.com/woocommerce/woocommerce/pull/38941)
_Slack Workflow: WooCommerce Admin Start Manage_

### [Replace button text "Proceed" with "Continue" to be more consistent](https://github.com/woocommerce/woocommerce/pull/38961)
_Slack Workflow: WooCommerce Core Setup List_

### [Update CSS styles for core profiler headers](https://github.com/woocommerce/woocommerce/pull/39042)
_Slack Workflow: WooCommerce Core Setup Wizard_

### [Fix "View Cart" link layout in post/page](https://github.com/woocommerce/woocommerce/pull/38950)
_Slack Workflow: WooCommerce Admin Start Manage_

### [Fix display of "empty cart" notices when using a shortcode cart and the checkout block](https://github.com/woocommerce/woocommerce/pull/38738)
_Slack Workflow: WooCommerce Blocks_

### [Add Variations tab to Product Block Editor](https://github.com/woocommerce/woocommerce/pull/38921)
_Slack Workflow: WooCommerce Admin Start Manage_

### [Add the list view component and button to the modal editor](https://github.com/woocommerce/woocommerce/pull/38809)
_Slack Workflow: WooCommerce Admin Start Manage_

### [Add support for 6 new countries in WCPay](https://github.com/woocommerce/woocommerce/pull/38109)
_Slack Workflow: WooCommerce Admin Start Manage_
- 6 new countries are Bulgaria, Czech Republic, Croatia, Hungary, Romania, Sweden.

### [Fix help panel links](https://github.com/woocommerce/woocommerce/pull/38817)
_Slack Workflow: WooCommerce Admin Start Manage_

### [Focus on name field when mounting and update summary field UI](https://github.com/woocommerce/woocommerce/pull/39050)
_Slack Workflow: WooCommerce Admin Start Manage_

### [Product Editor: Add help menu item to description modal editor](https://github.com/woocommerce/woocommerce/pull/39178)
_Slack Workflow: WooCommerce Admin Start Manage_
- tracks test is lower priority test

### [Update product experiment name](https://github.com/woocommerce/woocommerce/pull/39210)
_Slack Workflow: WooCommerce Admin Start Manage_

### [Introduce the add and edit view Tracks events in the new form](https://github.com/woocommerce/woocommerce/pull/39186)
_Slack Workflow: WooCommerce Admin Start Manage_
- Tracks tasks so low priority

### [Adding basic Woo AI settings screen](https://github.com/woocommerce/woocommerce/pull/38920)
_Slack Workflow: WooCommerce Admin Start Manage_
- WooAI plugin to be provided

### [Change WooCommerce Payments to WooPayments across the WC Core](https://github.com/woocommerce/woocommerce/pull/39188)
_Slack Workflow: WooCommerce Core Setup List_

### [Product Editor: Add "Copy all content" menu item to description editor modal](https://github.com/woocommerce/woocommerce/pull/39199)
_Slack Workflow: WooCommerce Admin Start Manage_

### [Product Editor: Fix description modal editor scrolling](https://github.com/woocommerce/woocommerce/pull/39212)
_Slack Workflow: WooCommerce Admin Start Manage_

### [Add header buttons to the description editor modal](https://github.com/woocommerce/woocommerce/pull/39156)
_Slack Workflow: WooCommerce Admin Start Manage_

### [Allow the user to delete the description](https://github.com/woocommerce/woocommerce/pull/39229)
_Slack Workflow: WooCommerce Admin Start Manage_

### [Enhancement class-wc-admin-api-keys-table-list.php](https://github.com/woocommerce/woocommerce/pull/39195)
_Slack Workflow: WooCommerce Core_

### [add: removed avalara task list item](https://github.com/woocommerce/woocommerce/pull/39238)
_Slack Workflow: WooCommerce Admin Start Manage_

### [Revert PR#39146: fix basic flat rate shipping scenario](https://github.com/woocommerce/woocommerce/pull/39259)
_Slack Workflow: WooCommerce Core_

### [Add activation option workaround to trigger woocommerce_newly_installed action](https://github.com/woocommerce/woocommerce/pull/38694)
_Slack Workflow: WooCommerce Core_

## Beta 2 Updates

### [Unable to “turn off the new product form” from within the editor](https://github.com/woocommerce/woocommerce/pull/39317)
_Slack Workflow: WooCommerce Admin Start Manage_

### [Restore the woocommerce_variations_added jQuery trigger](https://github.com/woocommerce/woocommerce/pull/39301)
_Slack Workflow: WooCommerce Admin Start Manage_

### [Update/39325 typo in core profiler data sharing copy](https://github.com/woocommerce/woocommerce/pull/39327)
_Slack Workflow: WooCommerce Admin Start Manage_

## RC Updates

### [Pass down height of inserter panel to allow for scrolling](https://github.com/woocommerce/woocommerce/pull/39491)
_Slack Workflow: WooCommerce Admin Start Manage_

## RC 2 Updates

### [Fix toolbar button text not showing in WP 6.3](https://github.com/woocommerce/woocommerce/pull/39572)
_Slack Workflow: WooCommerce Admin Start Manage_

### [Fix selection of term after clicking the value name](https://github.com/woocommerce/woocommerce/pull/39574)
_Slack Workflow: WooCommerce Admin Start Manage_