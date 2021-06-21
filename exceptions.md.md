### C# - Exception  
When executing C# code, different errors can occur: coding errors made by the programmer, errors due to wrong input, or other unforeseeable things.  
When an error occurs, C# will normally stop and generate an error message. The technical term for this is: C# will throw an exception (throw an error). 

Common Exception that we encounter:  
* IndexOutOfRangeException: This exception is thrown when you try to access an element from an array, list, or any indexable sequence using an invalid index value  
* NullReferenceException: This exception is thrown when you try to call a method/property/indexer/etc. on a variable that contains a null reference—that is, it doesn’t point to any object.  
* DivideByZeroException: This exception is thrown when you try to divide by zero

https://dotnetfiddle.net/wVqdlj

Exceptions provide a way to transfer control from one part of a program to another. C# exception handling is built upon four keywords: try, catch, finally, and throw.

* **try** − A try block identifies a block of code for which particular exceptions is activated. It is followed by one or more catch blocks.  

* **catch** − A program catches an exception with an exception handler at the place in a program where you want to handle the problem. The catch keyword indicates the catching of an exception.  

* **finally** − The finally block is used to execute a given set of statements, whether an exception is thrown or not thrown. For example, if you open a file, it must be closed whether an exception is raised or not.  

* **throw** − A program throws an exception when a problem shows up. This is done using a throw keyword. 




References:  
https://www.tutorialspoint.com/csharp/csharp_exception_handling.htm  
https://www.w3schools.com/cs/cs_exceptions.php  
https://raygun.com/blog/common-c-sharp-exceptions/  
 
