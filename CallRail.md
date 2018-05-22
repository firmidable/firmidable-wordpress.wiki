## Implementation
1. Navigate to "Lead Tracking" under the "Firmidable" settings page.
1. Check the box that says **Use Callrail**
1. Set up Dynamic Number Insertion according to the howto.
1. Add the script src from the DNI code to the box that says **CallRail JS URL**

## Caveats
* This is the whole JS URL, in case the CallRail url structure changes


***

## Code Output

The code connects with `wp_enqueue_scripts` in the footer.

### Adds:
	<script type='text/javascript' src='//cdn.callrail.com/companies/########/4lp4num3r1c/12/swap.js'></script>

***

## Link to file on GitHub

https://github.com/firmidable/firmidable-wordpress/blob/master/tmc/callrail/callrail.php#L1
***

## Settings Page Location
* Lead Tracking