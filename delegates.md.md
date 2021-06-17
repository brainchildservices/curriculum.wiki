### Delegates  

The delegate is a reference type data type that defines the method signature. You can define variables of delegate, just like other data type, that can refer to any method with the same signature as the delegate.

There are three steps involved while working with delegates:

Declare a delegate
Set a target method
Invoke a delegate

**Why do we need delegates in C#?**  
Programmers often needs to pass a method as a parameter of other methods. For this purpose we create and use delegates.  
A delegate is a class that encapsulates a method signature.  

One good way of understanding delegates is by thinking of a delegate as something that gives a name to a method signature.  
 
// Delegates declared outside the class  
https://dotnetfiddle.net/1dMgvs  

//When delegate is declared in the class where it is called  
https://dotnetfiddle.net/PwOl5s  

// Delegates declared inside the class where the methods exist
https://dotnetfiddle.net/EyKJLW  


References:  
https://www.c-sharpcorner.com/UploadFile/puranindia/C-Sharp-net-delegates-and-events/  
https://www.geeksforgeeks.org/c-sharp-delegates/  
https://www.tutorialsteacher.com/csharp/csharp-delegates  