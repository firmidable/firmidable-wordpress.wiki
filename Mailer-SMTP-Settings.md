## Implementation
1. Navigate to "Mailer" under the "Firmidable" settings page.
1. Check the box that says **Use SMTP**
1. Add the host for SMTP in the box that says **SMTP Host**
1. Add the port for SMTP in the box that says **SMTP Port**
1. Add the user for SMTP in the box that says **SMTP User**
1. Add the password for SMTP in the box that says **SMTP Password**
1. Select the SMTP Security type - either TLS or SSL - from the box that says **SMTP Security** 
1. Add the email to send the SMTP mail from to the box that says **SMTP From Email**
1. Add the name to assign to the SMTP mail to the box that says **SMTP From Name**

## Caveats
* SMTP is only for the mailer and not for any other use of `wp_mail()`
	
***

## Code Output

The code connects with `phpmailer_init`. It doesn't output anything on the front end.

***

## Link to file on GitHub

https://github.com/firmidable/firmidable-wordpress/blob/master/tmc/mailer/mailer.php#L17

***

## Settings Page Location
* Mailer