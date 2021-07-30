## **SLIDE-1**

# ASP.NET MVC - Filters

In ASP.NET MVC, controllers define action methods that usually have a one-to-one relationship with possible user interactions, but sometimes you want to perform logic either before an action method is called or after an action method runs.

To support this, ASP.NET MVC provides filters. `Filters` are custom classes that provide both a declarative and programmatic means to add pre-action and post-action behaviour to controller action methods.

## **SLIDE-2**

## Action Filters

An action filter is an attribute that you can apply to a controller action or an entire controller that modifies the way in which the action is executed. The ASP.NET MVC framework includes several action filters −

* OutputCache − Caches the output of a controller action for a specified amount of time.
* HandleError − Handles errors raised when a controller action is executed.
* Authorize − Enables you to restrict access to a particular user or role.

## Types of Filters

The ASP.NET MVC framework supports four different types of filters −

* Authorization Filters − Implements the `IAuthorizationFilter` attribute.
* Action Filters − Implements the `IActionFilter` attribute.
* Result Filters − Implements the `IResultFilter` attribute.
* Exception Filters − Implements the `IExceptionFilter` attribute.

Filters are executed in the order listed above. For example, authorization filters are always executed before action filters and exception filters are always executed after every other type of filter.

Authorization filters are used to implement authentication and authorization for controller actions. For example, the Authorize filter is an example of an Authorization filter.

## **SLIDE-3**

Let’s take a look at a simple example by creating a new ASP.Net MVC project.

**Step 1** − Open the Visual Studio and click File → New → Project menu option.

A new Project dialog opens.

![Screenshot 2021-06-19 at 5 16 13 PM](https://user-images.githubusercontent.com/67912894/122641338-3f897b80-d122-11eb-9d8c-cbed852ce163.png)

**Step 2** − From the left pane, select Templates → Visual C# → Web.

**Step 3** − In the middle pane, select ASP.NET Web Application.

## **SLIDE-3(DOWNWARDS)**

**Step 4** − Enter project name MVCFiltersDemo in the Name field and click ok to continue and you will see the following dialog which asks you to set the initial content for the ASP.NET project.

![Screenshot 2021-06-19 at 5 16 22 PM](https://user-images.githubusercontent.com/67912894/122641364-6f388380-d122-11eb-9e77-a4d0dbf1a0d6.png)

**Step 5** − To keep things simple, select the Empty option and check the MVC checkbox in the ‘Add folders and core references for’ section and click Ok.

It will create a basic MVC project with minimal predefined content.

## **SLIDE-3(DOWNWARDS)**

**Step 6** − To add a controller, right-click on the controller folder in the solution explorer and select Add → Controller.

It will display the Add Scaffold dialog.

![Screenshot 2021-06-19 at 5 16 31 PM](https://user-images.githubusercontent.com/67912894/122641371-85deda80-d122-11eb-8c60-7bc652c626b2.png)

**Step 7** − Select the MVC 5 Controller – Empty option and click ‘Add’ button.

The Add Controller dialog will appear.

![Screenshot 2021-06-19 at 5 16 41 PM](https://user-images.githubusercontent.com/67912894/122641380-9e4ef500-d122-11eb-9185-9a927f5907b3.png)

**Step 8** − Set the name to HomeController and click ‘Add’ button.

You will see a new C# file ‘HomeController.cs’ in the Controllers folder, which is open for editing in Visual Studio as well.

## **SLIDE-4**

## Apply Action Filter

An action filter can be applied to either an individual controller action or an entire controller. For example, an action filter `OutputCache` is applied to an action named Index() that returns the string. This filter causes the value returned by the action to be cached for 15 seconds.

To make this a working example, let’s modify the controller class by changing the action method called `Index` using the following code.

     using System;
     using System.Collections.Generic;
     using System.Linq;
     using System.Web;
     using System.Web.Mvc;

     namespace MVCFiltersDemo.Controllers {
        public class HomeController : Controller{
           // GET: Home
           [OutputCache(Duration = 15)]
		
           public string Index(){
              return "This is ASP.Net MVC Filters Tutorial";
           }
        }
     }

## **SLIDE-4(DOWNWARDS)**

When you run this application, you will see that the browser is displaying the result of the Index action method.

![Screenshot 2021-06-19 at 5 16 54 PM](https://user-images.githubusercontent.com/67912894/122641425-f4bc3380-d122-11eb-90ae-788490632a4e.png)

## **SLIDE-4(DOWNWARDS)**

Let’s add another action method, which will display the current time.

     namespace MVCFiltersDemo.Controllers{
        public class HomeController : Controller{
           // GET: Home
		
           [OutputCache(Duration = 15)]
           public string Index(){
              return "This is ASP.Net MVC Filters Tutorial";
           }
		
           [OutputCache(Duration = 20)]
           public string GetCurrentTime(){
              return DateTime.Now.ToString("T");
           }
        }
     }

## **SLIDE-4(DOWNWARDS)**

Request for the following URL, _**http://localhost:62833/Home/GetCurrentTime**_, and you will receive the following output.

![Screenshot 2021-06-19 at 5 24 05 PM](https://user-images.githubusercontent.com/67912894/122641463-38af3880-d123-11eb-85bd-be89f9060389.png)

If you refresh the browser, you will see the same time because the action is cached for 20 seconds. It will be updated when you refresh it after 20 seconds.

