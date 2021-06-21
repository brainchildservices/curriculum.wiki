### Lambda Expressions  

Lambda expression is a shorter way of representing anonymous methods.  
The difference that in Lambda expressions you don’t need to specify the type of the value that you input thus making it more flexible to use.  

The **‘=>’** is the lambda operator which is used in all lambda expressions.  
The Lambda expression is divided into two parts, the left side is the input and the right is the expression.  

References:  
https://www.youtube.com/watch?v=KHNx349xZ1o  
https://www.geeksforgeeks.org/lambda-expressions-in-c-sharp/  
https://itnext.io/delegates-anonymous-methods-and-lambda-expressions-5ea4e56bbd05  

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

