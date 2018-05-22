## Implementation
1. Navigate to "Metadata" under the "Firmidable" settings page.
1. Check the box that says **Use Firmidable Meta Tags**
1. Add a character to act as a separator between the page and the site in the `title` tag. The default is `|`

### Post-level implementation
The code pulls from custom meta tags at the post level.

**Title Tags**
* To replace the full title, including the separator and the site name, use the custom meta field **seo_full_title**
* To show the title as `CUSTOM | Site Name`, use the custom meta field **focus_kw**
* By default, the homepage will be `Site Name | Tagline`
* Author pages will be `Articles By Author Display Name | Site name`
* Archive pages will use the default archive title.

**Meta Description**
* By default, the meta description will be set to the first **155 characters** of the page content, with an ellipsis.
* If an excerpt is set, the meta description will be the post excerpt.
* To set a custom meta description, use the custom meta field **meta_desc**


## Caveats
* You must remove any `title` tag in the theme.

***

## Code Output
The title code sets theme support for the title tag, then connects with `pre_get_document_title` for the full title replacement and `document_title_parts` for the partial replacements.

The meta descrtption connects with `wp_head`

### Adds:

Default homepage title, custom meta description:

	<title>Firmidable | The Nation’s Best Legal Marketing Agency</title>
	<meta name="description" content="Grow your law firm based on the metrics that matter to you. Discover best-in-class legal marketing and strategic planning from Firmidable." />

***

## Link to file on GitHub
Title: https://github.com/firmidable/firmidable-wordpress/blob/master/tmc/metadata/seo_meta.php#L2

Meta Description: https://github.com/firmidable/firmidable-wordpress/blob/master/tmc/metadata/seo_meta.php#L53

***

## Settings Page Location
* Metadata