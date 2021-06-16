https://dotnettutorials.net/lesson/ado-net-sqlcommand-class/

- SqlCommand():
   - This constructor is used to initializes a new instance of the System.Data.SqlClient.SqlCommand class..

- SqlCommand(string cmdText):
   - It is used to initializes a new instance of the System.Data.SqlClient.SqlCommand class with the text of the query. Here, the cmdText is the text of the query that we want to execute.

- SqlCommand(string cmdText, SqlConnection connection):
   - It is used to initializes a new instance of the System.Data.SqlClient.SqlCommand class with the text of the query and a System.Data.SqlClient.SqlConnection. Here, the cmdText is the text of the query that we want to execute and the parameter connection is the connection to an instance of SQL Server.

- Methods of SqlCommand Class in C#
   - Cancel(): This method tries to cancel the execution of a System.Data.SqlClient.SqlCommand.
   - Clone(): This method creates a new System.Data.SqlClient.SqlCommand object is a copy of the current instance.
   - CreateParameter(): This method creates a new instance of a System.Data.SqlClient.SqlParameter object.
   - ExecuteReader(): This method Sends the System.Data.SqlClient.SqlCommand.CommandText to the System.Data.SqlClient.SqlCommand.Connection and builds a System.Data.SqlClient.SqlDataReader.
   - ExecuteNonQuery(): This method executes a Transact-SQL statement against the connection and returns the number of rows affected.