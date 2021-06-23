- Recheck on ASP.NET MVC Controller

   - [ASP.NET MVC ARCHITECTURE](https://github.com/brainchildservices/curriculum/wiki/MVCArchitecture.md)

- Controller: Controller interacts among Models and Views.

   - Now let's add a controller to your project.

![image](https://user-images.githubusercontent.com/29180114/122749309-d08b5e80-d2aa-11eb-933b-711aeb71e328.png)

   - Use the following procedure to add a Controller to your project:

![image](https://user-images.githubusercontent.com/29180114/122749468-04668400-d2ab-11eb-9a2a-7ea0f1b204a3.png)
 
   - In the Solution Explorer, right-click on the "Controllers" folder.

![image](https://user-images.githubusercontent.com/29180114/122751159-06c9dd80-d2ad-11eb-8c02-367f3bc3841e.png)

   - Select the "Add" menu item and click on the "Controllers" menu item.

![image](https://user-images.githubusercontent.com/29180114/122751414-5a3c2b80-d2ad-11eb-8f3f-046867a0af67.png)

- https://docs.microsoft.com/en-us/aspnet/core/tutorials/first-mvc-app/adding-controller?view=aspnetcore-5.0&tabs=visual-studio


# How to create new Controller Using VS Code.

Go to the Explorer window in VS Code. Right Click the Controllers folder and point to New File, followed by clicking the New File.

![image](https://user-images.githubusercontent.com/67912894/123051390-5e885600-d41f-11eb-9cfe-1a7a2126f547.png)

Now, you can type in controller name as `HelloWorldController.cs` and press the Enter button.

![image](https://user-images.githubusercontent.com/67912894/123051716-adce8680-d41f-11eb-92fa-84ca7ed7bb03.png)

Copy and paste the below code into `HelloWorldController.cs`

     using Microsoft.AspNetCore.Mvc;  
  
     namespace SampleMVCApps.Controllers  
     {  
         public class HelloWorldController:Controller  
         {  
             public IActionResult Index()  
             {     
                 ViewData["Message"]="Hello, This is my view";  
                 return View();  
             }  
  
             public IActionResult Welcome()  
             {  
                 ViewData["Message"]="Hello, Welcome to HelloWorld Application";  
                 return View();  
             }  
         }  
     }  


Ref:- https://www.c-sharpcorner.com/article/getting-started-with-asp-net-core-mvc-apps-using-vs-code/