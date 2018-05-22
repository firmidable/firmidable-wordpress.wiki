## Implementation
1. Navigate to "Analytics" under the "Firmidable" settings page.
1. Check the box that says **Use Facebook Pixel**
1. Get a Facebook Pixel according to the howto.
1. Add the Pixel ID in the box that says **Facebook Pixel ID**
1. Navigate to "Mailer" under the "Firmidable" settings page
1. Add the form thank-you page slug to the box that says **Thank You Page**.

## Caveats
* In order to not fire the Lead event on every page, you must add something to the Thank-You page slug field, even if there isn't a thank-you page.


***

## Code Output

The code connects with `wp_head`

### Adds:

	<!-- Facebook Pixel Code -->
	<script>
	!function(f,b,e,v,n,t,s){if(f.fbq)return;n=f.fbq=function(){n.callMethod?
	n.callMethod.apply(n,arguments):n.queue.push(arguments)};if(!f._fbq)f._fbq=n;
	n.push=n;n.loaded=!0;n.version='2.0';n.queue=[];t=b.createElement(e);t.async=!0;
	t.src=v;s=b.getElementsByTagName(e)[0];s.parentNode.insertBefore(t,s)}(window,
	document,'script','https://connect.facebook.net/en_US/fbevents.js');
	fbq('init', '248587418886715');
	fbq('track', 'PageView');
	</script>
	<noscript><img height='1' width='1' style='display:none'
	src='https://www.facebook.com/tr?id=248587418886715&ev=PageView&noscript=1'
	/></noscript>
	<!-- DO NOT MODIFY -->
	<!-- End Facebook Pixel Code -->

***

## Link to file on GitHub

https://github.com/firmidable/firmidable-wordpress/blob/master/tmc/facebook/facebook.php#L3

***

## Settings Page Location
* Analytics