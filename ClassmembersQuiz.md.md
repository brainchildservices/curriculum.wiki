1. ###  Define class members.
   * _Class members are members declared in the class and all those (excluding constructors and destructors) declared in all classes in its inheritance 
      hierarchy._
2. ### Define field.
   * _ Any variable that is declared directly inside a class is called a field._
3. ### Define method.
   * _A method is a group of statements that together perform a task._
4. ### Define access modifier.
   * _This determines the visibility of a variable or a method from another class._
5. ### Define void.
   * _If the method is not returning any values, then the return type is void._
6. ### Define method name.
   * _Method name is a unique identifier and it is case sensitive._
7. ### Define parameter list.
   * _Enclosed between parentheses, the parameters are used to pass and receive data from a method. Parameters are listed as_  <br>
       _DataType  variablaname_
8. ### Define method body.
   * _This contains the set of instructions needed to complete the required activity._
9. ### Define the various elements of the method 
    *  1.Access Modifier<br>
       2.Return type<br>
       3.Method name<br>
       4.Parameter list<br>
       5.Method body
10. ### If the method is not static ,say the method call.
       *  **objectname.Methodname(arguments);** 
11. ### If the method has a return type.Give the format how you call that method?
      *  **returntype variableName= object.MethodName(parameterValues);**
12. ### If the method has no return type.Give the format how you call that method?
      * **object.MethodName(parametervalues)**
13. ### When do you get the following error? Person.address' is inaccessible due to its protection level
      * _If we try to access a private field outside the class where it is declared, we would get this error._
14. ###  When do you get the following error?<br>
      "Cannot create an instance of the static class 'Person'"
     *  If we try to create an instance(object) of a static class.
15. ### Define the various access modifiers
     * **public:** The code is accessible for all classes<br>
       **private:** The code is only accessible within the same class<br>
       **protected:** The code is accessible within the same class, or in a class that is inherited from that class.<br>
       **internal:** The code is only accessible within its own assembly, but not from another assembly.<br>
       **protected internal:** The type or member can be accessed by any code in the assembly in which it's declared, or from within a derived class in 
         another assembly.<br>
       **private protected:** The type or member can be accessed only within its declaring assembly, by code in the same class or in a type that is 
         derived from that class.
16. ### Define property.
     * _A property is like a combination of a variable and a method, and it has two methods: a get and a set method:_<br>
           <access_modifier> <return_type> <property_name>  
            {  
             get { // body }<br>  
             set { // body } <br>
             }  
17. ### How to assign value to a property?
     * **ObjectName.PropertyName=somevalue;**
18. ### How to get the value of a property?
    * **ObjectName.PropertyName**
19. ### What is the use of property?
    * _Marking the class field public & exposing is a risky, as you will not have control what gets assigned & returned._
