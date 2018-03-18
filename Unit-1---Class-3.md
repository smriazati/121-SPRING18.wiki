## Review: Local development workflow

> Workflow = ["an orchestrated and repeatable pattern"](https://en.wikipedia.org/wiki/Workflow).  

When you are in "local development", you should follow a local development workflow. A local development workflow is a general term to refer to all of the tasks that fall under the process of building a website. To have good workflow, take the time at the beginning of each development session to set up the right **development environment**, or in our case, a web browser (to look at our HTML site files) and a code editor. 

Here are a few key elements of good workflow: 

1. Always work on a well-organized project on local machine. All project files should be contained in one folder.
2. Frequently check the local version of your site in your web browser.
3. At key junctures, or at the end of each work session, use the File Manager to put your latest site files online. 
4. Test the online version of your site frequently, and check your work on other devices besides your laptop. Make sure everything behaves as expected across devices. 

## Review: Semantic HTML

We can use HTML tags to add additional layers of meaningful information to our content. For example, consider the metadata of a photo you take on your cell phone. Besides the content of the image, additional information about the file is useful, i.e. its timestamp (to display it chronologically), its location (geotags!), camera type, exposure settings, etc.  With semantic HTML tags, we can use HTML to structure our content meaningful.

Discuss the role of structure of the page rendered in this image. 

<img src="https://github.com/smriazati/121-SPRING18/blob/master/images/semantics.png?raw=true" width="600px" />

Writing HTML has another benefit too - it allows us to write CSS style rules ( to specify the design of this content (layout and appearance). 

> HTML is for content: structure and meaning.

> CSS is for design: layout and appearance.

Read more about [semantic HTML here](https://en.wikipedia.org/wiki/Semantic_HTML).


## Lecture: Intro to CSS and Selectors

[Intro to CSS and Selectors](https://docs.google.com/presentation/d/1gIhAtkGPkC18UGFVA3InYKhzpNbkLbdHOQ7OlvTqfqs/edit?usp=sharing)

Review the slides above. 

There are many kinds of **CSS selectors**, but they all do the same thing: they allow us to use the language of CSS to assign rules and values to HTML elements. Let's start off by talking about two of the most common ways to do CSS selectors:

1. We can select general HTML elements en masse, i.e. all of our `<p>` tags. For example, this code will change the font and font size for every paragraph tag in your page:

	p {
		font-family: Helvetica, Arial, sans-serif;
		font-size: 16px; 
	}

2. We can select specific HTML elements by naming them, i.e. adding a class or ID attribute in the HTML, and calling that class or ID in our CSS selector

First, we would add a **class** attribute to our HTML element. Then, we should decide what to name our class. We can [name it pretty much anything we want](https://www.w3schools.com/css/css_syntax.asp), but it should be semantic and meaningful. In this case, let's call it "biography".

	<p class="biography">Here is a little bit of information about me.</p>

Then, in the CSS, you can construct a class selector using with a period ("."):

	.biography {
		font-family: Helvetica, Arial, sans-serif;
		font-size: 16px;
	}

By the way, this selector does the exact same thing - but more *specifically*:
 
 	p.biography {
		font-family: Helvetica, Arial, sans-serif;
		font-size: 16px;
	}

Read more about [adding classes to your HTML elements here](https://www.w3schools.com/html/html_classes.asp). 

Read more about [selector syntax here](https://www.w3schools.com/css/css_syntax.asp).

## Activity: A new Roy bio site with CSS

In this activity, we will build a *new* version of the Roy bio site from last class. We will add a stylesheet to a new HTML template (provided), and we will add an image to our page. 

At this juncture, it becomes extremely important to maintain the digital organization principles we learned in last class. We are now going to build websites that required **multiple files**. All of the files for each website must live within one self-contained project folder. Follow these instructions carefully to set up the right development environment.

### Setting up our development environment

1. Make a **class3** folder in your **unit1** folder.
2. Open Atom, and create a new file and save it as **index.html**. Make sure to save it in the **class3** folder, and don't replace your work from last class!
3. In Atom, you should see that you have a tab open, and this tab is called "index.html". Close this tab.  We are going to reopen this file via the *project folder*.
4. In the Atom main menu, go to File > Add Project Folder. Navigate to **class3** and open the *entire* folder - not a specific file. 
5. If you opened the project folder correctly, you should see now see that Atom has a sidebar with all the files inside class3 (right now, there is only 1).
6. Now that we have our *project folder* open, let's practice adding another new file: our stylesheet. In the Atom menu, create a new file by going to File > New File.
7. Save this new file as **style.css**.
8. Look at the sidebar. You should now see two files. Yay! 
9. In Chrome, go to File > Open and open the index.html file you just made.
10. Congrats! You have now created the skeleton for the new Roy bio site, and you have set up your development environment. 

### Adding an image and plug in our stylesheet

1. Our index.html file is empty. Copy this HTML code into your empty file. **Note:** this code is different than what we wrote in the last class! This code includes additional structural tags that will work with the stylesheet. **Save the changes you just made to the index.html file by using the keyboard shortcut. 

		<!DOCTYPE html>
		<html>
		  <head>
		    <meta charset="UTF-8">
		    <meta name="viewport" content="width=device-width,initial-scale=1">

		    <title>About Roy Williams</title>

		    <meta name="author" content="Your name here">
		    <meta name="description" content="A little bit about Roy Williams">
		    <meta name="keywords" content="about roy, roy williams, unc basketball">

		    <link rel="stylesheet" type="text/css" href="STYLESHEET">

		  </head>
		  <body>

		    <header>
		      <h1>About Roy Williams</h1>
		      <h2>Get to know a little bit about Roy</h2>
		    </header>

		    <section class="bio">
		      <section class="bio-copy">
		          <p>Roy Allen Williams (born August 1, 1950) is an American college basketball coach for the <a href="https://en.wikipedia.org/wiki/University_of_North_Carolina_at_Chapel_Hill" target="_blank">North Carolina Tar Heels</a>. He started his college coaching career at North Carolina as an assistant coach for Dean Smith in 1978. In 1988, Williams became the head coach of the men's basketball team at Kansas, taking them to fourteen consecutive NCAA tournaments, collecting a .805 win percentage and winning nine conference titles over his fifteen-year span.</p>

		          <p>In 2003, Williams left Kansas to return to his alma mater North Carolina, replacing Matt Doherty as head coach of the Tar Heels. Since returning to North Carolina, Williams has won three <a href="https://en.wikipedia.org/wiki/NCAA_Division_I_Men%27s_Basketball_Tournament" target="_blank">national championships</a>, eight Atlantic Coast Conference conference titles, one AP National Coach of the Year award, and two ACC Coach of the Year awards. He is second all-time for most wins at both Kansas (behind Phog Allen) and North Carolina (behind mentor Dean Smith).</p>

		          <p>Williams is currently ranked seventh in total victories by a men's NCAA Division I college coach, winning 816 games to date. Williams has taken his teams to nine Final Fours in his careers at Kansas and North Carolina. He is the only coach in NCAA history to have led two different programs to at least four Final Fours each and the only basketball coach in NCAA history to have 350 or more victories at two NCAA Division 1 schools. He is also tenth all-time in the NCAA for winning percentage among men's college basketball coaches.</p>

		          <p>As a head coach, Williams has coached in a total of six NCAA championship games (1991, 2003, 2005, 2009, 2016, and 2017). On April 4, 2005, Williams won his first national title as his Tar Heels defeated the University of Illinois in the 2005 NCAA championship game. He again led the Tar Heels to a national title on April 6, 2009, against the Michigan State Spartans (see 2009 NCAA championship game). Williams won his third national championship on April 3, 2017 when he led the Tar Heels to victory against the Gonzaga Bulldogs. Williams is one of six NCAA Men's Division I college basketball coaches to have won at least three national championships.</p>

		          <p>In 2006, Williams was inducted into the College Basketball Hall of Fame. The following year, in 2007, Williams was inducted into the <a href="https://en.wikipedia.org/wiki/Basketball_Hall_of_Fame" target="_blank">Basketball Hall of Fame</a>.</p>
		      </section>

		      <section class="bio-image">
		        <img src="roy.jpg" alt="image of roy williams" />
		      </section>

		    </section> <!-- / .bio -->

		    <footer>
		      <p>Source: <a href="https://en.wikipedia.org/wiki/Roy_Williams_(coach)" target="_blank">Wikipedia</a>
		    </footer>

		  </body>
		</html>


2. This code contains a line for an image tag on Line 37. Based on the file path inside the "src" attribute, we can tell that this image tag is looking for a file called roy.jpg, and this file should live in the same folder as the index.html file (**class3**). Currently, we don't have any images in our project folder. We need to grab the image named roy.jpg and place it into our **class3** folder. Right click to download this image, and save it in your **class3** folder. 

<img src="https://github.com/smriazati/121-SPRING18/blob/master/images/roy.jpg?raw=true">. 

3. In Chrome, refresh your page and check your progress. What do you see? 
4. Back in Atom, in our index.html file on line 13, there is something missing. We need to "plug in" that new stylesheet file we made earlier. Change the value of the "href" attribute to say "style.css". 
5. Save the changes you just made to style.css, and check out how your site has changed in Chrome. What happened? 
6. Nothing has changed! Why not? While we have now plugged in a stylesheet to our index.html file, our stylesheet does not contain any CSS rules. Let's change that! Using the Atom sidebar, double click the **style.css** file to open it. Copy/paste the following code into your style.css file, and save the file.

		@import url('https://fonts.googleapis.com/css?family=Open+Sans|Roboto');

		body {
			background: #eaeaea;
			font-size: 16px;
			font-family: 'Open Sans', sans-serif;
			width: 100%;
		}

		a {
			color: #6300de; /* purple */
			text-decoration: none;
		}

		a:hover {
			text-decoration: underline;
		}

		h1, h2 {
			font-family: 'Roboto', sans-serif;
		}

		h1 {
			font-size: 2em;
		}

		h2 {
			font-size: 1.5em;
		}

		p {
			font-size: 0.9em;
		}


		/* layout */

		body {
			width: 100%;
		}

		header, footer {
			width: 50%;
			margin: 0 auto; /* center something with a specific width < 100% */
		}

		header {
			text-align: center;
		}

		img {
			max-width: 100%;
		}

		.bio {
			width: 80%;
			margin: 0 auto;
		}


		.bio-copy {
			float:left;
			width: 50%;
			padding-right: 3%;
		}

		.bio-image {
			float: right;
			width: 47%;
		}

6. Check out your progress in Chrome, and refresh the page. What do you see? [Something like this?](https://github.com/smriazati/121-SPRING18/blob/master/images/class3-finished.png?raw=true)


[Grab the complete code files here](https://github.com/smriazati/121-SPRING18/blob/master/templates/roybiosite-finished.zip?raw=true)

### Demo: CSS for Type & Color

Together in class, we will demo the following tasks in CSS, and we will also code suggestions from the class. 

1. Add a Google font
2. Change font-size and line-height of p, h1, h2 tags
3. Change the color of all links.
4. Class ideas! (Make buttons. More fun with links. Color scheme tools.)

Watch this video to review the process for putting Google Fonts on your site:  

[Sarah Demo: CSS for Type](https://www.youtube.com/watch?v=ql8tC7eQmHg)

**Note:** This video tutorial refers to a different project from a different course, and does not use Atom as the code editor. However, the workflow and principles remain the same. 


CSS Challenge: 

Make the following design changes to your page. Look up CSS rules and potential values via Google, and lean toward answers from W3 Schools or CSS Tricks.

* Change the base font size on the document to 18px; Hint: use a font-size property with body as a selector.
* Change the line height of all list items
* Change the font-weight of the second paragraph to be bold. Hint: use a class.
* Change the font-family of the document to a typeface of your choosing from  Google Fonts.
* Make all headings a different typeface.
* Remove the underline of the link above. The CSS property is text-decoration.
* Center the page heading
* Make the background color of the document Carolina blue. The hex code is #56a0d4.
* Make each of the the header, section and footer each have a different background color 
* Make the first five words of the first paragraph green. Hint: wrap them in a <span> tag and give it a class.



## Summary

* The local development workflow: a folder of files, a code editor, a browser, and a file manager when you're ready
* Adding classes to HTML
* Intro to CSS
* Understanding CSS selectors, and writing a few
* CSS rules for typography and color

## Homework

Review and upload

* Review the code in the provided CSS today and make sure you understand the impact of each rule. Change the rule values and experiment with making your own design changes.
* Upload the site we made today from your local machine onto your hosting, using File Manager. Note: we made a site with 3 files today (html, css, jpg). To place your new site online, you must upload *all 3 files* with your File Manager. Running into issues? Make sure you spelled all of the file names correctly, you saved all of yoru files, and uploaded the correct versions to your hosting account. Try using the keyboard shortcut command + shift + R (control instead of command on PC) to "hard reload" the page.

Finish CSS Tutorials
* Make sure you have finished the previously assigned Code Academy lessons on CSS
* Augment your understanding of CSS with additional tutorials - work through the [W3 School's modules on CSS](https://www.w3schools.com/css/css_intro.asp). I recommend you start with "CSS Intro" and stop after "CSS Inline Block".

Introduction to Chrome's Inspect Element Tool

* Review this [video tutorial](https://www.youtube.com/watch?v=9oYhq84ZqaE) and accompanying [text tutorial](http://www.wpbeginner.com/wp-tutorials/basics-of-inspect-element-with-your-wordpress-site/) to learn about Chrome's Inspect Element tool. Note that these tutorials focus on how to use IE for editing Wordpress templates (we'll get there in unit 2), not sites that are built from scratch using HTML and CSS. However, the workflow principles remain relevant, and this is a good head start on building design skills for project 2.

Get started on Project 1

* Project 1 asks you to create your biography site, with an image, custom CSS and additional HTML elements. You can produce Project 1 by rebuilding an HTML program from scratch, or pulling pieces from the sites we've made in class. Note that to receive an A on this project, you should not literally copy any of the provided code in class, but should use it as a starting point for your own work. 
