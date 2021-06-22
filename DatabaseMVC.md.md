# Working With Database

The `RazorPagesMovieContext` object handles the task of connecting to the database and mapping Movie objects to database records. The database context is registered with the Dependency Injection container in the `ConfigureServices` method in `Startup.cs`:

     public void ConfigureServices(IServiceCollection services)
     {
         services.AddRazorPages();

         services.AddDbContext<RazorPagesMovieContext>(options =>
           options.UseSqlServer(Configuration.GetConnectionString("RazorPagesMovieContext")));
     }

The ASP.NET Core Configuration system reads the `ConnectionString` key. For local development, configuration gets the connection string from the `appsettings.json` file.

     {
       "Logging": {
         "LogLevel": {
           "Default": "Information",
           "Microsoft": "Warning",
           "Microsoft.Hosting.Lifetime": "Information"
         }
       },
       "AllowedHosts": "*",
       "ConnectionStrings": {
         "RazorPagesMovieContext": "Server=(localdb)\\mssqllocaldb;Database=RazorPagesMovieContext-bc;Trusted_Connection=True;MultipleActiveResultSets=true"
       }
     }

in the connection string update the connection string of your database. 

       "ConnectionStrings": {
         "RazorPagesMovieContext": "Server=(localdb)\\mssqllocaldb;Database=RazorPagesMovieContext-bc;Trusted_Connection=True;MultipleActiveResultSets=true"

to get `ConnectionStrings` go to visual studio or SQL or whichever browser you are using, and in the database properties table, you can see the _Connection String_ Property

![image](https://user-images.githubusercontent.com/67912894/122909788-2b888880-d373-11eb-936b-7bb8510c34b3.png)

When the app is deployed to a test or production server, an environment variable can be used to set the connection string to a test or production database server.



_Note:- For this tutorial, the Entity Framework Core migrations feature is used where possible. Migrations updates the database schema to match changes in the data model. However, migrations can only do the kinds of changes that the EF Core provider supports, and the SQLite provider's capabilities are limited. For example, adding a column is supported, but removing or changing a column is not supported. If a migration is created to remove or change a column, the `ef migrations add` command succeeds but the `ef database update` command fails. Due to these limitations, this tutorial doesn't use migrations for SQLite schema changes. Instead, when the schema changes, the database is dropped and re-created._

_The workaround for the SQLite limitations is to manually write migrations code to perform a table rebuild when something in the table changes. A table rebuild involves:_

* _Creating a new table._
* _Copying data from the old table to the new table._
* _Dropping the old table._
* _Renaming the new table._
