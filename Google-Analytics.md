## Implementation
1. Navigate to "Analytics" under the "Firmidable" settings page.
1. Check the box that says **Use Google Analytics**
1. Add the numbers from the UA code in the box that says **UA-Code**

## Caveats
* Only add the numbers -- do not include the "UA"
* This adds the code using the alternative analytics.js code found here: https://developers.google.com/analytics/devguides/collection/analyticsjs/#alternative_async_tracking_snippet


***

## Code Output

The code connects with `wp_enqueue_script`

### Adds:

	<script type='text/javascript'>
	window.ga=window.ga||function(){(ga.q=ga.q||[]).push(arguments)};ga.l=+new Date;ga('create', 'UA-#######-##', 'example.com');ga('require', 'displayfeatures');ga('require', 'linkid', 'linkid.js');ga('send', 'pageview');
	</script>
	<script type='text/javascript' async="async" src='https://www.google-analytics.com/analytics.js'></script>

***

## Link to file on GitHub

https://github.com/firmidable/firmidable-wordpress/blob/master/tmc/ganalytics/ganalytics.php#L3

***

## Settings Page Location
* Analytics