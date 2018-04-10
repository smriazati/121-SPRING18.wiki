## Wordpress Plugins

What is a plugin? From the [the Wordpress Codex:](https://codex.wordpress.org/Managing_Plugins)

`Wordpress Plugins are packages of PHP scripts that extend the functionality of WordPress. They offer new additions to your blog that either enhance features that were already available or add otherwise unavailable new features to your site.`

Here are some things a plugin might do: 

* Lightbox effect on images (open bigger overlaid on top of page)
* Boost security
* Integrate social media channels
* Generate lists of related posts
* Boost admin tools, like adding content duplication
* Create new post types
* Add new user roles
* Add custom fields
* Manage a contact form 

For a how-to guide for working with plugins, [the Wordpress Codex tells you everything you need to know](https://codex.wordpress.org/Managing_Plugins)

### Security & Plugins

Bad plugins can break your site. **Only install plugins from the Wordpress directory.** Look for plugins that have been updated recently and have lots of downloads.

### Plugins suggestions

For inspiration, check out these plugins that former students have used on their portfolio sites: 

* [Featured Video Plus](https://wordpress.org/plugins/featured-video-plus/)
* [Instagram Feed](https://wordpress.org/plugins/instagram-feed/)
* [Simple Lightbox](https://wordpress.org/plugins/simple-lightbox/)
* [Envira Gallery](https://enviragallery.com/)
* [NextGen Gallery](https://www.imagely.com/wordpress-gallery-plugin/nextgen-gallery/)
* [Social Media Icons](https://www.ultimatelysocial.com/)
* [Easy Google Fonts](https://wordpress.org/plugins/easy-google-fonts/)
* [Featherlight - Lightbox](https://wordpress.org/plugins/wp-featherlight/)
* [Smush Image Compression](https://wordpress.org/plugins/wp-smushit/)



## Wordpress Widgets

Widgets. Do you need them? The theme you chose might have come with some widgets. You should carefully consider if they are necessary, and deactivate them if they are not.

For example, many themes automatically insert a search function. From a user experience perspective, do you want to permit or encourage your users to search your site? From an interaction design perspective, you will need to test and design all states of your search results. 

Beyond search bars, what about sidebars? Your theme may offer full width page templates, which avoid a sidebar that may distract from your work. 

[Read more about widgets on the Wordpress Codex](https://codex.wordpress.org/WordPress_Widgets). 

[Check out this article for a refresher on how to delete them](https://www.inmotionhosting.com/support/edu/wordpress/wordpress-plugins-widgets/add-remove-sidbar-widgets). 


## Customizing Themes with CSS 

We can use the Customize menu to write our own CSS and apply it to our page. 

Access the **Customize** menu here:

<img src="https://github.com/smriazati/121-SPRING18/blob/master/images/customize.png" width="800px"/>

In the sidebar, choose **Additional CSS** option (it will be the last option). This is where you will paste your custom CSS rules.

How do you know what CSS rules to write? First, remember that all the CSS currently affecting your site is contained within the theme that you have activated. This means that you can use the browser's Inspect Element tool to determine what rules are doing what, and you can construct your own rules to override the theme. 

### Demo: Adding Google Fonts

1. Grab CSS import rule from font specimen from Google Fonts
	
		@import url('https://fonts.googleapis.com/css?family=Roboto');

2. Paste this import rule in the first line of the Customize menu
3. Use Inspect element to identify the selector of the text to style, and use CSS to apply the rule, i.e.: 
	
		p {
			font-family: Roboto, sans-serif;
			font-size: 16px;
		}

### Demo: Hiding Stuff

You can use the CSS display rule to hide elements of your theme that you don't want to show. 

First, use Inspect Element to determine the **class name** of the element you want to hide. 

Then, use this CSS rule to hide it: 

`    .element-to-hide {
           display: none;
     }
`
       


## Summary

* Using plugins
* Removing unnecessary widgets and sidebars
* Using CSS to clean up our sites (custom CSS is required for Project 2!)

## Homework

Work on project 2. If you're unsure where to start, focus on **content** and **design** separately. Do you have the copy and images to show off your work? Do you have a site map / menu structure? Is your theme in good shape? See Sakai > Resources for the project description and rubric. 
