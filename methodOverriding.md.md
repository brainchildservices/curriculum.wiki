### C# Method Overriding

**_Case 1_**
: Base class has Method1 and Derived class Method2
https://dotnetfiddle.net/aYNCBv  
Base class and Derived class has two different methods and we try to access each method using 3 objects created: Following are the points we can notice.  
1. Base class object of type base class can access members in the base class
2. Derived class object of type derived class can access members of both base class and derived class(also depends on access modifiers)
3. Derived class object of type base class can access only the members of the base class.  
4. **Derived class object of type base class points to the Method1 of the base class**

_**Case2**_: Base class has Method1 and Derived class has Method1 and Method2  
https://dotnetfiddle.net/peUY0S  
Following are the points we can notice.  
1. Base class object of type base class can access members in the base class
2. Derived class object of type derived class can access members of both base class and derived class(also depends on access modifiers)
3. Derived class object of type base class can access only the members of the base class.  
4. We got a warning message on Method1 of Derived class: Method1 of base class hides the Method1 of the derived class.
5. **Derived class object of type derived class points to the Method1 of the derived class.**
6. Derived class object of type base class points to the Method1 of the base class

_**Case3**_: Base class has Method1 and Derived class has Method1 and Method2  with new keyword to Method1 of derived class(Method Hiding)  
https://dotnetfiddle.net/1riUAF  
Following are the points we can notice.  
1. Base class object of type base class can access members in the base class
2. Derived class object of type derived class can access members of both base class and derived class(also depends on access modifiers)
3. Derived class object of type base class can access only the members of the base class.  
4. Derived class object of type derived class points to the Method1 of the derived class.
5. Derived class object of type base class points to the Method1 of the base class
6. The only change we can notice is that the warning message is gone from case 2. **So it means that in case 2, the system was automatically hiding the Method1 of Base class.**

_**Case4**_: Base class has Method1 and Derived class has Method1 and Method2  with virtual keyword to Method1 of base class and override keyword to Method1 of Derived class.(Method Overriding)  
https://dotnetfiddle.net/9F3sU3  
Following are the points we can notice.  
1. Base class object of type base class can access members in the base class
2. Derived class object of type derived class can access members of both base class and derived class(also depends on access modifiers)
3. **Derived class object of type base class can access the overridden member of the base class.**  
4. Derived class object of type derived class points to the Method1 of the base class.
5. **Derived class object of type base class points to the Method1 of the derived class**

_**Using var to initialize a class:**_  
var can be used to initialize an object that would let the compiler decide what type to be assigned for the object.
Learn more about var on another section.  
When we are creating an object of type var for a derived class, the object would behave just like it is of type derived type.Like,  
* It would be able to access the methods of both a derived class and base class,
* It would be able to access the methods of the derived class
* If there is a method that is overridden, the object would point to the method in the derived class.  
https://dotnetfiddle.net/qwJjIQ

What do you do if you have to access an overridden member in a derived class?
We can access the overridden member using the base keyword.  
When we call an overridden method in the derived class, it will call the method in the derived class. Here inside Method 3, we are calling Method1. The call goes to Method1 of the derived class.  
https://dotnetfiddle.net/9F3sU3#  
Putting base.Method1 will make the compiler call the Method1 in base class rather than the derived class.

A practical example of method overloading
https://dotnetfiddle.net/RF3c37





What are differences in creating an object like Child C=new Child(); and Parent C=new Child(); ?  

When do we use Parent C=new Child()?
When you compile your program the reference variable of the base class gets memory and the compiler checks all the methods in that class. So it checks all the base class methods but not the child class methods. Now at runtime when the object is created, only checked methods can run. In case a method is overridden in the child class that function runs. Child class other functions aren't run because the compiler hasn't recognized them at the compile time.
runtime polymorphism

What is Upcasting?

What happens when the derived class and base class has the same member name?

What does the new keyword do?

What is method hiding?

What does the base keyword do?
Base keyword is used to access the members of the base class in the derived class that have been overridden or hidden

What is method overloading?

https://www.interviewsansar.com/up-casting-and-down-casting-in-csharp-interview-qa/
https://www.c-sharpcorner.com/article/polymorphism-up-casting-and-down-casting/
https://www.geeksforgeeks.org/method-hiding-in-c-sharp/
https://www.geeksforgeeks.org/difference-between-method-overriding-and-method-hiding-in-c-sharp/
https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/knowing-when-to-use-override-and-new-keywords

