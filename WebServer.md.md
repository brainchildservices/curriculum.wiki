# **SLIDE-1**

# What is a web server?

# **SLIDE-2**

The term web server can refer to hardware or software, or both of them working together.

* On the hardware side, a web server is a computer that stores web server software and a website's component files. (for example, HTML documents, images, CSS stylesheets, and JavaScript files) A web server connects to the Internet and supports physical data interchange with other devices connected to the web.
* On the software side, a web server includes several parts that control how web users access hosted files. At a minimum, this is an HTTP server. An HTTP server is software that understands URLs (web addresses) and HTTP (the protocol your browser uses to view webpages). An HTTP server can be accessed through the domain names of the websites it stores, and it delivers the content of these hosted websites to the end user's device.

At the most basic level, whenever a browser needs a file that is hosted on a web server, the browser requests the file via HTTP. When the request reaches the correct (hardware) web server, the (software) HTTP server accepts the request, finds the requested document, and sends it back to the browser, also through HTTP. (If the server doesn't find the requested document, it returns a 404 response instead.)

![image](https://user-images.githubusercontent.com/67912894/120762788-37cbb380-c534-11eb-838d-f480377aee63.png)

# **SLIDE-2(DOWNWARDS)**

To publish a website, you need either a static or a dynamic web server.

A static web server, or stack, consists of a computer (hardware) with an HTTP server (software). We call it "static" because the server sends its hosted files as-is to your browser.

A dynamic web server consists of a static web server plus extra software, most commonly an application server and a database. We call it "dynamic" because the application server updates the hosted files before sending content to your browser via the HTTP server.

For example, to produce the final webpages you see in the browser, the application server might fill an HTML template with content from a database. Sites like MDN or Wikipedia have thousands of webpages. Typically, these kinds of sites are composed of only a few HTML templates and a giant database, rather than thousands of static HTML documents. This setup makes it easier to maintain and deliver the content.

# **SLIDE-3**

### Hosting files

First, a web server has to store the website's files, namely all HTML documents and their related assets, including images, CSS stylesheets, JavaScript files, fonts, and video.

Technically, you could host all those files on your own computer, but it's far more convenient to store files all on a dedicated web server because:

* A dedicated web server is typically more available. (up and running)
* Excluding downtime and systems troubles, a dedicated web server is always connected to the Internet.
* A dedicated web server can have the same IP address all the time. This is known as a dedicated IP address. (not all ISPs provide a fixed IP address for home lines)
* A dedicated web server is typically maintained by a third-party.

For all these reasons, finding a good hosting provider is a key part of building your website. Examine the various services companies offer. Choose one that fits your needs and budget. (Services range from free to thousands of dollars per month.).

Once you have web hosting service, you must upload your files to your web server.

# **SLIDE-4**

### Communicating through HTTP

Second, a web server provides support for HTTP (Hypertext Transfer Protocol). As its name implies, HTTP specifies how to transfer hypertext (linked web documents) between two computers.

A Protocol is a set of rules for communication between two computers. HTTP is a textual, stateless protocol.

 * Textual

   All commands are plain-text and human-readable.

 * Stateless

   Neither the server nor the client remember previous communications. For example, relying on HTTP alone, a server can't remember a password you typed 
   or remember your progress on an incomplete transaction. You need an application server for tasks like that. (We'll cover that sort of technology in 
   other articles.)

# **SLIDE-4(DOWNWARDS)**

just be aware of these things:

* Only clients can make HTTP requests, and then only to servers. Servers can only respond to a client's HTTP request.When requesting a file via HTTP, clients must provide the file's URL.
* The web server must answer every HTTP request, at least with an error message.

On a web server, the HTTP server is responsible for processing and answering incoming requests.

![image](https://user-images.githubusercontent.com/67912894/120764684-09e76e80-c536-11eb-9bad-3b7866978ffc.png)

# **SLIDE-5**

## Static vs. dynamic content

Roughly speaking, a server can serve either static or dynamic content. Remember that the term static means "served as-is". Static websites are the easiest to set up, so we suggest you make your first site a static site.

The term dynamic means that the server processes the content or even generates it on the fly from a database. This approach provides more flexibility, but the technical stack is more complex, making it dramatically more challenging to build a website.

There are so many application server technologies that it's difficult to suggest a particular one. Some application servers cater to specific website categories like blogs, wikis, or eCommerce; others are more generic. If you're building a dynamic website, take the time to choose technology that fits your needs. Unless you want to learn web server programming (which is an exciting area in itself!), you don't need to create your own application server. That's just reinventing the wheel.

* REF LINK:
   * https://developer.mozilla.org/en-US/docs/Learn/Common_questions/What_is_a_web_server
