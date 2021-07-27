# **SLIDE-1**

## ASP.NET ROUTING

# **SLIDE-2**

Routing is the system that matches URLs to Razor pages. Like most page-centric frameworks, the primary routing system in ASP.NET Razor Pages is based on matching URLs to file paths, starting from the root Razor Pages folder, which is named Pages by default.

When a user request URLs from the server then URLs are handled by the routing system. The Routing system try to find out the matching route pattern of requeted Url with already registered routes which are map to controller, actions, files, or other items. If there is a matching route entry, then it process the request i.e. serve the resource, otherwise it returns 404 error.

![routinone](https://user-images.githubusercontent.com/29180114/127129974-dcdaa74f-bbc5-4cf6-b59b-ff2b68755d07.png)

# **SLIDE-3**

## The @Page Directive

Unlike in either convention-based routing or MVC attribute routing, routes for individual Razor Pages are defined in the CSHTML file of the page itself using the @page attribute.

                            @page "/index"

The string value in this declaration represents is the "route template" to this page.