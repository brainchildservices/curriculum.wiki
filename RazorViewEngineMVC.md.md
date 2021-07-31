## **SLIDE-1**

RAZOR VIEW ENGINE

## **SLIDE-2**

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

## **SLIDE-3**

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

## **SLIDE-3(DOWNWARDS)**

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
 
## **SLIDE-3**

# Razor View Engine In ASP.NET MVC - with Example

**Razor View engine is a markup syntax which helps us to write HTML and server-side code in web pages using C# or VB.NET**. _It is server-side markup language_ however it is not at all a programming language.

Razor is a templating engine and ASP.NET MVC has implemented a view engine which allows us to use Razor inside of an MVC application to produce HTML. However, Razor does not have any ties with ASP.NET MVC.

Now, Razor Syntax is compact which minimizes the characters to be used, however it is also easy to learn.

Some of Razor Syntax Rules for C# are given below.

* It must be always enclosed in @{ ... }
* Semicolon “;” must be used to ending statements
* Files have .cshtml extension.
* Variables are declared with var keyword
* Inline expressions (variables and functions) start with @
* C# code is case sensitive

## **SLIDE-4**

Now, let’s see how to write Razor code:

## Variables

     // Using the var keyword:  
     var greeting = "Welcome to Razor";  
     var counter = 200;  
     var day = DateTime.Today;  
  
     // Using data types:  
     string greeting = "Welcome to Razor ";  
     int counter = 200;  
     DateTime day = DateTime.Today;  

Now, in the above example, we have declared variables using var keyword as well as by their types i.e. string, int, DateTime. You can go for any of them. However, it uses int, float, decimal, bool and string data types.

## **SLIDE-5**

## Conditions

### If statement

It starts with code block and its condition is written in parenthesis. And the code which needs to be executed once condition gets satisfied is written inside braces.

Let’s understand with the below example.

     @{var price=60;}  
     <html>  
        <body>  
           @if (price>50)  
            {  
               <p>The price is  greater than 50.</p>  
            }  
        </body>  
     </html>  

In the above example, we have declared var price has a value of 60 and we are using if statement which is validating price. If the price is greater than 50 then the code written in side braces gets executed.

## **SLIDE-5(DOWNWARDS)**

### If – Else statement

It starts with code block and its condition is written in parenthesis. And code which needs to be executed once the condition gets satisfied is written inside braces and if it does not gets satisfied then code written inside else block gets executed.

Let’s understand with the below example.

     @{var price=60;}  
     <html>  
     <body>  
     @if (price>50)  
         {  
         <p>The price is  greater than 50.</p>  
      }  
  
     else  
       {  
       <p>The price is less than 50.</p>  
       }   
  
     </body>  
     </html>  

In the above example, we have declared var price having a value of 60 and we are using if statement which is validating price. If the price is greater than 50 then the code written inside braces gets executed else the price is less than 50 and it will get executed.

## **SLIDE-5(DOWNWARDS)**

### Switch statement

It is used to check multiple individual conditions.

     @ {  
         var month = DateTime.Now.Year.ToString();  
         var message = "";  
     }   
     <html>  
       <body>   
       @ {  
             switch (month)   
             {  
                 case "January":  
                     message = "Startingof Year.";  
                     break;  
                 case "June":  
                     message = "Middle of Year";  
                     break;  
                 case "December":  
                     message = "End of Year";  
                     break;  
             }  
             @message;   
       </body>   
     </html>  

## **SLIDE-6**

## Loops

Loops are used for executing the  same statement multiple times.

### For Loops

If you know how many times you want to run the loop, you can use a For loop.

     <html>  
        <body>  
           @for(var i = 0; i < 10; i++)  
            {<p>No @i</p>}  
        </body>  
     </html>  

## **SLIDE-6(DOWNWARDS)**

### For Each Loops

Foreach loop is used when you are working with collections or an array.

     <html>  
     <body>  
         <ul> @foreach (var x in Request.ServerVariables) {  
             <li>@x</li>} </ul>  
     </body>  
     </html> 

## **SLIDE-7**

## Model

If you want to use model in, then you must declare the model in the view;  for this you must use @model shown as below.

`@model modelname `

Let's understand in the below example.

     @model Employee  
     <h2>Employee Detail:</h2>  
     <ul>  
         <li>Student Id: @Model.EmployeeId</li>  
         <li>Student Name: @Model. EmployeeName</li>  
         <li>Age: @Model.Age</li>  
     </ul>  

Now, in the above example, we have used Employee model which is created in the Model folder by declaring @model Employee.

And by using `@Model`, we are using its properties.

Ref:- https://www.c-sharpcorner.com/article/learn-about-razor-view-engine/
