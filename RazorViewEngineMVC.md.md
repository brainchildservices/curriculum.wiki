- WHAT IS RAZOR VIEW ENGINE:
   - Razor View engine is a markup syntax which helps us to write HTML and server-side code in web pages using C# or VB.NET. 
   - It is server-side markup language however it is not at all a programming language.
   - Razor is a templating engine and ASP.NET MVC has implemented a view engine which allows us to use Razor inside of an MVC application to produce HTML. 
   - However, Razor does not have any ties with ASP.NET MVC.
   - some of Razor Syntax Rules for C# are given below.
       - It must be always enclosed in @{ ... }
       - Semicolon “;” must be used to ending statements
       - Files have .cshtml extension.
       - Variables are declared with var keyword
       - Inline expressions (variables and functions) start with @
       - C# code is case sensitive

- EXAMPLES ON HOW TO WRITE RAZOR CODE
   - Model
       - If you want to use model in, then you must declare the model in the view;  for this you must use @model shown as below.

                            @model modelname

       - Let's understand in the below example.

                            @model Employee  
                            <h2>Employee Detail:</h2>  
                            <ul>  
                                <li>Student Id: @Model.EmployeeId</li>  
                                <li>Student Name: @Model. EmployeeName</li>  
                                <li>Age: @Model.Age</li>  
                            </ul>

       - Now, in the above example, we have used Employee model which is created in the Model folder by declaring @model Employee.

       - And by using @Model, we are using its properties.
   - For more examples 
       - [click](https://www.c-sharpcorner.com/article/learn-about-razor-view-engine/)
- SYNTAX OF RAZOR VIEW ENGINE:
   - Generally, in razor view engine code blocks are enclosed in "@{ ... }". 
   - Here “@” is a character that tells the beginning of Razor syntax. 
   - This code can be a single expression or an entire code block. 
   - Following syntax represents a razor view engine declaration in asp.net mvc.

                            @{
                            
                            //Razor block

                            }

- REF Link:
   - https://www.tutlane.com/tutorial/aspnet-mvc/what-is-razor-view-engine-in-asp-net-mvc
   - 
 
