### C# Switch Statements  

In C#, Switch statement is a multiway branch statement. It provides an efficient way to transfer the execution to different parts of a code based on the value of the expression. The switch expression is of integer type such as int, char, byte, or short, or of an enumeration type, or of string type. The expression is checked for different cases and the one match is executed.    

**Why do we use Switch Statements instead of if-else statements?**  
We use a switch statement instead of if-else statements because if-else statement only works for a small number of logical evaluations of a value. If you use if-else statement for a larger number of possible conditions then, it takes more time to write and also become difficult to read.  

break statement is used to exit from the switch statement.
goto statement can be used to go to a different case of the switch statement.

![image](https://user-images.githubusercontent.com/46965212/118484444-daaec000-b734-11eb-8999-c4b5b3e27af4.png)

Example 1: Expression with integer  
https://dotnetfiddle.net/LbJpOA

Example 2: Expression with string  
https://dotnetfiddle.net/on5aZp

Example 3: Switch statement with grouped cases
https://dotnetfiddle.net/8yLXIw

Exercise:
Q> Redo Q8 to Q12 from section [C# Conditions and If Statements](https://github.com/brainchildservices/curriculum/wiki/Cif.md) using switch statement  
Q1: Write a program to take a weekday number from the user and accordingly print the day of the week.  
Test Data :  
Enter a weekday number: 5  
Expected Output :  
Its Thursday.  

Q2: Write a program to take a month number from the user and accordingly print the month of the year.  
Test Data :  
Enter a month number: 3  
Expected Output :  
Its March.  

Q3: Write a program that takes 2 numbers from the user. Next the user is asked to enter any of the arithmetic operator(+,-,*,/). Based on the arithmetic operator entered the user should be displayed the result of number1 operator number 2  
Test Data:  
Enter number 1: 10  
Enter number 2: 5  
Enter arithmetic operator: /  
Expected Output :  
The quotient of 10 divided by 5 is 2  

Q4: Write a program to enter month number and print number of days in month. (Use Switch statement with grouped cases)  
Test Data:  
Enter a number: 1  
Expected Output :  
31 days  

Q5: Write a program to create calculator using switch Statement  
Test Data:  
Enter first integer: 10  
Enter the operand (+, -, *, /): *  
Enter first integer: 20  
Expected Output :  
10 * 20=200  
