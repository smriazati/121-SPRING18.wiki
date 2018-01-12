## Activity: Getting organized

<img src="http://womenwriteaboutcomics.com/wp-content/uploads/2015/08/55501097.jpg" width="300px" />

Are you a digitally organized person? Be honest with yourself. It's ok if you're not! Maybe you've gone years saving files to your Desktop and everything has mostly gone ok. Unfortunatley, in the world of digital storytelling, digital organization is a **key** ingredient for success. Actually, in any career path you choose, digital organization is a solid professional skill guaranteed to impress any future supervisor.  The good thing is, it's not hard to be digitally organized! It requires a bit of planning, and a few key rules:

1. Save projects info folders
2. Write good names for your folders
3. Establish a versioning system
3. Back up your files frequently

Let's take a moment to organize ourselves. File names below are suggested, and you may rename based on your own naming preferences. However, your HTML file should always be called "index.html" (more on that later) and [you should avoid using spaces and uppercase characters in folder and file names](https://softwareengineering.stackexchange.com/questions/355908/should-i-avoid-using-spaces-in-my-filenames/355916).

1. Create a folder for the class called **mejo121**.
2. Create a folder for unit 1 named **unit1**
3. Create a folder for class 1 named **class1**.
4. Move your index.html file from our first class into the **class1** folder.
5. Go ahead and make a **class2** folder. This should live right next to class1, inside our unit1 folder. So organized!

On our computer's hard drives, we have just created a folder structure to organize our files, so it's easier for us to find them in the future. In just a few minutes, we have established a version control system (i.e. class1, class2, etc.) where we can keep track of our project files by day.

>PSA: Back up your files - either on the cloud (Box, Google Drive, Dropbox), or on an external hard drive.

## Lecture: Intro to HTML

A question: What is the difference between:

* [Document A](https://drive.google.com/open?id=1QqncBXK3NFrrzDL5ZkWQWthhFyZj907v)
* [Document B](https://drive.google.com/open?id=19DkDqPuucIr-3ASclmPU210rr8d4Y4im)

Unstructured content:
<img src="https://github.com/smriazati/121-SPRING18/blob/master/images/unit1-unstructured.png?raw=true" alt="unstructured">

Structured content: 

<img src="https://github.com/smriazati/121-SPRING18/blob/master/images/unit1-structured.png?raw=true" alt="structured">

**HTML**, or hypertext markup lanugage, allows us to give structure to our documents. That's the *markup* part of its name means. Another imporant part of the name is *hypertext*. Hypertext means that we can create *hyperlinks*, or connect two files together. Nowadays, we just call them links. Links are the very foundation of the web! 

[Read more about HTML and its history here](https://en.wikipedia.org/wiki/HTML).

What is a link? A link is really two things:

1. Information about *where the destination of the link is*
2. Information about how to present the link - as text, a button, an image, etc.

Here is the HTML tag to create a link to the website <a href="http://www.unc.edu">unc.edu</a>a> that reads "Click on me".

	<a href="http://www.unc.edu">Click on me</a>

Here is another version of that same link, but this link will open in a *new* tab! 

	<a href="http://www.unc.edu" target="_blank">Click on me</a>


These are called HTML anchor tags. Read more about [anchor tags here](https://www.w3schools.com/tags/tag_a.asp).


## Activity: First real HTML page

Let's start to build our first real HTML page:

1. Open up Atom, and go to File > New File.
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
5. Back in Atom, immediately after the opening <body> tag, paste this header content. *Save your file* using the keyboard shortcut command + S (control + S on PC)

			<header>
				<h1>About Roy Williams</h1>
				<h2>Get to know a little bit about Roy</h2>
			</header>

5. Go back to Chrome and refresh your page. Now what do you see?
6. Back in Atom, paste the following code underneath your closing </header> tag.

		<section>

			<p>Roy Allen Williams (born August 1, 1950) is an American college basketball coach for the <a href="https://en.wikipedia.org/wiki/University_of_North_Carolina_at_Chapel_Hill">North Carolina Tar Heels</a>. He started his college coaching career at North Carolina as an assistant coach for Dean Smith in 1978. In 1988, Williams became the head coach of the men's basketball team at Kansas, taking them to fourteen consecutive NCAA tournaments, collecting a .805 win percentage and winning nine conference titles over his fifteen-year span.</p>

         	<p>In 2003, Williams left Kansas to return to his alma mater North Carolina, replacing Matt Doherty as head coach of the Tar Heels. Since returning to North Carolina, Williams has won three <a href="https://en.wikipedia.org/wiki/NCAA_Division_I_Men%27s_Basketball_Tournament">national championships</a>, eight Atlantic Coast Conference conference titles, one AP National Coach of the Year award, and two ACC Coach of the Year awards. He is second all-time for most wins at both Kansas (behind Phog Allen) and North Carolina (behind mentor Dean Smith).</p>

          	<p>Williams is currently ranked seventh in total victories by a men's NCAA Division I college coach, winning 816 games to date. Williams has taken his teams to nine Final Fours in his careers at Kansas and North Carolina. He is the only coach in NCAA history to have led two different programs to at least four Final Fours each and the only basketball coach in NCAA history to have 350 or more victories at two NCAA Division 1 schools. He is also tenth all-time in the NCAA for winning percentage among men's college basketball coaches.</p>

		</section>

7. Save your file and check your progress again in Chrome.

8. After the closing </section> tag, paste the following code:

		<footer>
			<p>Source: <a href="https://en.wikipedia.org/wiki/Roy_Williams_(coach)">Wikipedia</a>

		</footer>

9. Keep in mind that the last two lines of code in your page should always be:

		</body>
		</html>

10. Check the local version of your site in the browser. Practice by uploading this new index.html to your hosting using File Manager (this will replace your Hello World site with your new bio site about Roy.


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
* Practice placing this HTML page into domain


## Homework

Finish today's lesson

* Use the File Manager to upload your new bio site about Roy
* Add more content and HTML tags to the page we were working on today.  Try adding a bulleted list, some subheadlines and additional links.


Catch up on HTML

* Finish HTML intro on Code Academy. Review the articles assigned in last class.

Introduction to CSS

* Prepare for next class by reading these articles about the language of CSS:
	* [How CSS Works](https://developer.mozilla.org/en-US/docs/Learn/CSS/Introduction_to_CSS/How_CSS_works)
	* [CSS syntax](https://developer.mozilla.org/en-US/docs/Learn/CSS/Introduction_to_CSS/Syntax)
	* [Selectors](https://developer.mozilla.org/en-US/docs/Learn/CSS/Introduction_to_CSS/Selectors)




