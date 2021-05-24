### C# Inheritance  

What is Inheritance?  

Inheritance is one of the major pillars of object-oriented programming  
Inheritance is a mechanism by which a new class is derived from an existing one. The new class, which is being created is called as a derived class(child class) and the class from which it is derived is called a base class (Parent class).  
To inherit from a class, use the: symbol.  

The inheritance means to receive the properties of an already existing class. 

Eg1: https://dotnetfiddle.net/DmroUg
Here we are creating a class of Person and then using inheritance to derive class Employee from Person. Employee gets all the members of class Person.
Employee class has additional details like employee Id.  
In the Main method, we have create an object of class Employee. Assigned values to it. Using the same object we can print both the Employee details. If we need only the Personal details, we can use the same object to print the Personal details alone of the Person.

Eg2: https://dotnetfiddle.net/pFDdn5
We are doing the same program without using inheritance:
In this case, for the same person, we will have to assign his values both in Person object as well as Employee object. So we would need to create two separate objects for both Employee as well as Person


What are derived-class : base-class?  
types of inheritance -  single, Hierarchical etc  
What is the use of Inheritance?  
The use of sealed keyword.  
The use of new keyword  
Creating object of child class with parent type Vs Creating object of child class with child type  
Use of virtual  
Method Over-riding  


References:  
https://www.c-sharpcorner.com/article/overview-of-inheritance-in-c-sharp/ 
https://www.w3schools.com/cs/cs_inheritance.asp  
https://www.geeksforgeeks.org/c-sharp-inheritance/  
https://www.c-sharpcorner.com/UploadFile/0c1bb2/types-of-inheritance-in-C-Sharp/  
https://www.c-sharpcorner.com/UploadFile/9582c9/inheritance-with-example-in-C-Sharp/  
https://www.c-sharpcorner.com/UploadFile/e06010/playing-with-inheritance-in-C-Sharp-net/  
https://www.c-sharpcorner.com/article/overview-of-inheritance-in-c-sharp/  
https://docs.google.com/document/d/1GORN4Vz00hJH5esOHpAPrl9tALIfn4tIdH8qPB7yEnI/edit?usp=sharing
 
