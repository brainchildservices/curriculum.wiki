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










