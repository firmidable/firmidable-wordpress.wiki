## Implementation
1. Navigate to "Lead Tracking" under the "Firmidable" settings page.
1. Check the box that says **Use nGage**
1. Add the WebsiteID from the code provided by the vendor. to the box that says **nGage Website ID**

## Caveats
* This is just the website id from the nGage code provided.
* This only allows one nGage code per site.


***

## Code Output

The code connects with `wp_enqueue_scripts` in the footer and `wp_footer`.

### Adds:
	<!-- Start Of NGage -->
	<div id="nGageLH" style="visibility:hidden; display: block; padding: 0; position: fixed; right: 0px; bottom: 0px; z-index: 5000;"></div>
	<script type="text/javascript" src="https://messenger.ngageics.com/ilnksrvr.aspx?websiteid=##-###-##-###-##-##-##-###" async="async"></script>
	<!-- End Of NGage --> 


***

## Link to file on GitHub

https://github.com/firmidable/firmidable-wordpress/blob/master/tmc/ngage/ngage.php#L2

***

## Settings Page Location
* Lead Tracking