### Interface  

Interface is another option to achieve abstraction along with abstract classes.  
An interface is a completely "abstract class", which can only contain abstract methods and properties (with empty bodies):  
interface is defined using the **interface keyword** instead of the class keyword we use when we create a class.  

* It is considered good practice to start with the letter "I" at the beginning of an interface, as it makes it easier for yourself and others to remember that it is an interface and not a class.  

* You cannot apply access modifiers to interface members. All the members are public by default.   
**Error:** _If you use an access modifier in an interface, then the C# compiler will give a compile-time error "The modifier 'public/private/protected' is not valid for this item.". _  
https://dotnetfiddle.net/LvAGq1      (Error: The modifier is not valid for this item)
The right way to do it:  
https://dotnetfiddle.net/sVeX8J  

An example of Geometry Interface that has Area method. Different Shapes can inherit from Geometry Interface and implement their own Area calculations inside the Area method.  
https://dotnetfiddle.net/UAKYWa  

* A class that implements from an Interface must implement all the methods of the Interface: 
**Error:** https://dotnetfiddle.net/m09Kst   - The class doesn't implement one of the methods of the interface.
The right way to do it:  
https://dotnetfiddle.net/CI4rdZ  

* Q1 What is the need of interface when we have the abstract class to define abstract methods?
1. To achieve security - hide certain details and only show the important details of an object (interface).
2. C# does not support "multiple inheritance" (a class can only inherit from one base class). However, it can be achieved with interfaces, because the class can implement multiple interfaces. Note: To implement multiple interfaces, separate them with a comma
https://dotnetfiddle.net/BpPnls  

* Q2: How interface is different from a class?  
An interface is different from a class in the following ways:  
We cannot instantiate an interface.  
An interface does not contain any constructor or data fields or destructor, etc.  
All of the methods of an interface are abstract and public by default.  
An interface is not extended by a class; it is implemented by a class.  
An interface can extend multiple interfaces.  

* Q3: What are the similarities between the interface and abstract class?  
An interface is similar to an abstract class in the following ways  
Both interface and the abstract class cannot be instantiated means we cannot create the object.  
But we can create a reference variable for both interface and abstract class.  
The subclass should implement all abstract methods.  
Both cannot be declared as sealed.  

* Q4: What are the differences between the interface and abstract class?
![image](https://user-images.githubusercontent.com/46965212/120806412-711c1780-c564-11eb-9ff0-4df2a3f3bf23.png)
![image](https://user-images.githubusercontent.com/46965212/120806485-8b55f580-c564-11eb-943f-615d7ee0154e.png)



* Interface declarations
* Interface members
* Fully qualified interface member names
* Interface implementations

References:  
https://dotnettutorials.net/lesson/interface-c-sharp/  
https://www.w3schools.com/cs/cs_interface.asp  
https://www.tutorialsteacher.com/csharp/csharp-interface  
https://www.c-sharpcorner.com/blogs/multiple-inheritance-in-c-sharp-using-interfaces1  
