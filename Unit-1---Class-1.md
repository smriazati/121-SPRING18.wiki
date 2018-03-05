Today we dive right in to lay down some of the core, required technical foundations. Stay the course! Understanding these core concepts will make coding more creative and fun. I'll try to keep things interesting. If computer stuff is new to you, avoid the temptation to feel overwhelmed today. You'll find that most of these concepts are very intuitive, and with a little practice, you'll be speaking the language of code in no time at all.


## Lecture: How does the internet work?

In order to make our own personal websites, we need to buy an address online (a domain name) and some server space to hold our website files. Let’s unpack what that means:

[Video lecture: How does the internet work?](https://youtu.be/c4RZUkRVbVA)

[Slides: How does the internet work?](https://docs.google.com/presentation/d/1da0eUi7AmWewQZqsiptDO29KaDR8FiKIRxBgVDVr398/edit?usp=sharing)

Review the slides above for an introduction to web concepts and terminology.


## Activity: Purchase domain and hosting from Godaddy

**HEY YOU. STOP RIGHT THERE.** Are you good at following directions? I just want to pause and make sure, because it's important that you follow these exact, specific instructions carefully. The order of operations here is important. Doing so will save you from wasting both time (contact support later to correct your mistakes), and $$$ (these instructions show you the best deal). 


First, watch this [video demo: How to set up the correct shopping cart using Godaddy](https://www.youtube.com/watch?v=PIEIOGbjJ0Q&feature=youtu.be)

After watching the video, you should follow its instructions to purchase your domain and hosting. As a text reference, here are the specific instructions for each step of the purchasing process: 

1. Go to [godaddy.com](http://www.godaddy.com)
2. At top menu, click Hosting > Web hosting
3. Choose Economy Hosting
4. Choose 12 months
5. Remove site backup + restore option
6. Pick your free domain name
7. Change all cart options back to 12 months
8. Add "Private registration" to your purchase. This will protect your address and phone number from appearing in public databases.
9. Use this coupon code: **cjcrmn1hos**
10. **Your shopping cart total should be $20.17.** If it’s not, you have not followed the instructions carefully. Review the instructions again, and refer back to the video demo to determine your error.
11. If you have see the right total, then make your purchase.
12. Check your email for confirmations, and follow instructions there to set up your hosting account and connect it to the domain you just purchased.
13. After completing the Godaddy set up, check that everything works properly. In your browser, navigate to the domain name you purchased. You should see a placeholder "Coming Soon" landing page if you did everything correctly. 
14. If you see the placeholder site, congratulations to you! You are now the proud renter of some prime online real estate, and it's yours to do pretty much whatever you want with it. Let's build something! 

## Activity: Using the File Manager to publish our Hello World

So far, we have accomplished two big things. 

1. We now understand more about how content moves around on the internet.
2. We are proud owners of a domain name and hosting space. 

It's time to publish some content of our own. When you publish something online for the first time, developers call this a "[Hello world](https://en.wikipedia.org/wiki/%22Hello,_World!%22_program)." 

![hello world](https://emojipedia-us.s3.amazonaws.com/thumbs/160/facebook/65/waving-hand-sign_1f44b.png)

### Make a local site
1. Open Text Edit (Mac) or Notepad (PC), and create a new file. Or, if you run into issues, see the Troubleshooting Guide note at the bottom of this section.
2. If you are in Text Edit, convert your document to Plain Text. In the menu, go to Format > Make Plain Text. Inside your document, write the following:

		<h1>Hello world!</h1>

3. Save the file to your desktop. Name it **index.html**. TextEdit will warn you about the file name, and pick "Choose .html". 
4. Open up the Chrome browser. If you don't have Chrome, use whatever browser you have for now, and download Chrome before next class.
5. Go to File > Open. Find the the index.html file you just created, select it, and click Open.
6. Voila! This is the **local** version of your first website. Our next step is to publish our local file online. We do this by uploading the index.html file to our server space using Godaddy's File Manager.

### Publish local site online using the Godaddy File Manager

[How to use Godaddy File Manager](https://docs.google.com/presentation/d/1lIUN8R-Ib3sO588mgmlyueTpEfAcQqJuBO-xg6_fEEs/edit?usp=sharing)

Review the slides for an introduction to the File Manager.

For the Hello World exercise, follow the instructions on slides 1 - 13 in order to publish your index.html online. 

Test that your site is working by navigating to the domain you purchased in a browser. When you're done, on Sakai > Resources, open the Class Site URLs document and paste your URL next to your name.

#### Troubleshooting guide

**Note:** Are you seeing a site that says "Coming Soon" with a green arrow, instead of the Hello World site that you built? Refer to **Slide 6** of the File Manager presentation. 

**Note:** If you are using TextEdit on a Mac, you might end up with an online version of your site that looks like this:

![text edit bug](https://github.com/smriazati/121-SPRING18/blob/master/images/text%20edit%20bug.png?raw=true)

Instead of this:

![correct HW](https://github.com/smriazati/121-SPRING18/blob/master/images/helloworld.png?raw=true)

This is little bug from TextEdit trying to make a valid HTML file for you. For the purposes of this exercise, there are two ways to fix: 

1. Use Atom instead of Text Edit to author your index.html file. See instructions in the Homework section below for instructions for working with Atom. 
2. Or, re-create your index.html file in Text Edit in Plain Text mode (Convert it by going to Format > Make Plain Text), then save it as a .txt file to your desktop. Find the file on your desktop, and manually change the extension from .txt to .html. 



## Review: Difference between local & online

What is a local site? This is the site that you are primarily working on while you are coding, or "in development", and it only exists on your computer's hard drive. This means the files for your site exist *only* on your computer, and they are not yet online for the whole WWW to see.

<img src="https://github.com/smriazati/121-SPRING18/blob/master/images/local.png?raw=true" />

When you're coding, keep an eye on the URL bar in your browser:

* If the URL starts out with something like "C:/..." of "file:///", this means that this is the **local** version of your site. Most of the time, you will be in local development, working on your code files on your own computer. 
* If it starts with "http://" or "https://", you are looking at the online version of the site. This is the site that I will see when I grade your work! 

**More on what local means:** Only you can see your local files, because they only live on your personal hard drive. You need to put *every* file you create for a website on to your server space, and in this class, we will use File Manager to upload files to our servers. 

Here are a few key things to remember about the difference between local and online sites: 

* **You need to upload your web files to your hosting using File Manager in order for me to see your assignments and grade them**
* Each time you make a change to your local file, you need to *upload it again* in order to see it online through the WWW. This means that while you are actively coding your projects ("in development"), you will frequently be replacing outdated versions of your files using File Manager. 
* This process will be much less confusing if you keep your files organized by version will help you avoid costly mistakes.

> If you don't see your changes, try using the keyboard shortcut **command + shift + r** (control + shift + r on PC) to "hard reload" the page.

## Summary

* Understand how internet works
* The difference between local and online
* Purchase domain and hosting
* Publish our first **Hello world** using the File Manager

## Homework

Confirm domain purchase

* Add your domain name to the Class Site URLs document (See Sakai > Resources). I should be able to click through these links and see a "Hello World" from each of you!

Install software

* We are not actually going to use Text Edit / Notepad to build websites like we did in class today. We will use a code editor (also called Integrated Development Environment or IDE) called Atom. Install [Atom](atom.io) on your computer.
* Get acquainted with the interface of a Code Editor. Watch the [introduction to Atom video](https://www.youtube.com/watch?v=8DBkNZrDBpE&feature=youtu.be).
* Make sure you have Chrome installed on your computer, and that you have used Chrome to log in to your Godaddy File Manager at least one time before class. Going forward, you should use only Chrome for this class, and make sure you have all of your account passwords handy. 

Get started with HTML

* Complete the [HTML Basics lesson from CodeAcademy](https://www.codecademy.com/courses/web-beginner-en-HZA3b/0/1?curriculum_id=50579fb998b470000202dc8b). Complete all sections in the HTML Basics section, from 1. Why Learn HTML through 13. Images and Links. You can create an account to save your progress, or you can do them in one batch as a guest.
* Finish these articles: "[Getting started with HTML
](https://developer.mozilla.org/en-US/docs/Learn/HTML/Introduction_to_HTML/Getting_started)" & "[HTML text fundamentals
](https://developer.mozilla.org/en-US/docs/Learn/HTML/Introduction_to_HTML/HTML_text_fundamentals)"
* If interactive lessons aren't clicking for you, check out the [HTML introduction on W3 schools](https://www.w3schools.com/html/default.asp).


Add more meaningful content to your Hello World site

* Practice using Atom. Use Atom to open the index.html file we made in class. From the Code Academy tutorials, you should know that our HTML template is not valid or complete. Update the index.html file to be a valid HTML site. Add some of the new tags you learned from the tutorials below. Practice uploading this index.html file into you hosting server using the File Manager. 





