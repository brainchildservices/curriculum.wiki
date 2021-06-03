# Describe the bug

If you call app.UseResponseCaching before app.UseCORS in the Startup.cs of a .net core web api some users will see CORS errors because the response caching middle-ware fails to cache the headers produced by the CORS middle-ware.

Either the the CORS middle-ware should be updated to inject the CORS headers in a way that can be cached, or the two modules should be able to generate an error if they are added in the wrong order to prevent developers making this mistake.

At the very least the documentation should point out what the required ordering is.

To Reproduce

1. Run the API from this repo, it is just the basic .net core API template with CORS and ResponseCaching added, in the 'wrong' order, https://github.com/resgroup/CachingCORSErrorExample
1. Run queries from curl on the command line to avoid client side caching getting in the way
1. Run curl "https://localhost:44331/weatherforecast" -i -H "Origin:http://localhost:8080", you should see the Access-Control-Allow-Origin: http://localhost:8080 header that enables the browser to use the response.
1. Run the same request again, the Access-Control-Allow-Origin: http://localhost:8080 header will be missing and there will be an age header, showing that the result came from the cache. This response would cause a CORS error in a browser.

This is unlikely to come up as an error in the browser for a single user because client side caching will successfully cache the `Access-Control-Allow-Origin' header. But if a second user access the API they will not see the header and get a CORS error.

If you move the call to app.UseCors here https://github.com/resgroup/CachingCORSErrorExample/blob/7ff61a0f64a85c8f90c4838b6933f9e375631fb3/Startup.cs#L59 above the call to app.UseResponseCaching and repeat the test you will see the `Access-Control-Allow-Origin' header in both responses.

### Exceptions (if any)

None

### Further technical details

