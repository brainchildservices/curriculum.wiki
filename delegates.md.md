### Delegates  
A delegate is a type safe function pointer.

The delegate is a reference type data type that defines the method signature. 

A delegate holds the reference to a method and then calls the method for execution.

**Why do we need delegates in C#?**  
We have seen that we can pass objects to method parameters. 
In the same way, programmers often needs to pass a method as a parameter of other methods. For this purpose we create and use delegates.  

There are three steps involved while working with delegates:

1. Declare a delegate
2. Set a target method
3. Invoke a delegate

One good way of understanding delegates is by thinking of a delegate as something that gives a name to a method signature.  

**1. Declare a delegate**  
![image](https://user-images.githubusercontent.com/46965212/122509907-3913da80-d022-11eb-96f4-2f5e23996c99.png)  
The process of declaring a delegate is simple, we just need to add the delegate keyword to the method signature that includes the return type as well.  
Copy the method signature line, add the keyword **delegate** before the return type and put semicolon at the end of the statement.   
Exclude the static keyword in delegate declaration even if the method is static.  
https://dotnetfiddle.net/iBWial  
Example1:  
https://dotnetfiddle.net/Fxaa41  
Example2: 
https://dotnetfiddle.net/vRmFeE  
Example3:  
https://dotnetfiddle.net/1Cvj3X  

A delegate is a class that encapsulates a method signature.  

**2. Set a target method**   
In this stage, we create an instance of the delegate declared in step 1 and we pass the name of the target method as parameter to the constructor.
This is similar to creating an instance of a class. But here we have to pass a method as the constructor parameter. The method passed must have the same signature as the signature of the delegate.  
The instance of a class is called an object, while instance of a delegate is called a delegate itself.  
Example1:  
https://dotnetfiddle.net/J76PTe  
Example2: 
https://dotnetfiddle.net/qaMg2k  
Example3:  
https://dotnetfiddle.net/iTlajB

**3. Invoke a delegate** 
In the third step, we call the target method. The target method can be invoked in 2 ways:
1. Using the () operator or  
2. Using the Invoke() method
Example1:  
https://dotnetfiddle.net/DIitNI  
Example2: 
https://dotnetfiddle.net/vyS0VR    
Example3:  
https://dotnetfiddle.net/PaUx2M  


Most often Delegates are declared outside the classes just under the namespace/

**// Delegates declared outside the class, ie under the namespace**  
https://dotnetfiddle.net/1dMgvs  

**//When delegate is declared in the class where it is called**  
In this case 
https://dotnetfiddle.net/PwOl5s  

**Passing a Delegate to a method**  
https://dotnetfiddle.net/KZDcFZ  

**Uses of Delegates:**  
1. Type safety during method calls
2. Helps with encapsulation of methods

**SOME FACTS ABOUT DELEGATES**
1. Delegates are reference type but instead of referencing objects it reference methods.
2. Delegates have no method body.
3. Delegates are type-safe, object-oriented and secure.
4. A Delegate is a function pointer that allows you to reference a method.
5. Delegates encapsulate methods.
6. A Function that is added to delegates must have same return type and same signature as delegate.  


References:  
https://www.c-sharpcorner.com/UploadFile/puranindia/C-Sharp-net-delegates-and-events/  
https://www.geeksforgeeks.org/c-sharp-delegates/  
https://www.tutorialsteacher.com/csharp/csharp-delegates  
https://www.youtube.com/watch?v=D8PyJyI4kb4  
https://www.youtube.com/watch?v=ifbYA8hyvjc  
https://www.codesdope.com/course/c-sharp-delegate/  