# Test Plan

These are instructions for testing the plugin.

## Enable / Disable Plugin

- Open main WooCommerce settings page
- Note that the Sift tab exists at the end
- Open plugins page in new browser tab
- Disable the plugin
- Refresh the WooCommerce settings page
- Sift tab should now be gone
- Enable the plugin and make sure the tab comes back
- Also check that settings are still saved

![Sift Tab](https://raw.githubusercontent.com/wiki/Fermiac/woocommerce-siftscience/tests-nabeel/001-plugin-on-off.png)

## Sift Settings - First Tab

- Change all the values and make sure they stay after a refresh
- Change them back

![Settings Tab 1](https://raw.githubusercontent.com/wiki/Fermiac/woocommerce-siftscience/tests-nabeel/002-settings-tab1.png)

## Backfill Feature

- Press clear data on the backfill control
- Open the same page in another tab
- In one tab press backfill
- In the second tab press "refresh" to see updated value
- Clear data in the second tab
- Click "refresh" back in the first tab

![Backfill Control](https://raw.githubusercontent.com/wiki/Fermiac/woocommerce-siftscience/tests-nabeel/003-backfill.png)
