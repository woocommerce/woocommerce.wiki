WooCommerce 7.9 includes:

- [WooCommerce Blocks Updates](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-7.9#woocommerce-blocks-updates)
- [WooCommerce Core Updates](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions-WooCommerce-7.9#woocommerce-core-updates)

# WooCommerce Blocks Updates

_Slack Workflow: WooCommerce Blocks_

- [Blocks 10.3.0](https://github.com/woocommerce/woocommerce-blocks/blob/trunk/docs/internal-developers/testing/releases/1030.md)
- [Blocks 10.4.0](https://github.com/woocommerce/woocommerce-blocks/blob/trunk/docs/internal-developers/testing/releases/1040.md)
- [Blocks 10.4.2](https://github.com/woocommerce/woocommerce-blocks/blob/trunk/docs/internal-developers/testing/releases/1042.md)
- [Blocks 10.4.3](https://github.com/woocommerce/woocommerce-blocks/blob/trunk/docs/internal-developers/testing/releases/1043.md)
- [Blocks 10.4.4](https://github.com/woocommerce/woocommerce-blocks/blob/trunk/docs/internal-developers/testing/releases/1044.md)
- [Blocks 10.4.5](https://github.com/woocommerce/woocommerce-blocks/blob/trunk/docs/internal-developers/testing/releases/1045.md)


# WooCommerce Core Updates

_When we link directly to a Pull Request, please use the testing instructions in that Pull Request. If it mentions something like "Load this branch" you can assume the release you are testing. If it mentions `trunk` then it is referring to the previous version of WC_

## Beta Updates

**Note** Core Profiler will be enabled by default (so no steps are required to enable this feature)

### [Visual changes for Intro, guided setup, and skipped guided setup pages](https://href.li/?https://github.com/woocommerce/woocommerce/pull/38709)
_Slack Workflow: WooCommerce Admin Start Manage_

### [Fix task list header overlap](https://href.li/?https://github.com/woocommerce/woocommerce/pull/38707)
_Slack Workflow: WooCommerce Admin Start Manage_

### [Fix transient notices overlapping product editor footer (take 2)](https://href.li/?https://github.com/woocommerce/woocommerce/pull/38698)
_Slack Workflow: WooCommerce Admin Start Manage_
- To delete options as mentioned in the PR, include the WooCommerce Beta tester in your install then access it via /wp-admin > Tools > WCA Test Helper. Options are the first tab. Delete them using the appropriate red Delete button 

### [Remove editor-styles-wrapper class from product editor](https://href.li/?https://github.com/woocommerce/woocommerce/pull/38681)
_Slack Workflow: WooCommerce Admin Start Manage_
- Perform steps 4-7

### [Show feedback bar after product editor tour/guide](https://href.li/?https://github.com/woocommerce/woocommerce/pull/38669)
_Slack Workflow: WooCommerce Admin Start Manage_
- To delete options as mentioned in the PR, include the WooCommerce Beta tester in your install then access it via /wp-admin > Tools > WCA Test Helper. Options are the first tab. Delete them using the appropriate red Delete button 
- Focus on the UI tests. Any mention of tracks events are low priority and optional testing if you have time

### [improve get_children transient validation](https://href.li/?https://github.com/woocommerce/woocommerce/pull/38666)
_Slack Workflow: WooCommerce Core_

### [add: updated payment gateways for 2023 Q3](https://href.li/?https://github.com/woocommerce/woocommerce/pull/38646)
_Slack Workflow: WooCommerce Admin Start Manage_

### [Fix PHP notice when outside of orders screens](https://href.li/?https://github.com/woocommerce/woocommerce/pull/38641)
_Slack Workflow: WooCommerce Core_

### [Product Editor Onboarding: Add “tell me more” button to wc.com page](https://href.li/?https://github.com/woocommerce/woocommerce/pull/38639)
_Slack Workflow: WooCommerce Admin Start Manage_
- Step 8 is low priority as it involves testing tracks.

### [Add Saint Kitts and Nevis localizations for address entry](https://href.li/?https://github.com/woocommerce/woocommerce/pull/38621)
_Slack Workflow: WooCommerce Core_

### [HPOS: Add descriptive document titles to HPOS order admin screens](https://href.li/?https://github.com/woocommerce/woocommerce/pull/38617)
_Slack Workflow: WooCommerce Core_
- Step 2 should read WooCommerce > Settings > Advanced > Features.

### [Show “Save draft” instead of “Saved” on initial product page](https://href.li/?https://github.com/woocommerce/woocommerce/pull/38609)
_Slack Workflow: WooCommerce Admin Start Manage_

### [Show feedback footer on product editor page](https://href.li/?https://github.com/woocommerce/woocommerce/pull/38599)
_Slack Workflow: WooCommerce Admin Start Manage_

### [Add Core Profiler loading spinner](https://href.li/?https://github.com/woocommerce/woocommerce/pull/38598)
_Slack Workflow: WooCommerce Admin Start Manage_

### [Update product editor CES modal to match new designs](https://href.li/?https://github.com/woocommerce/woocommerce/pull/38592)
_Slack Workflow: WooCommerce Admin Start Manage_

### [Product Editor Onboarding: Show spotlight for first time visitors](https://href.li/?https://github.com/woocommerce/woocommerce/pull/38590)
_Slack Workflow: WooCommerce Admin Start Manage_

### [Add editor history and undo/redo toolbar buttons](https://href.li/?https://github.com/woocommerce/woocommerce/pull/38573)
_Slack Workflow: WooCommerce Admin Start Manage_

### [Support values written in exponential notation for HPOS migrations.](https://href.li/?https://github.com/woocommerce/woocommerce/pull/38561)
_Slack Workflow: WooCommerce Core_

### [Publishing product in classic editor redirects back to new editor](https://href.li/?https://github.com/woocommerce/woocommerce/pull/38551)
_Slack Workflow: WooCommerce Admin Start Manage_

### [Add iframe editor header toolbar and block inserter](https://href.li/?https://github.com/woocommerce/woocommerce/pull/38549)
_Slack Workflow: WooCommerce Admin Start Manage_

### [fix string + string for PHP 8.X](https://href.li/?https://github.com/woocommerce/woocommerce/pull/38534)
_Slack Workflow: WooCommerce Core_

### [fix Unsupported operand string * float](https://href.li/?https://github.com/woocommerce/woocommerce/pull/38532)
_Slack Workflow: WooCommerce Core_

### [Always show pricing group fields, disable if not available for a product type](https://href.li/?https://github.com/woocommerce/woocommerce/pull/38531)
_Slack Workflow: WooCommerce Admin Start Manage_

### [Product route not updated after save initially failed and succeeded after](https://href.li/?https://github.com/woocommerce/woocommerce/pull/38507)
_Slack Workflow: WooCommerce Admin Start Manage_

### [Prevent theme styles from being used in the block-based product editor](https://href.li/?https://github.com/woocommerce/woocommerce/pull/38491)
_Slack Workflow: WooCommerce Admin Start Manage_

### [View should scroll to the top when navigating between tabs](https://href.li/?https://github.com/woocommerce/woocommerce/pull/38484)
_Slack Workflow: WooCommerce Admin Start Manage_

### [Opt out of Reset and Help buttons in DateTimePickerControl](https://href.li/?https://github.com/woocommerce/woocommerce/pull/38480)
_Slack Workflow: WooCommerce Admin Start Manage_

### [Maybe default the selected state as the first one when it’s “*”](https://href.li/?https://github.com/woocommerce/woocommerce/pull/38469)
_Slack Workflow: WooCommerce Core_

### [Update DateTimePickerControl's dropdown positioning](https://github.com/woocommerce/woocommerce/pull/38466)
_Slack Workflow: WooCommerce Admin Start Manage_

### [Update shipping partner suggestions to use data from API](https://github.com/woocommerce/woocommerce/pull/38457)
_Slack Workflow: WooCommerce Admin Start Manage_

### [Fix editing Shipping methods auto-saving](https://github.com/woocommerce/woocommerce/pull/38431)
_Slack Workflow: WooCommerce Admin Start Manage_

### [Check for unsaved changes before leaving product editor](https://github.com/woocommerce/woocommerce/pull/38430)
_Slack Workflow: WooCommerce Admin Start Manage_

### [Replace interpolateComponents within onboarding package](https://github.com/woocommerce/woocommerce/pull/38423)
_Slack Workflow: WooCommerce Admin Start Manage_

### [[HPOS] Add properties and methods for detecting order admin screens more easily](https://github.com/woocommerce/woocommerce/pull/38417)
_Slack Workflow: WooCommerce Core_

### [List price gets reset on blur when error is shown](https://github.com/woocommerce/woocommerce/pull/38414)
_Slack Workflow: WooCommerce Admin Start Manage_

### [Don't show confirmation message when removing a non-variation attribute from a product](https://github.com/woocommerce/woocommerce/pull/38386)
_Slack Workflow: WooCommerce Admin Start Manage_

### [Tweak typography and element spacing in product editor](https://github.com/woocommerce/woocommerce/pull/38351)
_Slack Workflow: WooCommerce Admin Start Manage_

### [[MVP QA #1] Visual: spacings](https://github.com/woocommerce/woocommerce/pull/38325)
_Slack Workflow: WooCommerce Admin Start Manage_

### [Update deprecated jQuery ready calls](https://github.com/woocommerce/woocommerce/pull/37320)
_Slack Workflow: WooCommerce Core_

### [Fixed import and visibility tax values to lowercase](https://github.com/woocommerce/woocommerce/pull/33820)
_Slack Workflow: WooCommerce Core_
- Use the following steps and the csv files [here](https://github.com/woocommerce/woocommerce/issues/33794#:~:text=uppercase%2Dvisible%2Dtaxable%2Dimport%2Dwill%2Dfail.csv) and [here](https://github.com/woocommerce/woocommerce/files/9076577/lowercase-visible-taxable-import-will-succeed.csv) to test the changes:
1. Download the first file linked above
1. Import it via Products > All Products > Import
1. Import should succeed.
1. Download the second file linked above
1. Repeat the import process
1. Import should succeed

### [Add meta boxes for custom taxonomies in order edit screens](https://github.com/woocommerce/woocommerce/pull/38676)
_Slack Workflow: WooCommerce Core_

### [CES modal modifications](https://github.com/woocommerce/woocommerce/pull/38643)
_Slack Workflow: WooCommerce Admin Start Manage_

### [Update style of Block product editor TourKit](https://github.com/woocommerce/woocommerce/pull/38640)
_Slack Workflow: WooCommerce Admin Start Manage_

### [Additional changes for the core profiler plugins page](https://github.com/woocommerce/woocommerce/pull/38616)
_Slack Workflow: WooCommerce Admin Start Manage_

### [Remove StoreDetails task when core-profiler flag is on](https://github.com/woocommerce/woocommerce/pull/38722)
_Slack Workflow: WooCommerce Admin Start Manage_

### [fix: core profiler plugins list race condition](https://github.com/woocommerce/woocommerce/pull/38732)
_Slack Workflow: WooCommerce Admin Start Manage_

### [Extract usePublishedProductsCount hook and use it in about-the-editor-menu-item](https://github.com/woocommerce/woocommerce/pull/38742)
_Slack Workflow: WooCommerce Admin Start Manage_

### [Update product editor tour design](https://github.com/woocommerce/woocommerce/pull/38726)
_Slack Workflow: WooCommerce Admin Start Manage_

### [Enable core-profiler flag](https://github.com/woocommerce/woocommerce/pull/38729)
_Slack Workflow: WooCommerce Admin Start Manage_

### [Fix selection of multiple orders in HPOS list table](https://github.com/woocommerce/woocommerce/pull/38749)
_Slack Workflow: WooCommerce Core_

### [Update/38743 loading changes in core profiler](https://github.com/woocommerce/woocommerce/pull/38750)
_Slack Workflow: WooCommerce Admin Start Manage_

### [Various UI fixes in Core profiler steps](https://github.com/woocommerce/woocommerce/pull/38759)
_Slack Workflow: WooCommerce Admin Start Manage_

### [Allow plugins_page_skipped parameter in Onboarding API endpoint](https://github.com/woocommerce/woocommerce/pull/38764)
_Slack Workflow: WooCommerce Admin Start Manage_

### [Fix infinite redirect from homescreen to core profiler](https://github.com/woocommerce/woocommerce/pull/38768)
_Slack Workflow: WooCommerce Admin Start Manage_

### [Keep showing product editor feedback bar after feedback modal shown](https://href.li/?https://github.com/woocommerce/woocommerce/pull/38773)
_Slack Workflow: WooCommerce Admin Start Manage_

### [Fix styles for modals](https://href.li/?https://github.com/woocommerce/woocommerce/pull/38775)
_Slack Workflow: WooCommerce Admin Start Manage_

### [Set attributes to visible by default](https://href.li/?https://github.com/woocommerce/woocommerce/pull/38777)
_Slack Workflow: WooCommerce Admin Start Manage_

### [Decode HTML entities from store name](https://href.li/?https://github.com/woocommerce/woocommerce/pull/38791)
_Slack Workflow: WooCommerce Admin Start Manage_

### [Fix empty state for currency inputs in product editor](https://href.li/?https://github.com/woocommerce/woocommerce/pull/38697)
_Slack Workflow: WooCommerce Admin Start Manage_

### [Fix payment gateway suggestions display logic](https://href.li/?https://github.com/woocommerce/woocommerce/pull/38658)
_Slack Workflow: WooCommerce Admin Start Manage_

### [Product Editor Onboarding: Add About the editor… option the more menu in product block editor](https://href.li/?https://github.com/woocommerce/woocommerce/pull/38691)
_Slack Workflow: WooCommerce Admin Start Manage_

### [Replace ‘use classic editor’ with ‘Turn off the new product editor’ in options menu](https://href.li/?https://github.com/woocommerce/woocommerce/pull/38693)
_Slack Workflow: WooCommerce Admin Start Manage_

### [Update/implement connect to jetpack](https://href.li/?https://github.com/woocommerce/woocommerce/pull/38674)
_Slack Workflow: WooCommerce Admin Start Manage_

### [Disable ‘Used for variations’ checkbox when product type is not variable](https://href.li/?https://github.com/woocommerce/woocommerce/pull/38802)
_Slack Workflow: WooCommerce Admin Start Manage_

### [Fix base location remote inbox rule](https://href.li/?https://github.com/woocommerce/woocommerce/pull/38794)
_Slack Workflow: WooCommerce Admin Start Manage_

### [fix deprecated warning in dashboard setup](https://href.li/?https://github.com/woocommerce/woocommerce/pull/38776)
_Slack Workflow: WooCommerce Core_
- use Atomic site with PHP 8.1 for testing

## Beta 2 Updates

### [Add ‘product_block_editor’ to ‘legacy_feature_ids’.](https://href.li/?https://github.com/woocommerce/woocommerce/pull/38835)
_Slack Workflow: WooCommerce Admin Start Manage_

### [Add missing tracks events to product editor](https://href.li/?https://github.com/woocommerce/woocommerce/pull/38728)
_Slack Workflow: WooCommerce Admin Start Manage_
- This is a tracks event PR - low priority and optional testing if you have time

### [Change select option hover color on core profiler pages](https://href.li/?https://github.com/woocommerce/woocommerce/pull/38724)
_Slack Workflow: WooCommerce Admin Start Manage_

### [Redirect to the old editor when attempting to edit a non-supported product type](https://href.li/?https://github.com/woocommerce/woocommerce/pull/38745)
_Slack Workflow: WooCommerce Admin Start Manage_

### [Remove feature related query args after enabling/disabling it](https://href.li/?https://github.com/woocommerce/woocommerce/pull/38852)
_Slack Workflow: WooCommerce Admin Start Manage_

### [Update to WooCommerce blocks 10.4.3](https://href.li/?https://github.com/woocommerce/woocommerce/pull/38839)
_Slack Workflow: WooCommerce Blocks_

### [Fix Core Profiler UI issues](https://href.li/?https://github.com/woocommerce/woocommerce/pull/38872)
_Slack Workflow: WooCommerce Admin Start Manage_

### [Refresh onboarding profile values on the Homescreen](https://href.li/?https://github.com/woocommerce/woocommerce/pull/38861)
_Slack Workflow: WooCommerce Admin Start Manage_

### [Update WooCommerce Blocks to 10.4.4](https://href.li/?https://github.com/woocommerce/woocommerce/pull/38918)
_Slack Workflow: WooCommerce Blocks_

## RCs Updates

### [Send $product_name through woocommerce_cart_item_name filter once](https://github.com/woocommerce/woocommerce/pull/38999)
_Slack Workflow: WooCommerce Core_

### [Update CSS styles for core profiler headers](https://github.com/woocommerce/woocommerce/pull/39059)
_Slack Workflow: WooCommerce Admin Start Manage_
