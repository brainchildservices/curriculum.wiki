### Abstraction  

Data abstraction is the process of hiding certain details and showing only essential information to the user.
Abstraction can be achieved with either abstract classes or interfaces. 

**What is an abstract class?**  
* A class that is declared by using the keyword abstract is called an abstract class.  
https://dotnetfiddle.net/Q3u5Wc  

* An abstract class in C# provides only a blueprint and does not contain the implementation of the class members.  
https://dotnetfiddle.net/1yhHuG  
Without abstract keyword we won't be able to declare a Method without body as we would get the **error**: _must declare a body because it is not marked abstract, extern, or partial_  
https://dotnetfiddle.net/Quzj6L

* An abstract class can contain both abstract methods and non-abstract (concrete) methods.  
https://dotnetfiddle.net/e4kxTo  

* If any class contains abstract methods then it must be declared by using the keyword abstract.  
If the class has abstract method and if we don't declare the class as abstract, we would get the **error:** _'Animal.Walk()' is abstract but it is contained in non-abstract class 'Animal_
https://dotnetfiddle.net/HtR3mO  (Error)

* All abstract members of a class must be implemented by its derived classes.  
https://dotnetfiddle.net/SuhXoS  (Error: Only one method is implemented)  
https://dotnetfiddle.net/fkrfb8  (Error: Signature of the implemented method doesn't match the abstract method)  
https://dotnetfiddle.net/Tx0X3c  (The correct way)

* An abstract class cannot be instantiated directly  
https://dotnetfiddle.net/x836zj  (**Error**: _Cannot create an instance of the abstract class or interface 'Animal'_)
We need to create an object of the derived class


**Abstract Method:** A method which is declared abstract, has no “body” and declared inside an abstract class. An abstract method must be implemented in all non-abstract classes using the override keyword.  

* Q1. When to use the abstract method in C#?  
Abstract methods are usually declared where two or more subclasses are expected to fulfill a similar role in a different manner.  
https://dotnetfiddle.net/jo23Ib  

* Q2. Why abstract class can not be instantiated?  
Because it is not fully implemented the class as its abstract methods cannot be executed.  

* Q3. Who will provide the implementation (body) for abstract methods?  
Implementation of the abstract method will be provided in the subclass which inherits the abstract class.

*Q4. Can we declare an abstract method as sealed?  
No, because it should be allowed to override in subclasses.  

*Q5. Can we declare an abstract method as private?  
No, because it should be inherited to subclasses  

References:  
https://www.geeksforgeeks.org/c-sharp-abstract-classes/  
https://www.c-sharpcorner.com/UploadFile/0c1bb2/using-abstract-class-in-C-Sharp/  
https://dotnettutorials.net/lesson/abstract-class-abstract-methods-csharp/  
https://www.w3schools.com/cs/cs_abstract.asp  











