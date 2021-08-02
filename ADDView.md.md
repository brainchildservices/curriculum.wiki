## Slide 1

# Add A View

Then following is the folder and file structure of the Views

![image](https://user-images.githubusercontent.com/67912894/122872340-f4ec4700-d34d-11eb-9955-30331810bcc0.png)

## Slide 2

Right-click on the Views folder and then select Add => View option which will open the Add View window as shown in the below image. Here, you need to select the Razor View item and then click on the Add button.

![image](https://user-images.githubusercontent.com/67912894/122873094-fa965c80-d34e-11eb-8b80-dd95d4c5f036.png)

## Slide 3

Once you click on the Add button, then it will open the Add Razor View window. Here, you need to give the View name as Index, Select the Empty (without model) template, uncheck the create a partial view and use a layout page checkbox and then click on the Add button as shown in the below image.

![image](https://user-images.githubusercontent.com/67912894/122873504-77293b00-d34f-11eb-8468-8d6878b93a1c.png)

## Slide 4

Once you click on the Add button then it should create the Index.cshtml view within the Home folder as shown in the below image.

![image](https://user-images.githubusercontent.com/67912894/122873625-9de77180-d34f-11eb-8c48-231cdda941f6.png)

## Slide 5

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

## Slide 6

With the above changes in place, now run the application and you should get the output as expected as shown in the below image.

![image](https://user-images.githubusercontent.com/67912894/122873996-19492300-d350-11eb-884c-476b6d40d825.png)

## Slide 7

Ref:- https://dotnettutorials.net/lesson/views-asp-net-core-mvc/

## Slide 8

## Creating a View in VS Code 

Go to the Explorer window in VS Code. Right Click the Views folder and point to New Folder, followed by clicking the New Folder. Then, add the new folder named HelloWorld.

![image](https://user-images.githubusercontent.com/67912894/123052213-36e5bd80-d420-11eb-8aa8-b0015cfff194.png)

## Slide 9

Right-click the HelloWorld folder and point to New File, followed by clicking the New File.

![image](https://user-images.githubusercontent.com/67912894/123052326-541a8c00-d420-11eb-9991-8b129f07a6ce.png)

## Slide 10

Now, you can type in View name as `Index.cshtml` and press the Enter button.

![image](https://user-images.githubusercontent.com/67912894/123052383-65fc2f00-d420-11eb-8abc-1604f6c6883f.png)

## Slide 11

Copy and paste the below code into _Views/HelloWorld/Index.cshtml_.

     @{  
         ViewData["Title"]="Index";  
     }  
  
     <h2>Index</h2>  
     <hr>  
  
     <p>@ViewData["Welcome"]</p>  

Similarly, you can create a welcome view. Copy and paste the below code into _Views/HelloWorld/Welcome.cshtml_.

     @{  
         ViewData["Title"]="Welcome";  
     }  
  
     <h2>Welcome</h2>  
     <hr>  
  
     <p>@ViewData["HelloWorld"]</p> 

Ref:- https://www.c-sharpcorner.com/article/getting-started-with-asp-net-core-mvc-apps-using-vs-code/