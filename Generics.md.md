C# | Generics – Introduction

In C#, generic means not specific to a particular data type.  
C# allows you to define generic classes, interfaces, abstract classes, fields, methods, static methods, properties, events, delegates, and operators using the type parameter and without the specific data type.  
A **type parameter** is a placeholder for a particular type specified when creating an instance of the generic type.  

**Why do we need Generics?**  
We need to write a program to compare two numbers.  
So we write a method that takes integer parameters to compare the integer numbers and return the result. We will use the built-in Equals method that's available for all objects for comparing the numbers.  
https://dotnetfiddle.net/Jllu3L  
We need to compare two float values. So we create another Compare method that takes two float parameters.  
https://dotnetfiddle.net/tiJWFu  
It is method overloading that is helping us to create different methods with the same name as they all have different method signatures.  
So if we look at our program we are having to create different methods for the different datatype. But every method is implementing the same logic.  
This is where the Generics comes to our help.  
So instead of specifying the parameters in the method signature, we can replace return type and type of the parameter with placeholder (type parameter) T most often is used as type parameter). And to show that the method uses placeholder, we would put the placeholder in angle brackets after the Method name.  
https://dotnetfiddle.net/XSeUO3  
3 steps to create Generic methods:
1. Instead of parameter type, specify T  
2. After Method name put <T>  
3. When calling the method, put the datatype that you want to use. Eg? <int>  

**Generic Class**  
Generic classes are defined using a type parameter in an angle brackets after the class name.  
`public class ClassName<T>`  
`{`  
`ClassBody`  
`}`  

We can specify the data type the class uses when we create object of the class. 
`ClassName<int> ObjectName=new ClassName<T>();`  

Example:  
