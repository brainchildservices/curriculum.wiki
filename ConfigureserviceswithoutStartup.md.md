**SLIDE-1**

### Configure services without Startup

https://github.com/brainchildservices/curriculum/wiki/MultipleStartup.md
To configure services and the request processing pipeline without using a Startup class, call ConfigureServices and Configure convenience methods on the host builder. Multiple calls to ConfigureServices append to one another. If multiple Configure method calls exist, the last Configure call is used.

      public class Program
      {
          public static void Main(string[] args)
          {
        CreateHostBuilder(args).Build().Run();
          }

          public static IHostBuilder CreateHostBuilder(string[] args) =>
              Host.CreateDefaultBuilder(args)
                  .ConfigureAppConfiguration((hostingContext, config) =>
                  {
                  })
                  .ConfigureWebHostDefaults(webBuilder =>
                  {
                      webBuilder.ConfigureServices(services =>
                      {
                          services.AddControllersWithViews();
                      })
                      .Configure(app =>
                      {
                          var loggerFactory = app.ApplicationServices
                              .GetRequiredService<ILoggerFactory>();
                          var logger = loggerFactory.CreateLogger<Program>();
                          var env = app.ApplicationServices.GetRequiredService<IWebHostEnvironment>();
                          var config = app.ApplicationServices.GetRequiredService<IConfiguration>();
      
                          logger.LogInformation("Logged in Configure");

                          if (env.IsDevelopment())
                          {
                        app.UseDeveloperExceptionPage();
                          }
                          else
                          {
                              app.UseExceptionHandler("/Home/Error");
                              app.UseHsts();
                          }

                          var configValue = config["MyConfigKey"];
                      });
                  });
              });
      }
