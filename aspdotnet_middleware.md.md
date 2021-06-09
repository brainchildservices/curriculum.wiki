## Middleware

Middleware is a (loosely defined) term for any software or service that enables the parts of a system to communicate and manage data. It is the software that handles communication between components and input/output, so developers can focus on the specific purpose of their application.

In server-side web application frameworks, the term is often more specifically used to refer to pre-built software components that can be added to the framework's request/response processing pipeline, to handle tasks such as database access.

![image](https://user-images.githubusercontent.com/67912894/121334431-469cd680-c937-11eb-9fb9-aee28d667ccf.png)

In this example, there are several `Middleware` are used for different purposes.

* UseDeveloperExceptionPage - Using for Exceptions in Developer Mode. This middleware help a developer to find where the error with ease.
* UseExceptionHandler - This will help us to prevent the users to see the Actual Reason for the Error in hosted Web app.
* UseHttpsRedirection - This Middleware help us Redirect all HTTP requests to HTTPS.
* UseRouting - Find Endpoint,  Adds route matching to the middleware pipeline. This middleware looks at the set of endpoints defined in the app, and selects the best match based on the request. Will discuss about this more in future sessions.
* UseEndpoints - Execute Endpoint, Adds endpoint execution to the middleware pipeline. It runs the delegate associated with the selected endpoint.

There are many more Middleware are available. Refer :- [MiddleWare](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/middleware/?view=aspnetcore-5.0#built-in-middleware)


