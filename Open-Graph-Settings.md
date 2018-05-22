## Implementation
1. Navigate to "Metadata" under the "Firmidable" settings page.
1. Check the box that says **Use Open Graph Tags**
1. Enter the **Facebook App ID** - if you're not making a new one for the client at https://developers.facebook.com, use the Firmidable app ID.
1. Enter the **Default OG Image** with an absolute URL to the live site. https://developers.facebook.com/docs/sharing/best-practices/#images suggests a 1200x630px image.

### Post-level implementation
The code pulls from custom meta tags at the post level, but sets defaults based on other meta tags.

* `og:title` uses the custom meta field `og_title`, otherwise it uses the SEO title if it's set. By default, it uses the regular post title.
* `og:description` uses the custom meta field `og_desc`, otherwise it uses the custom meta description if it's set. By default, it uses the first 270 characters of the content.
* `og:image` uses the custom meta field `og_image`, otherwise it uses the default from the settings page.
* `og:locale` uses the custom meta field `og_locale`, otherwise the default is `en_US`.


***

## Code Output

The code connects with `wp_head`

### Adds:

Single post example:

	<meta property="fb:app_id" content="#########" />
	<meta property="og:type" content="article" />
	<meta property="article:author" content="" />
	<meta property="og:site_name" content="Firmidable" />
	<meta property="og:url" content="https://firmidable.com/renaming-your-law-firm-how-to-avoid-mistakes/" />
	<meta property="og:title" content="Renaming Your Law Firm: How to Avoid Mistakes" />
	<meta property="og:description" content="Discover the ins and outs of renaming your law firm. It’s simple on the surface, but complicated in the details. Read more in this post from Firmidable." />


***

## Link to file on GitHub

https://github.com/firmidable/firmidable-wordpress/blob/master/tmc/metadata/fb_og.php

***

## Settings Page Location
* Metadata