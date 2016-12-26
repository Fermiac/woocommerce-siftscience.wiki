# Summary

You can help us develop and improve this plugin by enabling the statistics collection feature in the SiftScience plugin settings. The information collected is completely anonymous and there is no way for us to identify the site sending the data.

Enabling this feature results in the collection of two types of data:
- Usage counters and timers
- Error stack traces

# How is the data made anonymous?

We do not log the IP address sending the data or any other identifying information such as the site URL. Instead, your site will generate a random string called a GUID (globally unique identifier) that is included with each request. This allows us to group streams of data together for analysis without being able to map that data to the specific site that sent it.

# Usage counters and timers

If you enable statistics collection, the plugin will periodically send us aggregated counter and timer statistics. This will allow us to:

- Identify which features of the plugin are most heavily used
- Measure the performance of different plugin features
- Measure the performance of the SiftScience APIs and warn against occurring errors

The stats are forwarded to us once every hour.

# Error stack traces

For sites with statistics collection enabled, error messages from the code exceptions and the Sift Science API are sent to us. This is especially beneficial because it can notify us of software bugs, where in the code they are happening, and can help us update and fix the plugin before anyone notices or files a report.

The information collected typically consists of:
- The text of the error message encountered
- The line(s) of code at which the error occurred
- The specific PHP or Sift Science error code that was generated

# Exactly what metrics are collected?

Metrics are collected using the `WC_SiftScience_Instrumentation` class. It's a simple wrapper that counts and times calls to public functions and logs any exceptions thrown before passing them on normally.

Additionally, under the Sift Science tab in WooCommerce settings, there are `stats` and `debug` sections. There you can see the counter values being stored and periodically sent and the log messages respectively.
