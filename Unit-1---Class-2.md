## Activity: Getting organized

<img src="http://womenwriteaboutcomics.com/wp-content/uploads/2015/08/55501097.jpg" width="300px" />

Are you a digitally organized person? Be honest with yourself. It's ok if you're not! Maybe you've gone years saving files to your Desktop and everything has mostly gone ok for you. That's great. Unfortunately, in the world of digital storytelling, digital *organization* is a **key** ingredient for success. Actually, in any career path you choose, digital organization is a solid professional skill guaranteed to impress any future supervisor.  The good thing is, it's not hard to be digitally organized! It requires only a bit of planning, and adherence to few key rules:

1. Self-contained project folders, i.e. all assets for a project are saved into one parent project folder. 
2. Name your folders and files meaningfully
3. Establish a versioning system in your file names
3. Back up your files **frequently**

Let's take a moment to organize ourselves. File names below are suggested, and you may rename based on your own naming preferences. However, your HTML file should always be called "index.html" (more on that later) and [you should avoid using spaces and uppercase characters in folder and file names](https://softwareengineering.stackexchange.com/questions/355908/should-i-avoid-using-spaces-in-my-filenames/355916).

1. Go to where you usually save files for your classes. Is it your Documents folder? Or a Spring 2018 folder?
 Create a folder for the class called **mejo121**. 
2. Inside the class folder you just made, create a folder for our first unit, named **unit1**
3. Inside the unit1 folder, create a folder for files from our first class named **class1**.
4. Practice moving your files into folders. Find that index.html file that we made in the last class together. Move that file into the **class1** folder.
5. Let's keep up our new system. Go back to the **unit1** folder, and inside there, make a **class2** folder. So organized!

