## C# | Generics – Introduction  

![image](https://user-images.githubusercontent.com/46965212/123426661-4e1fd900-d5e1-11eb-8df1-a715da5b7853.png)  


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
https://dotnetfiddle.net/UEMBLr  

**Generic Methods**  
A method declared with the type parameters for its return type or parameters is called a generic method.  

https://dotnetfiddle.net/a5Htye  

**Generic Fields**  
**A generic class** can include generic fields.  
https://dotnetfiddle.net/W7OKAO  

Generic Fields cannot be initialized.  
https://dotnetfiddle.net/FSHh3b  

**Generic Classes/Methods with multiple type Parameters**  
We can have multiple type parameters. We need to separate the type parameter by commas.  
https://dotnetfiddle.net/o2o6G6  

**Notes**:  
* If the class is Generic, specify type parameters after the className and when instantiating the class, specify the datatype after the className in angle brackets. No need to put type parameters in angle brackets after the MethodName or other class members.  
https://dotnetfiddle.net/RVINJL  
* If the class is Non-Generic. specify type parameter in anglebrackets after the membername. And specify the datatype after the membername in angle brackets when the member call is made.  
https://dotnetfiddle.net/6GD4Dz  

**Advantages of Generics**  
* _Reusability_: You can use a single generic type definition for multiple purposes in the same code without any alterations. For example, you can create a generic method to add two numbers. This method can be used to add two integers as well as two floats without any modification in the code.  
* _Type Safety_: Generic data types provide better type safety, especially in the case of collections. When using generics you need to define the type of objects to be passed to a collection. This helps the compiler to ensure that only those object types that are defined in the definition can be passed to the collection.  
* _Performance_: Generic types provide better performance as compared to normal system types because they reduce the need for boxing, unboxing, and typecasting of variables or objects.  

Exercise:  
1. Create class Students. Students have two properties age and mark. Both properties are Generic. Create constructor for the class Students to pass value to the properties. Create method Print that returns a string that uses both the properties.  
In Main method pass values to the properties and call the method Print and display the returned string from the method.  

2. Create a Generic class Person. Person has two properties name and address(Type parameter T1). Two other properties: age and year of birth (Type parameter T2).  All 4 properties are Generic. Create a constructor for the class Person to pass value to the properties.
Create method PrintEmployee. PrintEmployee has 2 parameters(Type parameter T1): salary and employee ID. The method Prints the parameter values.  
In Main method pass values to the properties and call the method PrintEmployee.  


References:  
https://www.geeksforgeeks.org/c-sharp-generics-introduction/  
https://www.youtube.com/watch?v=hmgDvQ9e_R4  
https://www.tutorialsteacher.com/csharp/csharp-generics  