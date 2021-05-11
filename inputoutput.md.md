**C# Output**  
In order to output something in C#, we can use

`System.Console.WriteLine() OR`
`System.Console.Write()`

_Difference between WriteLine() and Write() method_  

The main difference between WriteLine() and Write() is that the Write() method only prints the string provided to it, while the WriteLine() method prints the string and moves to the start of next line as well.  

https://dotnetfiddle.net/jv4hg4  

https://dotnetfiddle.net/bbe0Pd  

**C# Input**  

`ConsoleReadLine() `(returns a string): Reads a single line from the standard input stream or the command line. As an example, it can be used to ask the user enter their name or age. It reads all the character till we press enter.  
`Console.ReadKey()` (returns a character): Reads only one single character from the standard input stream or command line. Usually used when you're giving options to the user in the console to select from, such as select A, B or C. Another prominent example, Press Y or n to continue.  
`Console.Read() `(returns an int): Reads only one single character from the standard input stream. Similar to ReadKey except that it returns an integer. It returns the next character from the input stream, or returns (-1) if there is no more character to be read.
--Console.ReadKey() and Console.Read() won't work in dotnet fiddle

https://www.programiz.com/csharp-programming/basic-input-output
 



