### C# Properties

The meaning of Encapsulation is to make sure that "sensitive" data is hidden from users. To achieve this, We have two options:

1. Declare fields/variables as private
2. Provide public get and set methods, through properties, to access and update the value of a private field

A property is like a combination of a variable and a method, and it has two methods: a get and a set method:

_How to create a property?_
1. Declare the field as private
2. Copy the private field. Change private to public
3. Change the first letter of the variable to Capital and then put curlybraces {}
4. Write get method
 `get {return variablename;}     // read`
5. Write set method
` set { variablename=value;}	//write`
6. If no set -->Its a read only property
7. If no get -->Its a write only property

How to assign value to a property?  
ObjectName.PropertyName=somevalue;  

How to get the value of a property?  
ObjectName.PropertyName  

What is a property?
what is the use of property?
What is encapsulation?
What is a read property?
What is a write property?
What is read and write property?