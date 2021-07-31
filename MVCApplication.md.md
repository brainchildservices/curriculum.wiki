### **SLIDE-1**

## CREATING ASP.NET MVC APPLICATION(**Using dotnet command line**)

  In this task, you will create a new ASP.NET MVC web project. The web project will be the starting point for your application, and the class library will hold your fluent model.

### Prerequisite:

Command Syntax:

   - Command Usage – dotnet new mvc:
       1. “dotnet new mvc”
       2. “dotnet new mvc –o DemoMVC”
       3. ![image](https://user-images.githubusercontent.com/29180114/122762585-19e3aa00-d2bb-11eb-9928-d367cd49ed8a.png)
   - Whole MVC project structure will be created in demo folder as shown in the below image,
   - To build the MVC project using CLI write the command dotnet build,

![image](https://user-images.githubusercontent.com/29180114/122763247-bd34bf00-d2bb-11eb-89d1-4856a76f0d1c.png)

   - To run the MVC project using CLI write the command 'dotnet run'.

![image](https://user-images.githubusercontent.com/29180114/122763381-e3f2f580-d2bb-11eb-83d8-1182a3e19b63.png)

   - Application will run on the browser as shown below with default port no: 5001

![image](https://user-images.githubusercontent.com/29180114/122764041-ab9fe700-d2bc-11eb-8c91-4626e9bb7cc3.png)

- [DOTNET COMMANDS FOR CREATING DEMOMVC]

{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{{

- CREATING ASP.NET MVC APPLICATION
   - In this task, you will create a new ASP.NET MVC web project. The web project will be the starting point for your application, and the class library will hold your fluent model.
- Prerequisite:
   - Command Syntax:
   - Command Usage – dotnet new mvc:
       1. “dotnet new mvc”
       2. “dotnet new mvc –o DemoMVC”

       ![image](https://user-images.githubusercontent.com/29180114/122765921-9b890700-d2be-11eb-9980-97bf2a7df239.png)
   - Code to follow

                                                 F:\project>dotnet new mvc -o DemoMVC
                                                 The template "ASP.NET Core Web App (Model-View-Controller)" was created successfully.
                                                 This template contains technologies from parties other than Microsoft, see https://aka.ms/aspnetcore/5.0-third-party-notices for details.
                                                 
                                                 Processing post-creation actions...
                                                 Running 'dotnet restore' on DemoMVC\DemoMVC.csproj...
                                                   Determining projects to restore...
                                                   Restored F:\project\DemoMVC\DemoMVC.csproj (in 127 ms).
                                                 Restore succeeded.
                                                 
                                                 
                                                 F:\project>cd DemoMVC
                                                 
                                                 F:\project\DemoMVC>dotnet build
                                                 Microsoft (R) Build Engine version 16.8.0+126527ff1 for .NET
                                                 Copyright (C) Microsoft Corporation. All rights reserved.
                                                 
                                                   Determining projects to restore...
                                                   All projects are up-to-date for restore.
                                                   DemoMVC -> F:\project\DemoMVC\bin\Debug\net5.0\DemoMVC.dll
                                                   DemoMVC -> F:\project\DemoMVC\bin\Debug\net5.0\DemoMVC.Views.dll
                                                 
                                                 Build succeeded.
                                                     0 Warning(s)
                                                     0 Error(s)
                                                 
                                                 Time Elapsed 00:00:15.80
                                                 
                                                 F:\project\DemoMVC>dotnet run
                                                 Building...
                                                 info: Microsoft.Hosting.Lifetime[0]
                                                       Now listening on: https://localhost:5001
                                                 info: Microsoft.Hosting.Lifetime[0]
                                                       Now listening on: http://localhost:5000
                                                 info: Microsoft.Hosting.Lifetime[0]
                                                       Application started. Press Ctrl+C to shut down.
                                                 info: Microsoft.Hosting.Lifetime[0]
                                                       Hosting environment: Development
                                                 info: Microsoft.Hosting.Lifetime[0]
                                                       Content root path: F:\project\DemoMVC

}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}}

