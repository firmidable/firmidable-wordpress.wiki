## Implementation
1. Navigate to "Firmidable" under the "Firmidable" settings page.
1. Check the box that says **Use Head Cleaner**

## Caveats
* Removing these options can break some rarely used integrations.
* The code this feature is based on was lost functionality; it's possible that this will be true again.

***

## Code Output
This code only removes functionality. 

### Removes:

***Emoji Support***

	<script type="text/javascript">
		window._wpemojiSettings = {"baseUrl":"https:\/\/s.w.org\/images\/core\/emoji\/2.4\/72x72\/","ext":".png","svgUrl":"https:\/\/s.w.org\/images\/core\/emoji\/2.4\/svg\/","svgExt":".svg","source":{"concatemoji":"https:\/\/dev.firmidable.com\/wp-includes\/js\/wp-emoji-release.min.js?ver=4.9.5"}};
		!function(a,b,c){function d(a,b){var c=String.fromCharCode;l.clearRect(0,0,k.width,k.height),l.fillText(c.apply(this,a),0,0);var d=k.toDataURL();l.clearRect(0,0,k.width,k.height),l.fillText(c.apply(this,b),0,0);var e=k.toDataURL();return d===e}function e(a){var b;if(!l||!l.fillText)return!1;switch(l.textBaseline="top",l.font="600 32px Arial",a){case"flag":return!(b=d([55356,56826,55356,56819],[55356,56826,8203,55356,56819]))&&(b=d([55356,57332,56128,56423,56128,56418,56128,56421,56128,56430,56128,56423,56128,56447],[55356,57332,8203,56128,56423,8203,56128,56418,8203,56128,56421,8203,56128,56430,8203,56128,56423,8203,56128,56447]),!b);case"emoji":return b=d([55357,56692,8205,9792,65039],[55357,56692,8203,9792,65039]),!b}return!1}function f(a){var c=b.createElement("script");c.src=a,c.defer=c.type="text/javascript",b.getElementsByTagName("head")[0].appendChild(c)}var g,h,i,j,k=b.createElement("canvas"),l=k.getContext&&k.getContext("2d");for(j=Array("flag","emoji"),c.supports={everything:!0,everythingExceptFlag:!0},i=0;i<j.length;i++)c.supports[j[i]]=e(j[i]),c.supports.everything=c.supports.everything&&c.supports[j[i]],"flag"!==j[i]&&(c.supports.everythingExceptFlag=c.supports.everythingExceptFlag&&c.supports[j[i]]);c.supports.everythingExceptFlag=c.supports.everythingExceptFlag&&!c.supports.flag,c.DOMReady=!1,c.readyCallback=function(){c.DOMReady=!0},c.supports.everything||(h=function(){c.readyCallback()},b.addEventListener?(b.addEventListener("DOMContentLoaded",h,!1),a.addEventListener("load",h,!1)):(a.attachEvent("onload",h),b.attachEvent("onreadystatechange",function(){"complete"===b.readyState&&c.readyCallback()})),g=c.source||{},g.concatemoji?f(g.concatemoji):g.wpemoji&&g.twemoji&&(f(g.twemoji),f(g.wpemoji)))}(window,document,window._wpemojiSettings);
	</script>
	<style type="text/css">
	img.wp-smiley,
	img.emoji {
		display: inline !important;
		border: none !important;
		box-shadow: none !important;
		height: 1em !important;
		width: 1em !important;
		margin: 0 .07em !important;
		vertical-align: -0.1em !important;
		background: none !important;
		padding: 0 !important;
	}
	</style>

***XML-RPC Code***

	<link rel="EditURI" type="application/rsd+xml" title="RSD" href="https://dev.firmidable.com/xmlrpc.php?rsd" />

***Windows Live Writer Manifest***

	<link rel="wlwmanifest" type="application/wlwmanifest+xml" href="https://dev.firmidable.com/wp-includes/wlwmanifest.xml" />

***Meta Generator***

	<meta name="generator" content="WordPress 4.9.5" />

***Link Rel=Shortlink***

	<link rel='shortlink' href='https://dev.firmidable.com/' />

***JSON Cache***

	<link rel='https://api.w.org/' href='https://dev.firmidable.com/wp-json/' />

***OEmbed Links***

	<link rel="alternate" type="application/json+oembed" href="https://dev.firmidable.com/wp-json/oembed/1.0/embed?url=https%3A%2F%2Fdev.firmidable.com%2F" />
	<link rel="alternate" type="text/xml+oembed" href="https://dev.firmidable.com/wp-json/oembed/1.0/embed?url=https%3A%2F%2Fdev.firmidable.com%2F&#038;format=xml" />

***Footer WP-Embed JS***

	<script type='text/javascript' src='https://dev.firmidable.com/wp-includes/js/wp-embed.min.js?ver=4.9.5'></script>

## Link to file on GitHub
https://github.com/firmidable/firmidable-wordpress/blob/master/tmc/head-cleaner/head-cleaner.php

***

## Settings Page Location
* Firmidable