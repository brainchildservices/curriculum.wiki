## Slide 1

# What is razor page and how it works with get and post

`Razor Pages` is a newer, simplified web application programming model. Each Razor Pages file found under the Pages directory equates to an endpoint. In a Razor Page we can use HTML and with the help of `@` Symbol we can use C# as well. Example:-

![image](https://user-images.githubusercontent.com/67912894/125931124-2abf2ee2-a8b4-41e9-96d8-2fbf7d2e4ed4.png)

Above images shows the basic View of a Razor Page

## Slide 2

## To create a Razor Page in VS Code 

* You can Copy Paste and Rename an existing Razor Pages
* Right Click on the Pages Folder and add New file, make sure the file extension is .cshtml

A Razor Page Contains a Code behind file, if you create a Razor Page Named `Test.cshtml` it should contain a file named `Test.cshtml.cs`

Once you created both the files it should look like

Razor Page:-

![image](https://user-images.githubusercontent.com/67912894/125931335-341b2559-f724-4a06-aee2-ea9ed47069c9.png)

## Slide 3

Code Behind:-

![image](https://user-images.githubusercontent.com/67912894/125931368-27efbe52-2ede-4ee6-aa13-9917615e8ad4.png)

in code behind page we must include the Page Model Property otherwise you’ll not be able to create a connection between code behind and Razor Page.

## Slide 4

By convention, the PageModel class file has the same name as the Razor Page file with .cs appended. For example, the previous Razor Page is Pages/Index2.cshtml. The file containing the PageModel class is named Pages/Index2.cshtml.cs. 

## Slide 5

Handler methods in Razor Pages are also based on naming conventions. The basic methods work by matching HTTP verbs used for the request to the name of the method, and they are prefixed with "On": `OnGet()`, `OnPost()`, `OnPut()` etc. They also have asynchronous equivalents: `OnPostAsync()`, `OnGetAsync()` etc. The following example illustrates basic usage in a single Razor pages file:Handler method for 

## Slide 6

Sample WebApp:-

![image](https://user-images.githubusercontent.com/67912894/125932588-96de84b2-2b15-4fdc-a710-66d7c225d650.png)
_Code behind – Area.cshtml.cs_

## Slide 7

![image](https://user-images.githubusercontent.com/67912894/125932665-c6e71137-84c9-4797-9d3f-7201512b5863.png)
_Razor Page– Area.cshtml_

## Slide 8

`OnGet` is called on a Razor Page to initialize the state for the page.

When the page is first navigated to, the required page as per the URL given by the user, content is displayed because the HTTP GET verb was used for the request, firing the `OnGet()` handler.

So in our case when we navigate to https://localhost:5001/Area

We can see a page like this,

![image](https://user-images.githubusercontent.com/67912894/125933452-76d3abe6-eff2-40d6-a9d0-832cd03d610e.png)

You can see in the Developer toolbar, network tab the get method initiated

## Slide 9

OnPost()

This Handler method handles the POST call when the Submit Button is clicked and the Form is submitted.

The Handler method for POST operation accepts the values sent from the Razor Page through Model class object received as parameter.

![image](https://user-images.githubusercontent.com/67912894/125933555-bbcef161-3e34-480d-b3b7-277611dc8ebd.png)

## SLide 10

In the above image you can see the Post method is accessed, 

![image](https://user-images.githubusercontent.com/67912894/125933669-b574a473-0d28-4003-868f-a3250ba5e28c.png)

As you can see, the form is submitted and the values sent from Razor page through Model class object received as parameter.

