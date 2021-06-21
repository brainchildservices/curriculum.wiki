### Lambda Expressions  

Lambda expression is a shorter way of representing anonymous methods.  
The difference that in Lambda expressions you don’t need to specify the type of the value that you input thus making it more flexible to use.  

The **‘=>’** is the lambda operator which is used in all lambda expressions.  
The Lambda expression is divided into two parts, the left side is the input and the right is the expression.  
A lambda expression can be of any of the following two forms:  
1. Expression lambda: Expression lambda that has an expression as its body  
2. Statement lambda: Statement lambda that has a statement block as its body:  
![image](https://user-images.githubusercontent.com/46965212/122762139-9e81f880-d2ba-11eb-8f73-828755cb14af.png)  

**Example1:**  
1. Method call using delegate:(C# 1)  
https://dotnetfiddle.net/OqhxwX  

2. Using anonymous method:(C# 2)  
https://dotnetfiddle.net/AMKdi1  

3. Using Lambda expression:(C# 3)  
* There is no need of the delegate keyword.  
* It is not necessary to explicitly specify the type of the parameter. The compiler can automatically enforce it at runtime
* The parameters are followed by the lambda operator =>  
https://dotnetfiddle.net/bo0E3u  

**Example2:**  
1. Without using anonymous method  
https://dotnetfiddle.net/bzNROk  

2. Using anonymous method  
https://dotnetfiddle.net/c0gxB9  

3. Using lambda expression  
https://dotnetfiddle.net/zNQv1E  

**Lambda expression makes the code look smaller. We don't have to specify the input parameter type, the return type, access modifier etc. Compiler takes care of all that.**  

A Lambda expression must be assigned to a delegate.  
This can be done in one of two ways. We can use one of the built-in .NET delegates or provide our own local method.  

1. Make a custom delegate and assigning the Lambda expression to it  
https://dotnetfiddle.net/TPPsKc  

2. Using Func generic delegate:  
Func is a generic delegate. It has **zero or more** input parameters and **one** out parameter. The last parameter is considered as an out parameter.  
![image](https://user-images.githubusercontent.com/46965212/122761202-98d7e300-d2b9-11eb-8def-c14d9baa8164.png)  
Examples: 
* Func<int, int, int> : Means the method has 2 integer input parameters and int return type  
* Func<string, string, int> : Means the method has 2 string input parameters and int return type  
* Func<int, long, string> : Means the method has one int and one long input parameters and string return type  
* Func<int, int> : Means the method has one int and int return type   
* Func<int> : Means the method has no input parameters and int return type  

https://dotnetfiddle.net/v2iPy9  

3. Using Action generic delegate:  
An Action type delegate is the same as Func delegate except that the Action delegate doesn't return a value. In other words, an Action delegate can be used with a method that has a void return type.  
* Action<int, int> : Means the method has 2 integer input parameters and void return type  
* Action<string, string> : Means the method has 2 string input parameters and void return type  
* Action<int, long> : Means the method has one int and one long input parameters and void return type  
* Action<int> : Means the method has one int and void return type   
* Action<> : Means the method has no input parameters and void return type  

https://dotnetfiddle.net/TpQFI8  

4. Local delegate method:  
In this case, there is no need to declare a custom delegate. But we would need to specify the return type and type of the parameter inputs.  
It is similar to creating a method, except that there are no curly braces and the start of curly braces is replaced by => operator. And no return  
Use .NET5 on dotnet fiddle.  
Example 1:With return type  
https://dotnetfiddle.net/CBncXz  
Example 1:With void return type  
https://dotnetfiddle.net/wyoByN  

**Exercise:**  
1. Write a instance(non-static) function that takes 3 input parameters and returns the product of it.  
Create (i) Call the method directly in the Main method 
(ii) Call the method using custom delegate in Main method
(iii) Use the method anonymously in Main Method
(iv) Use custom delegate and assign to lambda expression
(v) Use Func delegate and assign to lambda expression
(vi) Use local delegate

2. Write a static function Square which takes one parameter and returns the square of the parameter  
Create (i) Call the method directly in the Main method 
(ii) Call the method using custom delegate in Main method
(iii) Use the method anonymously in Main Method
(iv) Use custom delegate and assign to lambda expression
(v) Use Func delegate and assign to lambda expression
(vi) Use local delegate

3. Write an instance function Person which takes two parameter, one string(name) and other int(age). The function returns void
Create (i) Call the method directly in the Main method 
(ii) Call the method using custom delegate in Main method
(iii) Use the method anonymously in Main Method
(iv) Use custom delegate and assign to lambda expression
(v) Use Action delegate and assign to lambda expression
(vi) Use local delegate

4. Write an instance function ToUpper which takes 1 string parameter. The function prints the string in UpperCase. The function returns void
Create (i) Call the method directly in the Main method 
(ii) Call the method using custom delegate in Main method
(iii) Use the method anonymously in Main Method
(iv) Use custom delegate and assign to lambda expression
(v) Use Action delegate and assign to lambda expression
(vi) Use local delegate

References:  
https://www.youtube.com/watch?v=KHNx349xZ1o  
https://www.geeksforgeeks.org/lambda-expressions-in-c-sharp/  
https://itnext.io/delegates-anonymous-methods-and-lambda-expressions-5ea4e56bbd05  
https://www.koderhq.com/tutorial/csharp/lambda/  
https://www.tutorialsteacher.com/csharp/csharp-func-delegate  
https://www.tutorialsteacher.com/csharp/csharp-action-delegate  