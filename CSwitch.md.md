### C# Switch Statements  

In C#, Switch statement is a multiway branch statement. It provides an efficient way to transfer the execution to different parts of a code based on the value of the expression. The switch expression is of integer type such as int, char, byte, or short, or of an enumeration type, or of string type. The expression is checked for different cases and the one match is executed.    

**Why do we use Switch Statements instead of if-else statements?**  
We use a switch statement instead of if-else statements because if-else statement only works for a small number of logical evaluations of a value. If you use if-else statement for a larger number of possible conditions then, it takes more time to write and also become difficult to read.  

break statement is used to exit from the switch statement.
goto statement can be used to go to a different case of the switch statement.

Example 1: Expression with integer  
https://dotnetfiddle.net/LbJpOA

Example 2: Expression with string  
https://dotnetfiddle.net/on5aZp

Example 2: When same case can have multiple answers  
https://dotnetfiddle.net/8yLXIw
