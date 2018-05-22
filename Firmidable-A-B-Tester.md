## Implementation
1. Navigate to "A/B Tester" under the "Firmidable" settings page.
1. Check the box that says **Use Firmidable A/B Tester**
1. Add the number of variants in the test to the box that says `Number of Variants in Test`. Typically, this number is "1" to do an A/B test -- to do a multivariant test, you'd add more.
1. Add the number of the Custom Dimension from Google Analytics to the box that says `Custom Dimension Number`.
1. Add a name for your test to be tracked in Google Analytics to the box that says `Test Name`.

## Caveats
* This removes the regular analytics code.
* You will still need to add a custom dimension in Google Analytics to track the test
* You will need to add some code to act on the change in the cookie - 

## Sample Code for Cookies
	<?php if($_COOKIE["Variant"]==1) { ?>
	<script>
		// Your code here
	</script>
	<?php } ?>

***

## Code Output

The code connects with `wp_enqueue_scripts` in the footer.
The code also adds a cookie called `Variant` to the HTTP header.

### Removes: 
	<script type='text/javascript'>
	window.ga=window.ga||function(){(ga.q=ga.q||[]).push(arguments)};ga.l=+new Date;ga('create', 'UA-######-##', 'domain.com');ga('require', 'displayfeatures');ga('require', 'linkid', 'linkid.js');ga('send', 'pageview');
	</script>

### Adds:
	<script type='text/javascript'>
	window.ga=window.ga||function(){(ga.q=ga.q||[]).push(arguments)};ga.l=+new Date;ga('create', 'UA-######-##', 'domain.com');ga('require', 'displayfeatures');ga('require', 'linkid', 'linkid.js');ga('set', 'dimension#', 'Test Name - #');ga('send', 'pageview');
	</script>

***

## Link to file on GitHub

https://github.com/firmidable/firmidable-wordpress/blob/master/tmc/linkedin/linkedin.php#L2

***

## Settings Page Location
* Social Plugins