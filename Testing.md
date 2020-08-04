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

## Reporting Settings Page

- Check that an anonymous id is set
- Check that the two links take you to the right wiki page
- Delete the anonymous id from the database
- Refresh the page and make sure a new anonymous id is created
- Make sure that changing the checkbox and dropdown values saves correctly

![Reporting Settings](https://raw.githubusercontent.com/wiki/Fermiac/woocommerce-siftscience/tests-nabeel/004-reporting.png)

## Stats Settings Page

- Check that stats are being collected
- Click clear stats
- Check that stats are cleared
- Refresh the page a few times and observe the stats changing

![Stats Settings](https://raw.githubusercontent.com/wiki/Fermiac/woocommerce-siftscience/tests-nabeel/005-stats-settings.png)

## Logs Settings Page

- Test the SSL Check Feature
- Add the following three statements to the end of `WC_SiftScience_Plugin::run()`

```php
$logger->log_info( 'info message' );
$logger->log_warning( 'warning message' );
$logger->log_error( 'error message' );
$logger->log_exception( new Exception('Exception message') );
```

- Reload the page and note that only an error and exception message are shown
- In a separate tab got to Reporting settings and switch to "Errors & Warnings"
- Reload the debug page and notice that at the end there are warning, error and exception messages
- Change Reporting settings to "Errors, Warnings and Info"
- Notice in the debug page that there are now info messages
- Test the "Clear Logs" button at the bottom of the page

![Debug Settings](https://raw.githubusercontent.com/wiki/Fermiac/woocommerce-siftscience/tests-nabeel/006-debug-settings.png)

## Auto Send Testing

- Set minimum value to $50 and *disable* auto send
- Use different privacy mode windows to create orders (with different session ids)
- Create an order worth $100 and make sure it does NOT send
- Keep minimum order value at $50 and *enable* auto send
- Create an order worth less than $50
- Create an order worth more than $50
- Check that the small order was sent automatically and the large order was not
- Go to Sift.com account and check that all expected data was received

## Add/Remove Items from Cart Events

- Add and remove different items from the cart
- Check in Sift dev dashboard to see that all data is received

## Update Order Status

- Log into WooCommerce orders page
- Open an order and change the status a few times
- Check in Sift dev dashboard that data was received

## Create & Update User Accounts

- Create account
- Update an account
- Create a second account
- Check Sift dev dashboard that data was received

## User Login Events

- Log in with a wrong password
- Log in with the correct password
- Log out
- Check that all the events were received in Sift dashboard

## Order List Page

- Try marking an order as good
- Try marking an order as bad
- Try un-marking an order's good/back label
- Send an unsent order to Sift
- Check that all events are received by Sift

## Score Colors

- Open the orders page and the settings page in two tabs
- Make note of the score of one of the orders
- Change the good/bad values so that they are both less than the score
- Refresh the orders page and now the color should be red
- Change the good/bad values so that the score is between the two
- Refresh and the score color should be yellow
- change the good/bad values so that they are greater than the score
- Refresh and the color should now be green
