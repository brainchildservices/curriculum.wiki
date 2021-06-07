### Using Objects as Parameters in C#  

Q1: Write a class Employee that has a method that takes employee details like, first name, last name, middle name, age, address, weight and height as parameters and makes a meaningful sentence using the parameters which gets printed.  Use the method to print the details of 4 employees in the Main method.  
https://dotnetfiddle.net/8fYYjb
Look at the length of the parameter list of method Print which affects the  readability of the program.

Q2: There was a requirement that asked to include the salary to the details of the Employee.
No of changes required:
1. Had to add additional parameter to the Print method in class Employee which caused all the previous method calls in Main method to error out.  
2. Had to update the print statement inside the Console.WriteLine.  
3. Had to update every individual method call in Main Method.  

https://dotnetfiddle.net/3jcoEd
