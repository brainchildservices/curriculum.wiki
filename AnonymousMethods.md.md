### Anonymous Methods In C#  

Anonymous methods are unnamed methods in a code that can be defined using the delegate keyword.  
They only require a body and not a name or a return type.  
Anonymous methods allow users to write inline codes rather than explicit methods. 
Anonymous methods are used when the method body is very small and should not be used with unsafe codes.  
Anonymous methods helps us with not having to look around for the implementation of the code.  

**Example 1:**  
* A normal process to create a delegate for a method and invoking it:  
Step1: Create a method  
Step2: Create a delegate  
Step3: Create Delegate instance  
Step4: Invoke the delegate  
https://dotnetfiddle.net/OqhxwX  

* Now if we are using Anonymous method:  
Step1: Create a delegate  
Step2: Create Delegate instance. Here is where we would see the difference. The instance is created using the **delegate keyword**. The parameter is specified in parenthesis with the **method body inside** curly braces. There is **semicolon ;**after the curly braces of the method body.  
Step3: Invoke the delegate   
https://dotnetfiddle.net/AMKdi1  

**Example2:**  
Without using anonymous method  
https://dotnetfiddle.net/bzNROk  

Using anonymous method  
https://dotnetfiddle.net/c0gxB9  

**StopWatch:**  
Stop watch comes under System.Diagnostics namespace  
We can use it to count the time for the completion of an operation.  
Create an instance of Stopwatch, reset the stop watch, start the stop watch and then stop it. We can use the methods of stop watch to find the elapsed times.  
https://dotnetfiddle.net/Hx6Q0P  

**Analysing the performance of Anonymous methods:**  
_Case1: Without using Anonymous Method:_   
We have a Add method which adds two numbers and we have a delegate for it that gets called in the Main method once.  
https://dotnetfiddle.net/NKzanL  
Now we are going to loop through creating delegate instance and invoking 5000000 times.  
https://dotnetfiddle.net/icbLAv  
We are going to use the stopwatch to find the time elapsed  
https://dotnetfiddle.net/Uaz2Vj  

_Case2: Using Anonymous Method:_   
Creating anonuymouse method that adds two numbers and saves it to another variable  
https://dotnetfiddle.net/IF9bh4  
Now we are going to loop through creating anonymous method and invoking 5000000 times.  
https://dotnetfiddle.net/iNngwN  
We are going to use the stopwatch to find the time elapsed  
https://dotnetfiddle.net/c9uaXc  

Comparing Case1 and Case2, we could see that time taken with anonymous method is very less than the case where we didn'tuse anonymous method.  
 
References:  
https://www.c-sharpcorner.com/article/anonymous-methods-in-c-sharp/  
https://www.knowledgehut.com/tutorials/csharp/csharp-anonymous-methods  
https://www.youtube.com/watch?v=OxFdbsbY3to  

