### Interface  

Interface is another option to achieve along with abstract classes.  
An interface is a completely "abstract class", which can only contain abstract methods and properties (with empty bodies):  
interface is defined using the **interface keyword** instead of the class keyword we use when we create a class.  

It is considered good practice to start with the letter "I" at the beginning of an interface, as it makes it easier for yourself and others to remember that it is an interface and not a class.  

You cannot apply access modifiers to interface members. All the members are public by default.   
**Error:** _If you use an access modifier in an interface, then the C# compiler will give a compile-time error "The modifier 'public/private/protected' is not valid for this item.". _  
https://dotnetfiddle.net/LvAGq1      (Error: The modifier is not valid for this item)
The right way to do it:  
https://dotnetfiddle.net/sVeX8J  

An example of Geometry Interface that has Area method. Different Shapes can inherit from Geometry Interface and implement their own Area calculations inside the Area method.  
https://dotnetfiddle.net/UAKYWa  

*Q1 What is the need of interface when we have the abstract class to define abstract methods?
1. To achieve security - hide certain details and only show the important details of an object (interface).

2. C# does not support "multiple inheritance" (a class can only inherit from one base class). However, it can be achieved with interfaces, because the class can implement multiple interfaces. Note: To implement multiple interfaces, separate them with a comma (see example below).




* Interface declarations
* Interface members
* Fully qualified interface member names
* Interface implementations

References:  
https://dotnettutorials.net/lesson/interface-c-sharp/  
https://www.w3schools.com/cs/cs_interface.asp  
https://www.tutorialsteacher.com/csharp/csharp-interface  
