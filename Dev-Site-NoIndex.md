## Implementation
1. Navigate to "Firmidable" under the "Firmidable" settings page.
1. Check the box that says **Use Dev NoIndex**
1. Type the dev site subdomain into the field that says **Dev Site Subdomain**

## Caveats
* This does not affect the sitewide setting under "Settings" > "Reading" -- **Search Engine Visibility**. Make sure this setting is not checked when using.
* **IMPORTANT:** If nothing is input into **Dev Site Subdomain** the entire site will be NoIndexed! Make sure the subdomain is entered!

***

## Code Output
This code is connected to `wp_head`.

### Adds:
	<meta name="robots" content="noindex" />

***

## Link to file on GitHub
https://github.com/firmidable/firmidable-wordpress/blob/master/tmc/dev-noindex/dev-noindex.php#L1

***

## Settings Page Location
* Firmidable