### Constructors and Destructors   

**C# Constructors:**  
A constructor is a special method of the class that gets automatically invoked whenever an instance of the class is created.  
The advantage of a constructor is that it is called when an object of a class is created. It can be used to set initial values for fields.  
Constructor helps with saving time as we don't have to initialize fields separately and reduce the code.  
Example: We are creating a class Car without constructor and initializing the fields one by one after creating the object  
https://dotnetfiddle.net/LpV1wV   
In the second case, we will call the constructor and pass the value to fields so that we don't need to take the pain to initialize fields one by one. 

**Constructor syntax**  
A constructor is a method whose name is the same as the name of its class. Its method signature includes only the method name and its parameter list; **it does not include a return type**.  

Even if we don't explicitly create a constructor for a class,  the compiler will automatically create a default constructor of the class. The default constructor initializes all numeric fields in the class to zero and all string and object fields to null.  
Case1: Compiler created default constructor  
Eg: https://dotnetfiddle.net/LpV1wV  
Case2: Manually created default constructor   
Eg: https://dotnetfiddle.net/LpV1wV  

**Default Constructor in C#**  
A constructor which has no argument is known as default constructor. It is invoked at the time of creating object.  
Things inside the default constructor gets executed when the object is created.  
https://dotnetfiddle.net/LpV1wV  
All numeric fields in the class are initialized to zero and all string and object fields to null.  
https://dotnetfiddle.net/LpV1wV  

**Parameterized Constructor in C#**  
A constructor with at least one parameter is called a parameterized constructor. The advantage of a parameterized constructor is that you can initialize each instance of the class with a different value.  
Eg: https://dotnetfiddle.net/U4hAZE  

Eg: Case where more than one constructor exists. The constructors differ in the parameter list.

* Error:'Car' does not contain a constructor that takes 0 arguments  
If we create a parameter constructor, the default constructor is not created by the compiler at run time.  
https://dotnetfiddle.net/iIfsKM  




