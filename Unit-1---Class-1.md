---
layout: post
title:  "Class 1"
date:   2017-12-01 12:12:01 -0600
categories: unit1
---

Today we dive right in to lay down some of the core, required technical foundations. Stay the course! Understanding these core concepts will make coding more creative and fun. I'll try to keep things interesting. If computer stuff is new to you, avoid the temptation to feel overwhelmed today. You'll find that most of these concepts are very intuitive, and with a little practice, you'll be speaking the language of code in no time at all.


## Lecture: How does the internet work?

[How does the internet work?](https://docs.google.com/presentation/d/1da0eUi7AmWewQZqsiptDO29KaDR8FiKIRxBgVDVr398/edit?usp=sharing)

Review the slides above for an introduction to web concepts and terminology.

What's next? Now that we understand more about how content moves around on the interent, let's make some content of our own. The first time you publish something online, developers call this a "[Hello world](https://en.wikipedia.org/wiki/%22Hello,_World!%22_program)."

In order to make our own personal websites, we need to buy an address online (a domain name) and some server space to hold our website files.

## Activity: Purchase domain and hosting from Godaddy

**HEY YOU. STOP RIGHT THERE.** Are you good at following directions? I just want to pause and make sure, because it's important that you follow these specific instructions *carefully*. Doing so will save you from wasting both time (contact support later to correct your mistakes), and $$$ (these instructions show you the *best* deal). So, stop speed reading, and do this carefully.

Here's what we're going to do. First, we will add a web hosting product to the cart. This will enable us to claim a free domain name for 12 months. We will remove some added products, and add private registration to our purchase (it's worth it!). We will fix up our final cart and add in the latest coupon code, courtsey of [retailmenot.com](retailmenot.com). Voila! One year of hosting & domain for about $20.  

If text instructions aren't your thing, here is a [video demo](https://www.youtube.com/watch?v=PIEIOGbjJ0Q&feature=youtu.be) where I walk you through the instructions below.

1. Go to [godaddy.com](http://www.godaddy.com)
2. At top menu, click Hosting > Web hosting
3. Choose Economy Hosting
4. Choose 12 months
5. Remove site backup + restore option
6. Pick your free domain name
7. Change all cart options back to 12 months
8. Add "Private registration" to your purchase. This will protect your address and phone number from appearing in public databases.
9. Use this coupon code: **CODEHERE**.
10. Make your purchase.
11. Check your email for confirmations, and follow instructiosn there to set up your hosting account.
12. In your browser, navigate to the domain name you purchased. You should see a GoDaddy landing page if you did everything correctly!

Congrats! We have accomplished the first step. We are now the product holders of a one-year long lease on some prime online real estate. Let's build something on our new property.

## Activity: Using the File Manager to publish our Hello World

This activity will require you to write 1 line of HTML, and publish it to the web. Hello world! 

### Make a local site
1. Open Text Edit (Mac) or Notepad (PC).
2. Write the following:

		<h1>Hello world!</h1>
3. Save the file to your desktop. Name it **index.html**.
4. Open up Chrome browser.
5. Go to File > Open. Open the index.html file you just created.
6. Voila! This is the local version of your first website. More details on "Local" vs. "Online" sites below.


### Publish local site online using the GoDaddy File Manager

Use the File Manager to publish your Hello World index.html file to your new URL. [Follow the instructions here.](https://docs.google.com/presentation/d/1lIUN8R-Ib3sO588mgmlyueTpEfAcQqJuBO-xg6_fEEs/edit?usp=sharing)


## Review: Difference between local & online

What is a local site? This is the site that you are primarily working on in development, and it only exists on your computer's hard drive. This means the files for your site exist *only* on your computer, and they are not yet online for the whole WWW to see and view.

<img src="../../../../assets/images/local.png" />

When you're developing, check out the URL bar in your browser. It probably starts out with something like "C:/..." of "file:///" etc. This means that this is the **local** version of your site. This site is **not** online.


> **Local:** Primary way to develop a site, files exist only on developer's machine

> **Online:** Files have been uploaded to the server using File Manager or an FTP application

> **If the URL bar doesn't start with "http://", then you are working on the local site.**

This is important to understand! Only you can see your local files. You need to put *every* file you create for a website on to your server space. For that, we need to use the File Manager. [Remember how users use HTTP requests to servers in order to view the files that make up a website](https://docs.google.com/presentation/d/1da0eUi7AmWewQZqsiptDO29KaDR8FiKIRxBgVDVr398/edit?usp=sharing)? In order to publish our websites, we need to move the files that we made off of our computers onto our hosting account, using the File Manager application.

So, what?

* **You need to upload your web files to your hosting using File Manager in order for me to see your assignments and grade them**
* Each time you make a change to your local file, you need to *upload it again* in order to see it through yourname.com URL. This means that in development, you may replace a file several times.
* If you don't see your changes, try using the keyboard shortcut command + shift + r (control + shift + r on PC) to "hard reload" the page.
* This process will be much less confusing if you keep your files organized by version will help you avoid costly mistakes.


## Summary

* Understand how internet works
* The difference between local and online
* Purchase domain and hosting
* Publish our first **Hello world** using the File Manager

## Homework

Install software and confirm domain purchase:

* Add your domain name to the class site document (in Sakai > Resources). I should be able to click through these links and see a "Hello World" from each of you!
* We are not actually going to use Text Edit / Notepad to build websites like we did in class today. We will use a code editor (also called Integrated Development Environment or IDE) called Atom. Install [Atom](atom.io) on your computer.
* Get acquainted with the interface of a Code Editor. Watch the [introduction to Atom video](https://www.youtube.com/watch?v=8DBkNZrDBpE&feature=youtu.be).
* Practice using Atom. Use Atom to open the index.html file we made in class. Add some of the new tags you learned from the tutorials below. Practice uploading this index.html file into you hosting server using the File Manager.

Get started on HTML: 

* Do the HTML Basics lesson from CodeAcademy. Complete all sections in the HTML Basics section, from 1. Why Learn HTML through 13. Images and Links. You can create an account to save your progress, or you can do them in one batch as a guest.
* Read these articles: "[Getting started with HTML
](https://developer.mozilla.org/en-US/docs/Learn/HTML/Introduction_to_HTML/Getting_started)" & "[HTML text fundamentals
](https://developer.mozilla.org/en-US/docs/Learn/HTML/Introduction_to_HTML/HTML_text_fundamentals)"
* If interactive lessons aren't clicking for you, check out the [HTML introduction on W3 schools](https://www.w3schools.com/html/default.asp).




