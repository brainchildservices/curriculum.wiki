### ‘this’ keyword in C#  

In C#, ‘this’ keyword is used to refer to instance members of the current class from within an instance method or a constructor.  

1. **To distinguish the method parameters from the class fields when they have the same name.**
Case1: We have a class Student with fields stuName and stuAge. We have a method Scan that has two parameters name and age which are stored to stuName and stuAge fields of the class. Then there is a Print method that print the student details. Everything works and there are no issues.  
https://dotnetfiddle.net/nZjQ8S  
Case2: The same situation as above except that the field names are name and age. Here the fields of the class and the parameters of the method have the same name.We get a warning message :"_Assignment made to same variable._". And if we run the program we could see that the assignment operation was not done correctly and we don't get the output we intended to.  
https://dotnetfiddle.net/u7RnLN
This is where we need the this keyword. We can add the "**this.**" keyword to the field variable names: name and age to make sure that we are able to achieve what we need. That is to save the value of method parameter to the filed variables.  
https://dotnetfiddle.net/rya6pF  

2. 

