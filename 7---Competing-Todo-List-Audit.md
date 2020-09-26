Audit was performed by using Edge browser Version 85.0.564.51 (Official build) (64-bit) <br>
It has been done by using Developer Tools (Lighthouse).<br>
System - Windows 10 Home Version 2004 (2020).<br>

***
Competing todo List (TodoListMe) is hosted on the link below;<br>
[http://todolistme.net/](http://todolistme.net/)

![TodoListMe Screenshot](http://noblewomenfoundation.org/bello/images/todolistme1.jpg)

## Loading Times
* PAGE LOADING TIME - 2.23s
* DOM CONTENT LOADED TIME - 4.67s
* NUMBER OF REQUESTS SENT - 186
* AMOUNT OF DATA TRANSFERRED - 193 KB

![TodoListMe Network Score](http://noblewomenfoundation.org/bello/images/todolistme3.jpg)

## Memory Used
* TOTAL AMOUNT OF MEMORY USED - 4.7 MB

![TodoListMe Memory Used](http://noblewomenfoundation.org/bello/images/todolistme4.jpg)

## User Actions Performance Tests
* Adding a new task to the list

![TodoListMe Add Task Performance](http://noblewomenfoundation.org/bello/images/todolistme5addnewitem.jpg)

* Removing a Task from the list

![TodoListMe Remove Task Performance](http://noblewomenfoundation.org/bello/images/todolistme6removeitem.jpg)

* Mark Task as Completed

![TodoListMe Mark Task Performance](http://noblewomenfoundation.org/bello/images/todolistme7markcompleted.jpg)

## Audit Results
* PERFORMANCE - 53 of 100
* ACCESSIBILITY - 59 of 100
* BEST PRACTICES - 69 of 100
* SEO - 64 of 100

![TodoListMe Audit Score](http://noblewomenfoundation.org/bello/images/todolistme8score.jpg)

## Suggested Improvements
* Background and foreground colors do not have a sufficient contrast ratio. Low-contrast text is difficult or impossible for many users to read.
* [id] attributes on the page are not unique. Failing Elements - span#later_number.
* <frame> or <iframe> elements do not have a title. Screen reader users rely on frame titles to describe the contents of frames.
* Image elements do not have [alt] attributes. Informative elements should aim for short, descriptive alternate text.
* Form elements do not have associated labels. Labels ensure that form controls are announced properly by assistive technologies, like screen readers. Failing Elements - input#newtodo.newtodonormal and other 7 inputs.
* <html> element does not have a [lang] attribute. If a page doesn't specify a lang attribute, a screen reader assumes that the page is in the default language that the user chose when setting up the screen reader. If the page isn't actually in the default language, then the screen reader might not announce the page's text correctly.
* Does not use HTTPS. All sites should be protected with HTTPS, even ones that don't handle sensitive data. HTTPS prevents intruders from tampering with or passively listening in on the communications between your app and your users.
* Uses document.write(). For users on slow connections, external scripts dynamically injected via document.write() can delay page load by tens of seconds.
* Includes front-end JavaScript libraries with known security vulnerabilities. Some third-party scripts may contain known security vulnerabilities that are easily identified and exploited by attackers. Library Version - jQuery@2.2.4 / Vulnerability Count - 4.
* Does not have a <meta name="viewport"> tag with width or initial-scale. Add a viewport meta tag to optimize your app for mobile screens.
* Document doesn't use legible font sizes. Font sizes less than 12px are too small to be legible and require mobile visitors to “pinch to zoom” in order to read.
* Tap targets are not sized appropriately. Tap targets are too small because there's no viewport meta tag optimized for mobile screens. Interactive elements like buttons and links should be large enough (48x48px) and have enough space around them to be easy enough to tap without overlapping onto other elements.
* Some of advertisements content is loaded as images. It takes a lot of time.
* Too many inline styles has been found in the code. They should be moved into an external css file.