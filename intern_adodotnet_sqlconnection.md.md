## ADO.NET SqlConnection Class in C# with Examples

The ADO.NET SqlConnection class belongs to System.Data.SqlClient namespace and is used to establish an open connection to the SQL Server database. The most important point that you need to remember is the connection does not close implicitly even it goes out of scope. Therefore, it is always recommended and always a good programming practice to close the connection object explicitly by calling the Close() method of the connection object

`Note: The connections should be opened as late as possible, and should be closed as early as possible as the connection is one of the most expensive resources.`

ADO.NET SqlConnection class Signature in C#:

Following is the signature of SqlConnection class. As you can see, it is a sealed class and inherited from DbConnection class and implement the ICloneable interface.

     public sealed class sqlconnection : DbConnection, ICloneable
     {
     }

SqlConnection Class Constructors:

The ADO.NET SqlConnection class has three constructors which are shown in the below image.

      public SqlConnection();
      public SqlConnection(string ConnectionString);
      public SqlConnection(string ConnectionString, SqlCredential Credential);

Let us discuss each of these constructors in detail.

1. **SqlConnection():** It initializes a new instance of the System.Data.SqlClient.SqlConnection class
1. **SqlConnection(String connectionString):** This constructor is used to initializes a new instance of the System.Data.SqlClient.SqlConnection class when given a string that contains the connection string.
1. **SqlConnection(String connectionString, SqlCredential credential):** It is used to initializes a new instance of the System.Data.SqlClient.SqlConnection class given a connection string, that does not use Integrated Security = true and a System.Data.SqlClient.SqlCredential object that contains the user ID and password.

Following are some of the important methods of the SqlConnection object.

1. _**Open()**_: This method is used to open a database connection with the property settings specified by the System.Data.SqlClient.SqlConnection.ConnectionString.
1. _**Close()**_: It is used to closes the connection to the database. This is the preferred method of closing any open connection
1. _**CreateCommand()**_: It Creates and returns a System.Data.SqlClient.SqlCommand object associated with the System.Data.SqlClient.SqlConnection.
1. _**GetSchema()**_: It returns schema information for the data source of this System.Data.SqlClient.SqlConnection.
1. _**BeginTransaction()**_: It is used to start a database transaction and returns an object representing the new transaction.
1. _**ChangeDatabase(string database)**_: It is used to change the current database for an open SqlConnection. Here, the parameter database is nothing but the name of the database to use instead of the current database.
1. _**ChangePassword(string connectionString, string newPassword)**_: Changes the SQL Server password for the user indicated in the connection string to the supplied new password. Here, the parameter connectionString is the connection string that contains enough information to connect to the server that you want. The connection string must contain the user ID and the current password. The parameter newPassword is the new password to set. This password must comply with any password security policy set on the server, including minimum length, requirements for specific characters, and so on.

### How to create Connection Object in C#?

You can create an instance of the SqlConnection class in three as there is three constructors in SqlConnection class. Here, I am going to show you the two most preferred ways of creating an instance of SqlConnection class. They are as follows:

### Using the constructor which takes connection string as the parameter.

The following code shows how to create an instance of SqlConnection class using the constructor which takes ConnectionString as the only parameter.

     SqlConnection con = new SqlConnection("data source=.; database=Student; integrated security= SSPI");

### Using the parameterless constructor of C# SqlConnection class:

The following code shows how to create an instance of SqlConnection class using the parameterless constructor. It is a two-step process. First, you need to create an instance of SqlConnection class using the parameterless constructor, and then using the ConnectionString property of the connection object you need to specify the connection string.

     SqlConnection con = new SqlConnection();
     con.ConnectionString = "data source=.; database=Student; integrated security= SSPI"

### SqlConnection Example in C#

      using System;
      using System.Data.SqlClient;
      namespace AdoNetConsoleApplication
      {
          class Program
          {
              static void Main(string[] args)
              {
                  new Program().Connecting();
                  Console.ReadKey();
              }
              public void Connecting()
              {
                  string ConnectionString = "data source=.; database=student; integrated security=SSPI"; 
                  using (SqlConnection con = new SqlConnection(ConnectionString))
                  {
                      con.Open();
                      Console.WriteLine("Connection Established Successfully");
                  }
              }
          }
      }

Output:- 

![image](https://user-images.githubusercontent.com/67912894/122165903-8105f680-ce96-11eb-9b5c-6f353fed3202.png)

For More please Refer :- https://dotnettutorials.net/lesson/ado-net-sqlconnection-class/