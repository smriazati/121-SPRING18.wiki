## Review: Local development workflow

1. Work on a well-organized project on local machine. All project files should be contained in one folder.
2. Test local version in a web browser by using Chrome > File > Open > index.html.
3. At key junctures, or at the end of each work session, use the File Manager to put your latest site online. 
4. Test the online version of your site frequently, and on other devices besides your laptop. Make sure everything behaves as expected across devices. 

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

First, we would add a **class** attribute to our HTML element. 

	<p class="biography">Here is a little bit of information about me.</p>

Then, in the CSS, you can construct a class selector using the "."

        .biography {
		font-family: Helvetica, Arial, sans-serif;
		font-size: 16px;
	}

By the way, this does the exact same thing - but more *specifically*:
 
        p.biography {
		font-family: Helvetica, Arial, sans-serif;
		font-size: 16px;
	}

Read more about [adding classes to your HTML elements here](https://www.w3schools.com/html/html_classes.asp). 

## Activity: A new Roy bio site, with CSS

In this activity, we will build a *new* version of the Roy bio site from last class. Let's start with a new HTML page. I will provide starter code that is more structured, and thus easier to apply CSS.

### Setting up our development environment

1. Make a **class3** folder in your **unit1** folder.
2. Open Atom, and create a new file and save it as **index.html**. Make sure to save it in the **class3** folder, and don't replace your work from last class!
3. Now, close the tab that says index.html. We are going to reopen the *project folder*.
4. In the Atom menu, go to File > Add Project Folder. Navigate to **class3** and open the *entire* folder - not a specific file. You should see a sidebar with all the files inside class3 (right now, there is only 1).
4. Now that we have our *project folder* open, let's add another new file: our stylesheet. In the Atom menu, go to File > New File.
5. Save this new file as **style.css**.
6. You should now see two files in the sidebar of your Atom. Yay! 
7. In Chrome, go to File > Open and open the **class3** index.html file.

### Adding an image and plug in our stylesheet

1. [Our HTML file is empty. Copy this HTML code into your empty file. This code includes additional structural tags that will work with the stylesheet. Save the file. 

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


2. This code contains a line for an image tag on Line 37. This image tag is looking for a file called roy.jpg, in the same folder as the index.html file (**class3**). We need to grab the image named roy.jpg and place it into our **class3** folder. Right click to download this image, and save it in your **class3** folder. 

<img src="https://github.com/smriazati/121-SPRING18/blob/master/images/roy.jpg?raw=true">. 

3. In Chrome, refresh your page and check your progress. What do you see? 
4. Back in Atom, in our index.html file on line 13, there is something missing. We need to "plug in" that new stylesheet file we made earlier. **Change the "href" to say "style.css"**. Click save.
5. If you checked out Chrome, nothing has changed. That's because we plugged in the stylesheet, but there are no rules inside our styleet to change layout or appearance. Let's change that! In the Atom sidebar, double click the **style.css** file to open it. Copy/paste this code into your style.css file, and save the file.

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

### Adding in typography & color rules

If you miss the class demo, or if you would like a refresher watch this video: [Sarah Demo: CSS for Type](https://www.youtube.com/watch?v=ql8tC7eQmHg) This video tutorial refers to a different (MEJO187 Project) and uses a different code editor, but should serve as a good refresher.

In class, we will do these demos and additional class suggestions as a demo in class.

1. Add a Google font
2. Change font-size and line-height of p, h1, h2 tags
3. Change the color of all links.
4. Class ideas! (Make buttons. More fun with links. Color scheme tools.)


## Summary

* The local development workflow: a folder of files, a code editor, a browser, and a file manager when you're ready
* Adding classes to HTML
* Intro to CSS
* Understanding CSS selectors, and writing a few
* Inspect element
* CSS rules for typography and color

## Homework

Review and upload

* Review the code in the provided CSS today and make sure you understand the impact of each rule. Change the rule values and experiment with making your own design changes.
* Upload the site we made today from your local machine onto your hosting, using File Manager. Note: we made a site with 3 files today (html, css, jpg). To place your new site online, you must upload *all 3 files* with your File Manager. Running into issues? Make sure you spelled all of the file names correctly, you saved all of yoru files, and uploaded the correct versions to your hosting account. Try using the keyboard shortcut command + shift + R (control instead of command on PC) to "hard reload" the page.

Get started on Project 1

* Project 1 asks you to create your biography site, with an image, custom CSS and additional HTML elements. You can produce Project 1 by rebuilding an HTML program from scratch, or pulling pieces from the sites we've made in class. Note that to receive an A on this project, you should not literally copy any of the provided code in class, but should use it as a starting point for your own work. 

Check in with me

* Email me a question / update on where you're at. Is a topic still unclear? Is there something we haven't covered that you are interested in?




