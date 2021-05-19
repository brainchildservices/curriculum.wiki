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

_Calling Methods_  
If the method is not static, we can call the method using the format.  
`objectname.Methodname(arguments);`

Exercise: 

Q1. Write a Class Calculator. Inside class calculator create a method Greater which returns an integer. Greater has two int parameters. It checks which of the two number is greater and returns the greater value. Call the method Greater in Main method, Print the value returned by Method Greater.

Q2. Write a Class Calculator. Inside class calculator create a method PrimeChecker which returns a bool value. PrimeChecker has one int parameter. It checks if the input parameter is prime or not and returns true if its prime otherwise returns false. Call the method PrimeChecker in Main method, Print the value returned by Method PrimeChecker .

Q3. Write a Class Calculator. Inside class calculator create a method PrimeChecker which returns a bool value. PrimeChecker has one int parameter. It checks if the input parameter is prime or not and returns true if its prime otherwise returns false.
In main method, declare an int array. Allow user to input the size of array, and the numbers into the array.
Use the method PrimeChecker to check if the numbers stored in the array are prime or not and count the number of prime numbers and display the count.






