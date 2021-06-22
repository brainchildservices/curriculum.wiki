# Add A View

Then following is the folder and file structure of the Views

![image](https://user-images.githubusercontent.com/67912894/122872340-f4ec4700-d34d-11eb-9955-30331810bcc0.png)

Right-click on the Views folder and then select Add => View option which will open the Add View window as shown in the below image. Here, you need to select the Razor View item and then click on the Add button.

![image](https://user-images.githubusercontent.com/67912894/122873094-fa965c80-d34e-11eb-8b80-dd95d4c5f036.png)

Once you click on the Add button, then it will open the Add Razor View window. Here, you need to give the View name as Index, Select the Empty (without model) template, uncheck the create a partial view and use a layout page checkbox and then click on the Add button as shown in the below image.

![image](https://user-images.githubusercontent.com/67912894/122873504-77293b00-d34f-11eb-8468-8d6878b93a1c.png)

Once you click on the Add button then it should create the Index.cshtml view within the Home folder as shown in the below image.

![image](https://user-images.githubusercontent.com/67912894/122873625-9de77180-d34f-11eb-8c48-231cdda941f6.png)

Now open Index.cshtml file and then copy and paste the following code in it.

     @{
         Layout = null;
     }
     <!DOCTYPE html>
     <html>
     <head>
         <meta name="viewport" content="width=device-width" />
         <title>Index</title>
     </head>
     <body>
         <h1>Index view belongs to Views/Home folder</h1>
     </body>
     </html>

With the above changes in place, now run the application and you should get the output as expected as shown in the below image.

![image](https://user-images.githubusercontent.com/67912894/122873996-19492300-d350-11eb-884c-476b6d40d825.png)

Ref:- https://dotnettutorials.net/lesson/views-asp-net-core-mvc/

## Creating a View in VS Code 

Right click on the `Views` folder then click on new file, as shown below.

![image](https://user-images.githubusercontent.com/67912894/122904486-05141e80-d36e-11eb-8cd8-88a5158bf4eb.png)

Then Enter the FileName  with .cshtml as the file format.

![image](https://user-images.githubusercontent.com/67912894/122905464-df3b4980-d36e-11eb-8b02-49c430a41159.png)

and the copy paste the below code

     @{
         ViewData["Title"] = "Home Page";
     }

     <div class="text-center">
         <h1 class="display-4">Welcome</h1>
         <p>Learn about <a href="https://docs.microsoft.com/aspnet/core">building Web apps with ASP.NET Core</a>.</p>
     </div>