![organized folder](https://github.com/smriazati/121-SPRING18/blob/master/images/organized-folder.png?raw=true)

On our computer's hard drives, we have just created a folder structure to organize our files, so it's easier for us to find them in the future. In just a few minutes, we have established a version control system (i.e. class1, class2, etc.) where we can keep track of our project files by day. Continue to organize your projects like from this class onward... 

>PSA: Back up your files - either on the cloud (Box, Google Drive, Dropbox), or on an external hard drive.

## Lecture: Intro to HTML

We start with a comparison. What is the difference between these two documents:

* [Document A](https://drive.google.com/open?id=1QqncBXK3NFrrzDL5ZkWQWthhFyZj907v)
* [Document B](https://drive.google.com/open?id=19DkDqPuucIr-3ASclmPU210rr8d4Y4im)

One is an example of unstructured content:
<img src="https://github.com/smriazati/121-SPRING18/blob/master/images/unit1-unstructured.png?raw=true" alt="unstructured">

And the other demonstrates structured content: 

<img src="https://github.com/smriazati/121-SPRING18/blob/master/images/unit1-structured.png?raw=true" alt="structured">

**HTML**, or hypertext markup lanugage, allows us to add structured information to organize our documents. We can use the language of HTML (tags) to "mark up" our documents, adding an additional layers of meaningful information. For example, consider a hyperlink: 

A link is really two pieces of information: 

1. Information about the location of the file or page you are linking to, i.e. the destination
2. Information about how to label the interface for the user, i.e. what does the link text say? 

Here is the HTML tag to create a link to the website <a href="http://www.unc.edu">unc.edu</a>a> that reads "Go to UNC homepage".

	<a href="http://www.unc.edu">Go to UNC homepage</a>

Here is another version of that same link, but this link will open in a *new* tab! 

	<a href="http://www.unc.edu" target="_blank">Go to UNC homepage</a>

> **User Experience Tip:** As the designer, you will decide which links should open in a new tab, and which should not!

Read more about hyperlinks, or anchor tags [here](https://www.w3schools.com/tags/tag_a.asp).

Read more about HTML and its history [here](https://en.wikipedia.org/wiki/HTML).


## Activity: First complete HTML page

Follow these instructions to build our first complete HTML page. 

1. Open up Atom, and create a new file by going to to File > New File.
2. First, save your file. Go to File > Save and navigate to the class2 folder that we made earlier. Name your file *index.html* and click save.
3. Copy this code into your file.

		<!DOCTYPE html>
			<html>
				<head>
					<meta charset="UTF-8">
					<meta name="viewport" content="width=device-width,initial-scale=1">

					<title>About Roy Williams</title>

					<meta name="author" content="Your Name">
					<meta name="description" content="A little bit about Roy Williams">
					<meta name="keywords" content="about roy, roy williams, unc basketball">

				</head>
				<body>

					<!-- Your content will go here -->

				</body>
			</html>

4. Use the Chrome browser to open your index.html file and check your progress locally. What do you see?
5. Back in Atom, immediately after the opening `<body>` tag, paste this header content. 
		
		<header>
			<h1>About Roy Williams</h1>
			<h2>Get to know a little bit about Roy</h2>
		</header>

6. This is a good time to *save your file*. Practice saving using the keyboard shortcut command + S (control + S on PC)
7. Go back to Chrome and refresh your page. Now what do you see? What changed? How has the content of the page changed? What meaning does the `<header>` tag and its contents give to the page? For example, how would structured header information help out a search enginge? 
8. Back in Atom, paste the following code underneath your closing `</header>` tag.

		<section>

			<p>Roy Allen Williams (born August 1, 1950) is an American college basketball coach for the <a href="https://en.wikipedia.org/wiki/University_of_North_Carolina_at_Chapel_Hill">North Carolina Tar Heels</a>. He started his college coaching career at North Carolina as an assistant coach for Dean Smith in 1978. In 1988, Williams became the head coach of the men's basketball team at Kansas, taking them to fourteen consecutive NCAA tournaments, collecting a .805 win percentage and winning nine conference titles over his fifteen-year span.</p>

         	<p>In 2003, Williams left Kansas to return to his alma mater North Carolina, replacing Matt Doherty as head coach of the Tar Heels. Since returning to North Carolina, Williams has won three <a href="https://en.wikipedia.org/wiki/NCAA_Division_I_Men%27s_Basketball_Tournament">national championships</a>, eight Atlantic Coast Conference conference titles, one AP National Coach of the Year award, and two ACC Coach of the Year awards. He is second all-time for most wins at both Kansas (behind Phog Allen) and North Carolina (behind mentor Dean Smith).</p>

          	<p>Williams is currently ranked seventh in total victories by a men's NCAA Division I college coach, winning 816 games to date. Williams has taken his teams to nine Final Fours in his careers at Kansas and North Carolina. He is the only coach in NCAA history to have led two different programs to at least four Final Fours each and the only basketball coach in NCAA history to have 350 or more victories at two NCAA Division 1 schools. He is also tenth all-time in the NCAA for winning percentage among men's college basketball coaches.</p>

		</section>

7. Save your file. Check your progress again in Chrome.

8. After the closing `</section> `tag, paste the following code:

		<footer>
			<p>Source: <a href="https://en.wikipedia.org/wiki/Roy_Williams_(coach)">Wikipedia</a>

		</footer>

9. **Important:** The last two lines of code in your page should **always** be:

		</body>
		</html>

10. Use Chrome to check out the local site that you just built. Consider this question: What does HTML add? What information does this page display in the _front-end_, or what the users see in the browser, compared to the information contained in the tags in the _back-end_, or the code you wrote. 

11. Practice using File Manager to upload this new index.html to your hosting space. You should delete or replace the previous Hello World file. That's ok, because you have it saved in your class1 folder! 


**Conclusion:** Here is the final version of the code:

	<!DOCTYPE html>
	<html>
	  <head>
	    <meta charset="UTF-8">
	    <meta name="viewport" content="width=device-width,initial-scale=1">

	    <title>About Roy Williams</title>

	    <meta name="author" content="Your name here">
	    <meta name="description" content="A little bit about Roy Williams">
	    <meta name="keywords" content="about roy, roy williams, unc basketball">


	  </head>
	  <body>

	    <header>
	      <h1>About Roy Williams</h1>
	      <h2>Get to know a little bit about Roy</h2>
	    </header>

	    <section>
	      <p>Roy Allen Williams (born August 1, 1950) is an American college basketball coach for the <a href="https://en.wikipedia.org/wiki/University_of_North_Carolina_at_Chapel_Hill" target="_blank">North Carolina Tar Heels</a>. He started his college coaching career at North Carolina as an assistant coach for Dean Smith in 1978. In 1988, Williams became the head coach of the men's basketball team at Kansas, taking them to fourteen consecutive NCAA tournaments, collecting a .805 win percentage and winning nine conference titles over his fifteen-year span.</p>

	      <p>In 2003, Williams left Kansas to return to his alma mater North Carolina, replacing Matt Doherty as head coach of the Tar Heels. Since returning to North Carolina, Williams has won three <a href="https://en.wikipedia.org/wiki/NCAA_Division_I_Men%27s_Basketball_Tournament" target="_blank">national championships</a>, eight Atlantic Coast Conference conference titles, one AP National Coach of the Year award, and two ACC Coach of the Year awards. He is second all-time for most wins at both Kansas (behind Phog Allen) and North Carolina (behind mentor Dean Smith).</p>

	      <p>Williams is currently ranked seventh in total victories by a men's NCAA Division I college coach, winning 816 games to date. Williams has taken his teams to nine Final Fours in his careers at Kansas and North Carolina. He is the only coach in NCAA history to have led two different programs to at least four Final Fours each and the only basketball coach in NCAA history to have 350 or more victories at two NCAA Division 1 schools. He is also tenth all-time in the NCAA for winning percentage.

	    </section>

	    <footer>
	      <p>Source: <a href="https://en.wikipedia.org/wiki/Roy_Williams_(coach)" target="_blank">Wikipedia</a>
	    </footer>

	  </body>
	</html>


## Summary
* Digital organization = good habits for life!
* How to use a code editor to build an HTML page from scratch
* **Local vs. online:** Practice uploading website files into online hosting space using File Manager


## Homework

### Start working on Project 1
 
* Start to build your own valid HTML page for project 1. See the project description on Sakai for required elements. You may use the Roy Williams site from today's class as a template or starting point for your project, however...
* ... Add more content and HTML tags beyond what we have covered in class so far.  Try adding a bulleted list, some sub-headlines and additional links. Independently research more information about HTML, and practice using search engines to look up reference information about HTML tags and syntax rules. 

### More HTML

* Read this article about [Semantic HTML](https://internetingishard.com/html-and-css/semantic-html)
* Finish HTML intro on Code Academy. Review the articles assigned in last class.
* If you are feeling behind on HTML, you might refer to relevant videos in the Lynda.com HTML Essential Training videos. 

### Introduction to CSS

* Complete the [Introduction to CSS Modules on Code Academy](https://www.codecademy.com/courses/web-beginner-en-TlhFi/0/1?curriculum_id=50579fb998b470000202dc8b#), Sections 1 - 26 (all of them).
* Read these articles about the language of CSS:
	* [How CSS Works](https://developer.mozilla.org/en-US/docs/Learn/CSS/Introduction_to_CSS/How_CSS_works)
	* [CSS syntax](https://developer.mozilla.org/en-US/docs/Learn/CSS/Introduction_to_CSS/Syntax)
	* [Selectors](https://developer.mozilla.org/en-US/docs/Learn/CSS/Introduction_to_CSS/Selectors)

### CSS Challenge! 

Try to create your own *external* style sheet and link it to the biographical HTML page you are building.

First, create the file locally using Atom, and save it as style.css inside your site's folder. Write the appropriate HTML to link your external style sheet to the HTML page you are building (index.html). Try adding CSS styles to your style.css file to change the following: 

* Change the base font size of the whole document to 18px 
* Add a list to your HTML. Change the line height of all list items. 
* Change the font-weight of any single paragraph to be bold. (Hint: use a class)
* Change the font-family of the document to a sans-serif typeface
* Add several headings (`<h1>,<h2>,<h3>`, etc.) to your HTML document. Change the font-family of the headings to a serif typeface. 
* Add a link to your HTML document. Use CSS to remove the underline of the link (Hint: the CSS property is text-decoration)
* Center the headings! 
* Change the background color of the document using a Hex code. Use [](https://htmlcolorcodes.com/color-picker/) to find a hex code you like! 
* Add `<header>, <section> and <footer>` around your HTML content. Use CSS to make each of the the header, section and footer have a different background color.

Tips - Use the internet to look up additional CSS properties and see what they do. [W3 Schools](https://www.w3schools.com/css/) and [CSS Tricks](https://css-tricks.com/almanac/) are some good resources. 

**The last step:** After you finish working locally, practice uploading your new style.css & index.html files to your hosting using the File Manager. 

**Not seeing updates to your online site?** Try *hard reloading* the browser using the keyboard shortcut command + shift + R (ctrl+shift+R on PC!)





