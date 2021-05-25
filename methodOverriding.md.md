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

Case 5:
https://dotnetfiddle.net/E4j87u

What are differences in creating an object like Child C=new Child(); and Parent C=new Child(); ?  

When do we use Parent C=new Child()?

What is Upcasting?

What happens when derived class and base class has same member name?

What does the new keyword do?

What is method hiding?

What does the base keyword do?

What is method overloading?

https://www.interviewsansar.com/up-casting-and-down-casting-in-csharp-interview-qa/
https://www.c-sharpcorner.com/article/polymorphism-up-casting-and-down-casting/
https://www.geeksforgeeks.org/method-hiding-in-c-sharp/
https://www.geeksforgeeks.org/difference-between-method-overriding-and-method-hiding-in-c-sharp/
https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/knowing-when-to-use-override-and-new-keywords

