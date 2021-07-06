## Slide 1

# C# Class Members

Class members are members declared in the class and all those (excluding constructors and destructors) declared in all classes in its inheritance hierarchy.

Some of the class members are: 
1. Constants representing constant values  

       class Calendar  
       { 
           public const int Months = 12;  
       }  

Here Month is an integer constant which is assigned value 12. Since its declared as const. The value of the Months never changes.  

## Slide 2

2. Fields representing variables: Any variable that is declared directly inside a class is called a field.  

       class Students  
       {  
           public string name;  
           public int rollNo; 
       } 

3. Methods providing services like calculation or other actions on its members: [Methods](https://github.com/brainchildservices/curriculum/wiki/methods.md)
     
4. Properties that define the class features and include actions to fetch and modify them. [Properties](https://github.com/brainchildservices/curriculum/wiki/properties.md)

## Slide 4

Exercise:  
Q1. Create a class Human. Inside class Human declare a string field name & ethnicity, declare a constant legs of type integer.Assign values after creating the object.  
Q2. Create a class Mountains. Inside class Mountains, declare fields string location, integer height.Assign values after creating the object  
Q3. Create a class Fruits. Inside class Fruits declare fields name, price, color.Assign values after creating the object  