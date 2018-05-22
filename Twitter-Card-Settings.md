## Implementation
1. Navigate to "Metadata" under the "Firmidable" settings page.
1. Check the box that says **Use Twitter Card Tags**
1. Enter the **Twitter Username** of the main account.
1. Enter the **Default Twitter Card Image** with an absolute URL to the live site. https://business.twitter.com/en/help/campaign-setup/advertiser-card-specifications.html suggests a 800x418px image.

### Post-level implementation
The code pulls from custom meta tags at the post level, but sets defaults based on other meta tags.

* `twitter:title` uses the custom meta field `twitter_title`, otherwise it uses the custom meta field `og_title`, then the SEO title if it's set. By default, it uses the regular post title.
* `twitter:description` uses the custom meta field `twitter_desc`, otherwise it uses the custom meta field `og_desc`, then it uses the custom meta description if it's set. By default, it uses the first 130 characters of the content.
* `twitter:image` uses the custom meta field `twitter_image`, otherwise it uses the custom meta field `og_iamge`, otherwise it uses the default from the settings page.

***

## Code Output

The code connects with `wp_head`

### Adds:

Single post example without image set:

	<meta name="twitter:card" content="summary" />
	<meta name="twitter:site" content="@firmidable" />
	<meta name="twitter:title" content="Renaming Your Law Firm: How to Avoid Mistakes" />
	<meta name="twitter:description" content="Discover the ins and outs of renaming your law firm. It’s simple on the surface, but complicated in the details. Read more in this post from Firmidable." />



***

## Link to file on GitHub

https://github.com/firmidable/firmidable-wordpress/blob/master/tmc/metadata/twitter_card.php

***

## Settings Page Location
* Metadata