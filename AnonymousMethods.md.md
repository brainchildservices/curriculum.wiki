### Anonymous Methods In C#  

Anonymous methods are unnamed methods in a code that can be defined using the delegate keyword.  
They only require a body and not a name or a return type.  
Anonymous methods allow users to write inline codes rather than explicit methods. 
Anonymous methods are used when the method body is very small and should not be used with unsafe codes.  

**Example 1:**  
A normal process to create a delegate for a method and invoking it:  
Step1: Create a method  
Step2: Create a delegate  
Step3: Create Delegate instance  
Step4: Invoke the delegate  
https://dotnetfiddle.net/OqhxwX  

Now if we are using Anonymous method:
Step1: Create a delegate  
Step2: Create Delegate instance. Here is where we would see the difference. The instance is created using the **delegate keyword**. The parameter is specified in parenthesis with the **method body inside** curly braces. There is **semicolon **after the curly braces of the method body.
Step3: Invoke the delegate  
https://dotnetfiddle.net/AMKdi1  

**Example2:**  
Without using anonymous method  
https://dotnetfiddle.net/bzNROk  

Using anonymous method  
https://dotnetfiddle.net/c0gxB9  


 
References:  
https://www.c-sharpcorner.com/article/anonymous-methods-in-c-sharp/  
https://www.knowledgehut.com/tutorials/csharp/csharp-anonymous-methods  