* ASP.NET Core version = 3.1.3
* Include the output of dotnet --info

      C:\Program Files (x86)\Microsoft Visual Studio\2019\Professional>dotnet --info
      .NET Core SDK (reflecting any global.json):
       Version:   3.1.301
       Commit:    7feb845744

      Runtime Environment:
       OS Name:     Windows
       OS Version:  10.0.17134
       OS Platform: Windows
       RID:         win10-x64
       Base Path:   C:\Program Files\dotnet\sdk\3.1.301\

      Host (useful for support):
        Version: 3.1.5
        Commit:  65cd789777

      .NET Core SDKs installed:
        2.1.202 [C:\Program Files\dotnet\sdk]
        2.1.403 [C:\Program Files\dotnet\sdk]
        2.1.502 [C:\Program Files\dotnet\sdk]
        2.1.503 [C:\Program Files\dotnet\sdk]
        2.1.505 [C:\Program Files\dotnet\sdk]
        2.1.602 [C:\Program Files\dotnet\sdk]
        2.1.700 [C:\Program Files\dotnet\sdk]
        2.1.801 [C:\Program Files\dotnet\sdk]
        2.2.103 [C:\Program Files\dotnet\sdk]
        2.2.202 [C:\Program Files\dotnet\sdk]
        2.2.300 [C:\Program Files\dotnet\sdk]
        2.2.401 [C:\Program Files\dotnet\sdk]
        3.1.201 [C:\Program Files\dotnet\sdk]
        3.1.301 [C:\Program Files\dotnet\sdk]

      .NET Core runtimes installed:
        Microsoft.AspNetCore.All 2.1.5 [C:\Program Files\dotnet\shared\Microsoft.AspNetCore.All]
        Microsoft.AspNetCore.All 2.1.6 [C:\Program Files\dotnet\shared\Microsoft.AspNetCore.All]
        Microsoft.AspNetCore.All 2.1.7 [C:\Program Files\dotnet\shared\Microsoft.AspNetCore.All]
        Microsoft.AspNetCore.All 2.1.9 [C:\Program Files\dotnet\shared\Microsoft.AspNetCore.All]
        Microsoft.AspNetCore.All 2.1.11 [C:\Program Files\dotnet\shared\Microsoft.AspNetCore.All]
        Microsoft.AspNetCore.All 2.1.12 [C:\Program Files\dotnet\shared\Microsoft.AspNetCore.All]
        Microsoft.AspNetCore.All 2.1.19 [C:\Program Files\dotnet\shared\Microsoft.AspNetCore.All]
        Microsoft.AspNetCore.All 2.2.1 [C:\Program Files\dotnet\shared\Microsoft.AspNetCore.All]
        Microsoft.AspNetCore.All 2.2.3 [C:\Program Files\dotnet\shared\Microsoft.AspNetCore.All]
        Microsoft.AspNetCore.All 2.2.5 [C:\Program Files\dotnet\shared\Microsoft.AspNetCore.All]
        Microsoft.AspNetCore.All 2.2.6 [C:\Program Files\dotnet\shared\Microsoft.AspNetCore.All]
        Microsoft.AspNetCore.All 2.2.8 [C:\Program Files\dotnet\shared\Microsoft.AspNetCore.All]
        Microsoft.AspNetCore.App 2.1.5 [C:\Program Files\dotnet\shared\Microsoft.AspNetCore.App]
        Microsoft.AspNetCore.App 2.1.6 [C:\Program Files\dotnet\shared\Microsoft.AspNetCore.App]
        Microsoft.AspNetCore.App 2.1.7 [C:\Program Files\dotnet\shared\Microsoft.AspNetCore.App]
        Microsoft.AspNetCore.App 2.1.9 [C:\Program Files\dotnet\shared\Microsoft.AspNetCore.App]
        Microsoft.AspNetCore.App 2.1.11 [C:\Program Files\dotnet\shared\Microsoft.AspNetCore.App]
        Microsoft.AspNetCore.App 2.1.12 [C:\Program Files\dotnet\shared\Microsoft.AspNetCore.App]
        Microsoft.AspNetCore.App 2.1.19 [C:\Program Files\dotnet\shared\Microsoft.AspNetCore.App]
        Microsoft.AspNetCore.App 2.2.1 [C:\Program Files\dotnet\shared\Microsoft.AspNetCore.App]
        Microsoft.AspNetCore.App 2.2.3 [C:\Program Files\dotnet\shared\Microsoft.AspNetCore.App]
        Microsoft.AspNetCore.App 2.2.5 [C:\Program Files\dotnet\shared\Microsoft.AspNetCore.App]
        Microsoft.AspNetCore.App 2.2.6 [C:\Program Files\dotnet\shared\Microsoft.AspNetCore.App]
        Microsoft.AspNetCore.App 2.2.8 [C:\Program Files\dotnet\shared\Microsoft.AspNetCore.App]
        Microsoft.AspNetCore.App 3.1.3 [C:\Program Files\dotnet\shared\Microsoft.AspNetCore.App]
        Microsoft.AspNetCore.App 3.1.5 [C:\Program Files\dotnet\shared\Microsoft.AspNetCore.App]
        Microsoft.NETCore.App 2.0.9 [C:\Program Files\dotnet\shared\Microsoft.NETCore.App]
        Microsoft.NETCore.App 2.1.5 [C:\Program Files\dotnet\shared\Microsoft.NETCore.App]
        Microsoft.NETCore.App 2.1.6 [C:\Program Files\dotnet\shared\Microsoft.NETCore.App]
        Microsoft.NETCore.App 2.1.7 [C:\Program Files\dotnet\shared\Microsoft.NETCore.App]
        Microsoft.NETCore.App 2.1.9 [C:\Program Files\dotnet\shared\Microsoft.NETCore.App]
        Microsoft.NETCore.App 2.1.11 [C:\Program Files\dotnet\shared\Microsoft.NETCore.App]
        Microsoft.NETCore.App 2.1.12 [C:\Program Files\dotnet\shared\Microsoft.NETCore.App]
        Microsoft.NETCore.App 2.1.19 [C:\Program Files\dotnet\shared\Microsoft.NETCore.App]
        Microsoft.NETCore.App 2.2.1 [C:\Program Files\dotnet\shared\Microsoft.NETCore.App]
        Microsoft.NETCore.App 2.2.3 [C:\Program Files\dotnet\shared\Microsoft.NETCore.App]
        Microsoft.NETCore.App 2.2.5 [C:\Program Files\dotnet\shared\Microsoft.NETCore.App]
        Microsoft.NETCore.App 2.2.6 [C:\Program Files\dotnet\shared\Microsoft.NETCore.App]
        Microsoft.NETCore.App 2.2.8 [C:\Program Files\dotnet\shared\Microsoft.NETCore.App]
        Microsoft.NETCore.App 3.1.3 [C:\Program Files\dotnet\shared\Microsoft.NETCore.App]
        Microsoft.NETCore.App 3.1.5 [C:\Program Files\dotnet\shared\Microsoft.NETCore.App]
        Microsoft.WindowsDesktop.App 3.1.3 [C:\Program Files\dotnet\shared\Microsoft.WindowsDesktop.App]
        Microsoft.WindowsDesktop.App 3.1.5 [C:\Program Files\dotnet\shared\Microsoft.WindowsDesktop.App]      

To install additional .NET Core runtimes or SDKs:
  https://aka.ms/dotnet-download