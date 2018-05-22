## Implementation
1. Navigate to "Firmidable" under the "Firmidable" settings page.
1. Check the box that says **Load jQuery**

## Caveats
* Loading jQuery from an external source is against WordPress best practices because there might be a mismatch between the jQuery version needed to run WordPress and the jQuery version you're including.
* This remove jquery-migrate.js
* If you have issues with other plugins not being able to find jQuery or not working correctly, test turning this off.

***

## Code Output
This code is connected to `wp_enqueue_scripts` and deregisters the default `jquery` script.

### Removes:
	<script type='text/javascript' src='https://dev.firmidable.com/wp-includes/js/jquery/jquery.js?ver=1.12.4'></script>
	<script type='text/javascript' src='https://dev.firmidable.com/wp-includes/js/jquery/jquery-migrate.min.js?ver=1.4.1'></script>

### Adds:
	<script type='text/javascript' integrity="sha256-hVVnYaiADRTO2PzUGmuLJr8BLUSjGIZsDYGmIJLv2b8=" crossorigin="anonymous" src='https://code.jquery.com/jquery-3.1.1.min.js'></script>

***

## Link to file on GitHub
https://github.com/firmidable/firmidable-wordpress/blob/master/tmc/jquery/jquery.php#L1

***

## Settings Page Location
* Firmidable