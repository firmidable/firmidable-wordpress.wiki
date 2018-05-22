## Implementation
1. Navigate to "Mailer" under the "Firmidable" settings page.
1. Check the box that says **Use Firmidable Mailer**
1. Add UA-Code of the Google Analytics view to track mailer code in the box that says **UA-Code**
1. Add the emails of the people to get the form leads, separated by commas, to the box that says **Recipients**
1. Add the slug of the page users will see after submitting the form to the box that says **Thank You Page**
1. Add the slug of the page users will see if the form submission fails for some reason to the box that says **Error Page**

## Caveats
* You will need to use [SMTP](https://github.com/firmidable/firmidable-wordpress/wiki/Mailer-SMTP-Settings) in many cases to have the recipients actually receive the emails
* You will need to add a `<div>` wherever you'd like the forms to appear.
* You can use two IDs for forms: `mainform` and `miniform`. This means only two forms are allowed per page.

## Sample Code for miniform
	<div id="mainform" data-headline="Free Consultations" data-textinput="name email phone zip_code" data-textarea="comments" data-checkbox="full" data-ctasubmit="Start Today For Free"></div>

Inside this div, the Javascript creates a form using `Data-Headline` to create an `h2`, `Data-TextInput` to create `input[type=text]`s matching the values, `Data-TextArea` to create a `textarea` matching the value, and `Data-CTAsubmit` to write the text of the submit button.

If you need a multi-word label, use underscores (e.g.: `data-textarea="reason_for_contacting_us"`).

`Data-checkbox` has three states:
* `full` which shows a long disclaimer
* `true` which shows a link to /disclaimer.html
* `false` which removes any disclaimer checkbox
	
***

## Code Output

The code connects with `wp_enqueue_scripts` in the footer and header.
It also adds to the [Google Analytics code](https://github.com/ferkungamaboobo/firmidable-wordpress/wiki/Google-Analytics) via via `wp_add_inline_script`.


### Adds:
	<script type='text/javascript'>
	var _gaq = _gaq || [];_gaq.push(['_setAccount', 'UA-#########-#']);_gaq.push(['_trackPageview']);(function() { var ga = document.createElement('script'); ga.type = 'text/javascript'; ga.async = true;ga.src = ('https:' == document.location.protocol ? 'https://ssl' : 'http://www') + '.google-analytics.com/ga.js';var s = document.getElementsByTagName('script')[0]; s.parentNode.insertBefore(ga, s);})();
	</script>
	
	<script type='text/javascript' src='http://ajax.aspnetcdn.com/ajax/jquery.validate/1.13.0/jquery.validate.min.js'></script>
	
	<script type='text/javascript' src='http://domain.com/wp-content/plugins/tmc/mailer/js/mailer.js'></script>

***

## Link to file on GitHub

Analytics code - https://github.com/firmidable/firmidable-wordpress/blob/master/tmc/mailer/mailer.php#L4

Mailer code - https://github.com/firmidable/firmidable-wordpress/blob/master/tmc/mailer/mailer.php#L8

Form Action code - https://github.com/firmidable/firmidable-wordpress/blob/master/tmc/mailer/form.php

Form insertion javascript - https://github.com/firmidable/firmidable-wordpress/blob/master/tmc/mailer/js/mailer.js

***

## Settings Page Location
* Mailer