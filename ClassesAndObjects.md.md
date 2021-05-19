### C# Classes And Objects 

![image](https://user-images.githubusercontent.com/46965212/118774035-094aa900-b8a3-11eb-85c2-c77f1de4aa8f.png)

A class is a template for objects, and an object is an instance of a class.

Eg: An animal is a class. The different types of animals like cat, dog, etc are the objects of the class animal.

![image](https://user-images.githubusercontent.com/46965212/118788652-a01e6200-b8b1-11eb-80ba-01b4621068ec.png)

A class declaration consists of a class header and body. The class header includes attributes, modifiers, and the class keyword. The class body encapsulates the members of the class, which are the data members and member functions. 

_The syntax of a class declaration is as follows:_  
**Attributes Accessibility_modifiers class NameofClass**  
**{**  
**body of class containing data members and member functions**  
**}**  

_Attributes can be public, private, etc_  
_Accessibility_modifiers can be static, abstract, sealed, etc_  


***

Eg1:  
public static class Animal  
{  
body of the class  
}  

***

***

Eg2:  
public class Car  
{  
body of the class  
}  

***

A class will not occupy any memory space. Hence to work with the data represented by the class you must create a variable for the class, that is called an object.  

When an object is created without the new operator, memory will not be allocated in the heap, in other words, an instance will not be created and the object in the stack contains the value null.



