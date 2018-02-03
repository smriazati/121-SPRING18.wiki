## Lecture: Plugins

What is a plugin? Plugins are bundled pieces of functionality that are meant to work “out of the box”. Here are some functions a plugin might do: 

* Lightbox can make images open bigger, in page overlay
* Boost security
* Integrate social media channels
* Generate lists of related posts
* Boost admin tools, like adding content duplication
* Create new post types
* Add new user roles
* Add custom fields
* Manage a contact form 

[Read more about plugins here](http://www.wpbeginner.com/glossary/plugin/ 
).

### Plugins suggestions

Bad plugins can break your site. **Only install plugins from the Wordpress directory.** Look for plugins that have been updated recently and have lots of downloads.

* [Featured Video Plus](https://wordpress.org/plugins/featured-video-plus/)
* [Instagram Feed](https://wordpress.org/plugins/instagram-feed/)
* [Simple Lightbox](https://wordpress.org/plugins/simple-lightbox/)
* [Envira Gallery](https://enviragallery.com/)
* [NextGen Gallery](https://www.imagely.com/wordpress-gallery-plugin/nextgen-gallery/)
* [Social Media Icons](https://www.ultimatelysocial.com/)
* [Easy Google Fonts](https://wordpress.org/plugins/easy-google-fonts/)
* [Featherlight - Lightbox](https://wordpress.org/plugins/wp-featherlight/)
* [Smush Image Compression](https://wordpress.org/plugins/wp-smushit/)



## Activity: Widgets - Do we need them?

The theme you chose might have come with some widgets. Let's ask ourselves, do our users need to serach? Do they need a category sidebar, if we don't have any categories? Let's discuss and demo in class how to deactivate unneeded widgets. 

Check our this article for a refresher on a widget is.(https://codex.wordpress.org/WordPress_Widgets). [Check out this article for a refresher on how to delete them](https://www.inmotionhosting.com/support/edu/wordpress/wordpress-plugins-widgets/add-remove-sidbar-widgets). 


## Activity: Using CSS to modify the theme

Use the Customize menu to save your custom CSS. 


1. Access the **Customize** menu here:

<img src="https://github.com/smriazati/121-SPRING18/blob/master/images/customize.png" width="800px"/>

2. Choose **Additional CSS** option from the sidebar. This is where you will paste your custom CSS rules.

### Making links into Call to Action buttons

What is a Call to Action button? A CTA button asks your user to do a specific action. 

<img src="https://media.licdn.com/mpr/mpr/AAEAAQAAAAAAAAzSAAAAJDYwYzJlMTBlLThhNjctNDRiZS1iOTM3LTQ1ZGI0NDM1OTNiNg.jpg"/>

More on [making good CTA buttons here](http://www.uxbooth.com/articles/good-call-to-action-buttons/).

We will demo this in class.

### Adding Google Fonts


1. Grab CSS import rule from font specimen from Google Fonts
	
		@import url('https://fonts.googleapis.com/css?family=Roboto');

2. Paste this import rule in the first line of the Customize menu
3. Use Inspect element to identify the selector of the text to style, and use CSS to apply the rule, i.e.: 
	
		p {
			font-family: Roboto, sans-serif;
			font-size: 16px;
		}


## Summary

* Using plugins
* Removing unnecessary widgets and sidebars
* User experience review
* Using CSS to clean up our sites (custom CSS is required for Project 2!)

## Homework

Work on project 2. If you're unsure where to start, focus on **content** and **design** separately. Do you have the copy and images to show off your work? Do you have a site map / menu structure? Is your theme in good shape? See Sakai > Resources for the project description and rubric. 
