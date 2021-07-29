## **SLIDE-1**

## Request Flow in Aspdotnet core application.

- The following diagram shows the complete request processing pipeline for aspdotnet core applications.
- You can see how, in a typical app, existing middlewares are ordered and where custom middlewares are added.
- You have full control over how to reorder existing middlewares or inject new custom middlewares as necessary for your scenarios.

![image](https://user-images.githubusercontent.com/29180114/121348900-8a4b0c80-c946-11eb-8c93-5e5399fb3348.png)

## **SLIDE-2**

   - ExceptionHandler:
     - UseDeveloperExceptionPage is the middleware used here  for Exceptions in Developer Mode. This middleware help a developer to find where the error with ease.
     - UseExceptionHandler is another middleware here, that will help us to prevent the users to see the Actual Reason for the Error in hosted Web app.

   - HSTS 
     - UseHsts is the middleware used.

   - HttpsRedirection:
     - UseHttpsRedirection is the middleware used. Will Middleware help us Redirect all HTTP requests to HTTPS.

## **SLIDE-2(DOWNWARDS)**

   - Static Files:
     - UseStaticFiles is the middleware used. Will help to access all static files needed for an aspdotnet core application.

   - Routing:
     - UseRouting is the middleware used here.
     - Routing is the system that matches URLs to Razor pages.

   - Endpoint
     - UseEndpoints is the middleware used.
     - Execute Endpoint, Adds endpoint execution to the middleware pipeline.