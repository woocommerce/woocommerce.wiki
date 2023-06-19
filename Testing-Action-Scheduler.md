Action Scheduler is used as the default backend for the WooCommerce task queue. It's used for a range of tasks, some that are essential and others less so. Examples:

* Population of look-up tables [used by Analytics](https://github.com/woocommerce/woocommerce/blob/7.8.0/plugins/woocommerce/src/Internal/Admin/Schedulers/OrdersScheduler.php#L207-L267).
* Running database migrations [after a plugin update](https://github.com/woocommerce/woocommerce/blob/7.8.0/plugins/woocommerce/includes/class-wc-install.php#L589-L603).

It's generally not something that we expect our users to interact with directly, but is an important component nonetheless. A reasonable way to test it is basically working (as part of our pre-release testing) is outlined below.

---

### Check the admin screen is available

<div align="center"><img width="800" alt="woocommerce-status-schedule-actions" src="https://github.com/woocommerce/woocommerce/assets/3594411/d8993706-822d-4268-b336-0ac04ef410f7"></div>

Action Scheduler provides an admin screen that can be used to check on the status of actions, and to manually run them. What is essentially the same admin screen is generally found in two separate locations:

* **Tools ▸ Scheduled Actions** (default screen)
* **WooCommerce ▸ Status ▸ Scheduled Actions** (duplicate screen: sometimes needed because the above admin screen may be unhooked or hidden by other plugins)

Within this page, you should be able to:

* Search for actions (the hook and argument fields are searched).
* Manually run any pending actions.
* Delete actions (bulk action dropdown).

### Functional test: check actions are generated and processed

Navigate to **WooCommerce ▸ Settings ▸ Products ▸ Advanced** and enable the **Product Attribute Lookup Table**, making sure the **Direct Updates** option is *not* enabled:

<div align="center"><img width="800" alt="wc-settings-products-advanced" src="https://github.com/woocommerce/woocommerce/assets/3594411/105064f0-0c3d-4eac-b4ed-7548c8288150"></div>

Now edit a product, and create a new attribute, then save:

<div align="center"><img width="800" alt="add-product-attrs" src="https://github.com/woocommerce/woocommerce/assets/3594411/a1a6aed3-cc42-4bf6-87b0-689bc9408463"></div>

This should result in a scheduled action being generated. Visit either of the Scheduled Actions admin screens, and you should be able to locate an action named `woocommerce_run_product_attribute_lookup_update_callback` (if you have a lot of actions you can use the search feature to filter them down):

<div align="center"><img width="800" alt="sched-actions-product-attr-callback" src="https://github.com/woocommerce/woocommerce/assets/3594411/e10d5fb8-ccf4-4353-a4e8-4d56c16b618c"></div>

If Action Scheduler is running as expected, you should find that these become **Complete** after some time elapses (around two minutes). Or, you can force Action Scheduler to run via WP CLI:

```sh
wp action-scheduler run
```

---

### Notes

Without WP CLI, Action Scheduler depends either on WP Cron, or on its own ability to spawn queue-processing requests over HTTP (very similar to how WP Cron works by default). This is not bulletproof, and various factors can stop it from working. In general:

* If you can process the queue via WP CLI, as detailed above, then Action Scheduler itself is probably working just fine.
* If it isn't working without WP CLI, you may wish to check in other WP Cron-based tasks are being processed. Often, if these are blocked, Action Scheduler will also be blocked.


