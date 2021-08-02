1. ### What is an abstract class?
    * A class that is declared by using the keyword abstract is called an abstract class.An abstract class in C# provides only a blueprint and does not 
       contain the implementation of the class members.
2. ### What is the use of abstract class?
    * Abstract classes cannot be instantiated and are designed to be subclassed. They are used to provide some common functionality across a set of related 
       classes while also allowing default method implementations.
3. ### What is an abstract method?
    * A method which is declared abstract, has no “body” and declared inside an abstract class.
4. ### When to use the abstract method in C#?
    * Abstract methods are usually declared where two or more subclasses are expected to fulfill a similar role in a different manner.
5. ### Why abstract class cannot be instantiated?
    * Because it is not fully implemented the class as its abstract methods cannot be executed.
6. ### Who will provide the implementation (body) for abstract methods?
    * Implementation of the abstract method will be provided in the subclass which inherits the abstract class.
7. ### Can we declare an abstract method as sealed?
    * No, because it should be allowed to override in subclasses.
8. ###  Can we declare an abstract method as private?
   * No, because it should be inherited to subclasses
9. ### What is a interface?
   * An interface is declared by using the interface keyword. It provides total abstraction; means all the methods in an interface are declared with the 
      empty body, and all the fields are public, static and final by default.
10. ### When will a C# compiler give a compile-time error "The modifier 'public/private/protected' is not valid for this item.". 
    * If you use an access modifier in an interface, then the C# compiler will give a compile-time error "The modifier 'public/private/protected' is not 
      valid for this item.
11. ###  What is the need of interface when we have the abstract class to define abstract methods?
    *  * To achieve security - hide certain details and only show the important details of an object (interface).
        *  C# does not support "multiple inheritance" (a class can only inherit from one base class). However, it can be achieved with interfaces, 
           because the class can implement multiple interfaces. Note: To implement multiple interfaces, separate them with a comma
12. ### How interface is different from a class?
    * An interface is different from a class in the following ways:
      _We cannot instantiate an interface._<br>
      _An interface does not contain any constructor or data fields or destructor, etc._<br>
      _All of the methods of an interface are abstract and public by default._<br>
      _An interface is not extended by a class; it is implemented by a class._<br>
      _An interface can extend multiple interfaces._
13. ### What are the similarities between the interface and abstract class?
    * An interface is similar to an abstract class in the following ways<br>
       _Both interface and the abstract class cannot be instantiated means we cannot create the object._<br>
       _But we can create a reference variable for both interface and abstract class._<br>
       _The subclass should implement all abstract methods._<br>
       _Both cannot be declared as sealed._



