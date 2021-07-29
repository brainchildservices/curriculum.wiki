## **SLIDE-1**

Static middleware

## **SLIDE-2**

- In ASP.NET Core, MiddlewareS are C# classes that can handle an HTTP request or response. Middleware can either:

   - Handle an incoming HTTP request by generating an HTTP response.
   - Process an incoming HTTP request, modify it, and pass it on to another piece of middleware.
   - Process an outgoing HTTP response, modify it, and pass it on to either another piece of middleware, or the ASP.NET Core web server.

![image](https://user-images.githubusercontent.com/29180114/121354644-b10c4180-c94c-11eb-9c13-86cc7635ce28.png)

## **SLIDE-3**

- **app.UseStaticFiles();** is calling UseStaticFiles middleware.
   - This middleware help to access all static files needed for an aspdotnet core application.
   - all middlewares are included in Configure function of Startup.cs in aspdotnet core application.
   - Below image show the site.css file in css(see the URL) for local aspdotnet core application.
![image](https://user-images.githubusercontent.com/29180114/121344573-8cf73300-c941-11eb-84ac-2cccb3fcd7d8.png)

- Without UseStaticFiles middleware , static files would not be accessible in aspdotnet core application.
