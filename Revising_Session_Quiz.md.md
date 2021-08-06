1. The Startup class includes two public methods:

   Ans:  ConfigureServices and Configure. 

2. Startup class contained in ------- in the root folder of the project.

   Ans: Startup.cs

3. ---------------- method is used to configure services that are used by the application.

   Ans: ConfigureServices

4. ------------------method is used to define how the application will respond on each HTTP request i.e. we can control the ASP.net pipeline.

   Ans: Configure.

5. what is Multiple Startup?
  
   Ans: At runtime, the appropriate Startup class is selected when the app defines separate Startup classes for various environments.

        The class whose name matches the current environment is prioritized. For example, if the app includes both a Startup class and a 

        StartupDevelopment class and the app is running in the Development environment, then the StartupDevelopment class will be used.

6.---------- is used by ASP.NET Core to add defaults to the beginning of the pipeline without having to make the app author explicitly register the default middleware. 

Ans: IStartupFilter

7. ----------- allows a different component to call Use{Middleware} on behalf of the app author.

   Ans: IStartupFilter

8. To create a pipeline of Configure methods. ----------can set a middleware to run before or after middleware added by libraries.

   Ans: IStartupFilter.Configure 

9. --------- is software that's assembled into an app pipeline to handle requests and responses.

   Ans: Middleware

10: ----------- are used to build the request pipeline and handle each HTTP request.

   Ans: Request delegates

11. Reusable classes and in-line anonymous methods are middleware, also called ----------.

   Ans: middleware components

12. Middleware short-circuits, it's called a ------------- because it prevents further middleware from processing the request.

     Ans: terminal middleware

13. When a delegate doesn't pass a request to the next delegate, it's called short-circuiting the request pipeline. 

    Ans: short-circuiting the request pipeline

14. The ------ encapsulates all of the app's resources.

  Ans: host

15. what are two different hosts?

    Ans:.NET Generic Host
        ASP.NET Core Web Host

16. The ----------------- methods configure a host with a set of default options.

    Ans: CreateDefaultBuilder and ConfigureWebHostDefaults

17. ------------- is a cross-platform web server for ASP.NET Core.

    Ans: Kestrel

18. Kestrel is the ----------- that's included and enabled by default in ASP.NET Core project templates.
    
     Ans: web server

19. What is kestrel?
    Ans: Kestrel is an open-source, cross-platform, lightweight, and default webserver used for Asp.Net Core applications. Asp.Net Core applications 
         run Kestrel webserver as in-process server to handle web request. 

20. The Internet is a large network of computers which communicate all together.

     Ans: Internet

21. A document that can be displayed in a web browser such as Firefox, Google Chrome, Opera, Microsoft Internet Explorer or Edge, or Apple's Safari is 
    called ------------?

     Ans: web page

22. A collection of web pages which are grouped together and usually connected together in various ways. Often called a--------"

   Ans:  "web site" or a "site.

23. A computer that hosts a website on the Internet is called -------
   
    Ans: web server

24. -------- are normally accessed through a web browser

   Ans: Search engines

25. ASP.NET Core supports the ------------software design pattern, which is a technique for achieving Inversion of Control (IoC) between classes and 
     their dependencies.

    Ans: dependency injection (DI) 

26. A dependency is an ----- that another object depends on

     Ans: object

27. When a user request URLs from the server then URLs are handled by the --------------

   Ans: routing system

28. The ----------try to find out the matching route pattern of requeted Url with already registered routes which are map to controller, actions, 
     files, or other items.

     Ans: Routing system 

29. The web root is the ------ for public, static resource files.

    Ans: base path

30: The --------- folder in the ASP.NET Core project is treated as a web root folder.

    Ans: wwwroot

31. The ---------- path is the absolute path to the directory that contains the application content files.

   Ans: content root

32. The ------ path is the absolute path to the directory that contains the web-servable application content files.

    Ans: web root