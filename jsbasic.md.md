## Slide 1

# Javascript

**JavaScript** is a very powerful client-side scripting language. JavaScript is used mainly for enhancing the interaction of a user with the webpage. In other words, you can make your webpage more lively and interactive, with the help of JavaScript. JavaScript is also being used widely in game development and Mobile application development.

![image](https://user-images.githubusercontent.com/67912894/118647184-b15a6680-b7fe-11eb-8079-73f4c0ead5ba.png)

## Slide 2

JavaScript was developed by **Brendan Eich** in **1995**, which appeared in Netscape, a popular browser of that time.

The language was initially called **LiveScript** and was later renamed JavaScript. There are many programmers who think that JavaScript and Java are the same. In fact, _**JavaScript and Java are very much unrelated**_. Java is a very complex programming language whereas JavaScript is only a scripting language. The syntax of JavaScript is mostly influenced by the programming language C.

![image](https://user-images.githubusercontent.com/67912894/118647530-101fe000-b7ff-11eb-8f91-d94d21de7118.png)

## Slide 3

## A high-level definition

JavaScript is a scripting or programming language that allows you to implement complex features on web pages — every time a web page does more than just sit there and display static information for you to look at — displaying timely content updates, interactive maps, animated 2D/3D graphics, scrolling video jukeboxes, etc. — you can bet that JavaScript is probably involved. It is the third layer of the layer cake of standard web technologies, two of which (HTML and CSS) we have covered in much more detail in other parts of the Learning Area.

![image](https://user-images.githubusercontent.com/67912894/123746684-98e66d00-d8cf-11eb-9760-f5ae2f311a20.png)

## Slide 4

* HTML is the markup language that we use to structure and give meaning to our web content, for example defining paragraphs, headings, and data tables, or embedding images and videos in the page.
* CSS is a language of style rules that we use to apply styling to our HTML content, for example setting background colors and fonts, and laying out our content in multiple columns.
* JavaScript is a scripting language that enables you to create dynamically updating content, control multimedia, animate images, and pretty much everything else. (Okay, not everything, but it is amazing what you can achieve with a few lines of JavaScript code.)

## Slide 5

The three layers build on top of one another nicely. Let's take a simple text label as an example. We can mark it up using HTML to give it structure and purpose:

[JavaScript Example](https://jsfiddle.net/gn7vksod/2/)

Try clicking on this text label to see what happens!

JavaScript can do a lot more than that — let's explore what in more detail.

## Slide 6

## So what can it really do?

The core client-side JavaScript language consists of some common programming features that allow you to do things like:

* Store useful values inside variables. In the above example for instance, we ask for a new name to be entered then store that name in a variable called `name`.
* Operations on pieces of text (known as "strings" in programming). In the above example we take the string "Player 1: " and join it to the name variable to create the complete text label, e.g. ''Player 1: Chris".
* Running code in response to certain events occurring on a web page. We used a click event in our example above to detect when the button is clicked and then run the code that updates the text label.
* And much more!

What is even more exciting however is the functionality built on top of the client-side JavaScript language. So-called Application Programming Interfaces (APIs) provide you with extra superpowers to use in your JavaScript code.

## Slide 7

## What is JavaScript doing on your page?

Here we'll actually start looking at some code, and while doing so, explore what actually happens when you run some JavaScript in your page.

Let's briefly recap the story of what happens when you load a web page in a browser . When you load a web page in your browser, you are running your code (the HTML, CSS, and JavaScript) inside an execution environment (the browser tab). This is like a factory that takes in raw materials (the code) and outputs a product (the web page).

![image](https://user-images.githubusercontent.com/67912894/123747677-d7c8f280-d8d0-11eb-8624-e41dd90650e4.png)

## Slide 7 DownWards

A very common use of JavaScript is to dynamically modify HTML and CSS to update a user interface, via the Document Object Model API (as mentioned above). Note that the code in your web documents is generally loaded and executed in the order it appears on the page. Errors may occur if JavaScript is loaded and run before the HTML and CSS that it is intended to modify. You will learn ways around this later in the article.

Ref:-https://developer.mozilla.org/en-US/docs/Learn/JavaScript/First_steps/What_is_JavaScript