### C# Methods

A method is a group of statements that together perform a task.  
Every program has a main method. In a console application, executions start in the Main method.
_Why use methods? To reuse code: define the code once, and use it many times._

**To use a method, you need to −**

* Define the method
* Call the method

_Method definition:_ 

`AccessSpecifier ReturnType MethodName(ParameterList)`  
`{`  
   `Method Body`  
`}`  

Access Specifier − This determines the visibility of a variable or a method from another class. Eg: Public, Private, etc
Return type − A method may return a value. The return type is the data type of the value the method returns. If the method is not returning any values, then the return type is **void**.

Method name − Method name is a unique identifier and it is case sensitive.  

Parameter list − Enclosed between parentheses, the parameters are used to pass and receive data from a method. Parameters are listed as   
`DataType variablaname` 

Method body − This contains the set of instructions needed to complete the required activity.  

![image](https://user-images.githubusercontent.com/46965212/119094671-f6fd7600-ba2e-11eb-95de-e65ef5629a9c.png)


_Method Signature_  
Method Signature --> Parameters  
1. Number of parameters  
2. Order of parameters  
3. Type of parameters  

_Calling Methods_  
If the method is not static, we can call the method using the format.  
`objectname.Methodname(arguments);  `

Writing a method to check if a number is prime or not:  
https://dotnetfiddle.net/QFOsrJ  

Some types of methods based on return type and parameters:   
1. Returun type void:   
2. Return type int:  
3. Return trype string  
4. Return type boolean  
5. Return type double  
6. 2 integer parameters  
7. 2 string parameters  
8. 1 string and 1 int parameter  
9. 1 int and 1 string parameter  


If the method has a return value:  
While calling the method:  
returntype variableName= object.MethodName(parameterValues);  

If the method doesn't have any return values:  
object.MethodName(parametervalues)  

Exercise: 

Q1. Create a class Printer. Inside class Printer create a method Welcome that prints "Welcome to BrainChild". Create another Method GoodDay that prints "Have a nice day". Call both the methods in Main method. 

Q2. Create a class Printer. Inside class Printer create a method that takes one string as a parameter and prints "Welcome George" where George is parameter value entered by user when it calls the method. Call both the methods in Main method. 

Q3. Create a class calculator. Inside class calculator, create a method Sum. The Sum method takes two integer parameters and returns an integer. Call both the methods in Main method to print the result.

Q4. Write a Class Calculator. Inside class calculator create a method Greater which returns an integer. Greater has two int parameters. It checks which of the two number is greater and returns the greater value. Call the method Greater in Main method, Print the value returned by Method Greater.

Q5. Write a Class Calculator. Inside class calculator create a method PrimeChecker which returns a bool value. PrimeChecker has one int parameter. It checks if the input parameter is prime or not and returns true if its prime otherwise returns false. Call the method PrimeChecker in Main method, Print the value returned by Method PrimeChecker .

Q6. Write a Class Calculator. Inside class calculator create a method PrimeChecker which returns a bool value. PrimeChecker has one int parameter. It checks if the input parameter is prime or not and returns true if its prime otherwise returns false.
In main method, declare an int array. Allow user to input the size of array, and the numbers into the array.
Use the method PrimeChecker to check if the numbers stored in the array are prime or not and count the number of prime numbers and display the count.


Viva 
What is class? 
What is an object?  
What is a field?  

How to create an object?  
How to instantiate a class?  
How to create instance of a class?  

What is OOPS?  
What is polymorphism?  
What is encapsulation?  
What is Abstraction?  
What is Inheritance?--->Base class/Parent class & Derived class/Child Class  

What is a method?  
What is method return type?  
What do you mean by defining a method?  
What do you mean by calling a method?  
What are parameters?  
Does order of parameter matter?  
What is method signature?  





