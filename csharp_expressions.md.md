- Csharp expressions
    - Expressions are constructed from operands and operators.
    - The operators of an expression indicate which operations to apply to the operands.
    - Examples of operators include +, -, *, /, and new. 
    - Examples of operands include literals, fields, local variables, and expressions.

    - An expression containing multiple operators 
        - the precedence of the operators controls the order in which the individual operators are evaluated
        - For example, the expression x + y * z is evaluated as x + (y * z) because the * operator has 
          higher precedence than the + operator.

    - C# provides a number of operators to perform arithmetic, logical, bitwise and shift operations and equality and order comparisons.

- EXPRESSION CLASSIFICATION 
   - A value: Every value has an associated type.
   - A variable: Every variable has an associated type, namely the declared type of the variable.
   - A namespace: An expression with this classification can only appear as the left hand side of a member_access (Member access). In any other context, an expression classified as a namespace causes a compile-time error.
   - A type: An expression with this classification can only appear as the left hand side of a member_access (Member access), or as an operand for the as operator (The as operator), the is operator (The is operator), or the typeof operator (The typeof operator). In any other context, an expression classified as a type causes a compile-time error.
   - A method group: which is a set of overloaded methods resulting from a member lookup (Member lookup). A method group may have an associated instance expression and an associated type argument list. When an instance method is invoked, the result of evaluating the instance expression becomes the instance represented by this (This access). A method group is permitted in an invocation_expression (Invocation expressions) , a delegate_creation_expression (Delegate creation expressions) and as the left hand side of an is operator, and can be implicitly converted to a compatible delegate type (Method group conversions). In any other context, an expression classified as a method group causes a compile-time error.

The final result of an expression is never a namespace, type, method group, or event access. 
Rather, as noted above, these categories of expressions are intermediate constructs that are only permitted in certain contexts.

- PRIMARY EXPRESSION
   - Primary expressions are the simple expressions which include the expressions composed by using operators.

                        example:

                        Math.Equals(....)

                        in the above example , we combined two primary expressions with '.' operator.

   -LINK for more- https://docs.microsoft.com/en-us/cpp/cpp/primary-expressions?view=msvc-160

- CONSTANT EXPRESSION 
   - Constant expressions are values determined solely at compile-time, including string concatenation of other constant expressions, arithmetic etc.
   - So for example "" is a constant expression, but String.Empty isn't.
   - String is the only reference type to support a non-null constant expression.

   - lINK: https://stackoverflow.com/questions/10445663/c-what-is-a-constant-expression


REF link-
   - https://docs.microsoft.com/en-us/dotnet/csharp/tour-of-csharp/program-building-blocks


- **C# Operator**

Operators are used to perform operations on variables and values.

https://dotnetfiddle.net/ksXJJo

**Basic Arithmetic Operators**

https://dotnetfiddle.net/UQEmab

**Increment and Decrement operator**

https://dotnetfiddle.net/czEXLi

**Difference between Increment and Decrement Operator**
https://dotnetfiddle.net/pzQRjz

**Assignment Operators**
https://dotnetfiddle.net/Nhops1

**Comparison Operators **
https://dotnetfiddle.net/kISXsB

**Logical Operators**
https://dotnetfiddle.net/ANhzwJ

**What is a C# expressions?**
An expression in C# is a combination of operands (variables, literals, method calls) and operators that can be evaluated to a single value.
   c=a+b;
   a,b,c are the operands.
   + _ operator

**What are Operators?**
Operators are symbols that are used to perform operations on operands. Operands may be variables and/or constants.
For example, in 2+3, + is an operator that is used to carry out addition operation, while 2 and 3 are operands.

**What are Unary operators?**
the unary operators operates on a single operand.
C# unary operators
Operator	Operator Name	         Description
+	        Unary Plus	        Leaves the sign of operand as it is
-	       Unary Minus	        Inverts the sign of operand
++	       Increment  	        Increment value by 1
--	       Decrement	                Decrement value by 1
!	   Logical Negation (Not)	Inverts the value of a boolean 

| Operator	| Operator Name	        | Description                        |
| --------------| ----------------------| -----------------------------------|
| +             | Unary Plus	        | Leaves the sign of operand as it is|
| -	        | Unary Minus           | Inverts the sign of operand        |
| ++            | Increment             | Increment value by 1               |
| --	        | Decrement	        | Decrement value by 1              |
| !             | Logical Negation (Not)| Inverts the value of a boolean     |

**What are Arithmetic operators?**
Arithmetic operators are used to perform arithmetic operations such as addition, subtraction, multiplication, division, Modulo.
Addition : 6 + 3 evaluates to 9
subtraction : 10 - 6 evaluates to 4
multiplication : 4 * 2 evaluates to 8
division : 10 / 5 evaluates to 2
Modulo (Remainder) : 16 % 3 evaluates to 1

**What are Logical operators?**
Logical operators are used to perform logical operation such as and, or. Logical operators operates on boolean expressions (true and false) and returns boolean values. Logical operators are used in decision making and loops.  
                                       **C# Logical operators**

+────────────+────────────+──────────+───────────+  
| Operand 1  | Operand 2  | OR (||)  | AND (&&)  |  
+────────────+────────────+──────────+───────────+  
| True       | True       | True     | True      |  
| True       | False      | True     | False     |  
| False      | True       | True     | False     |  
| False      | False      | False    | False     |  
+────────────+────────────+──────────+───────────+  


| Operand 1 | Operand 2 | OR (||) | AND (&&) |  
|:---------:|:---------:|:-------:|:--------:|   
| True      | True      | True    | True     |  
| True      | False     | True    | False    |  
| False     | True      | True    | False    |  
| False     | False     | False   | False    |  

                      

**What are Conditional logical operators?**

![](https://i.ibb.co/1LYHJWh/image-7.png)

**What is the difference between Post and Pre increment operator?**
![](https://i.ibb.co/4N9Gh94/image-6.png)

**What is Boolean expression?**
A Boolean expression is a C# expression that returns a Boolean value: True or False.  
```
int x = 10;
int y = 9;
Console.WriteLine(x > y);
```

**C# - Conditional Operator / Ternary Operator ?:**
https://www.youtube.com/watch?v=BAf6rB36v8I
C# includes a decision-making operator ?: which is called the conditional operator or ternary operator. It is the short form of the if else conditions.  

Syntax:  
`datatype variable= comparison_expression ? true_condtion : false_condtion;`  
https://dotnetfiddle.net/UkaQIj


**_Assignment_**:
* 1 Declare two double variables and assign values to them. Perform Basic Arithmetic Operations on the two numbers.
* 2 Declare an integer variable and assign value to it. Perform pre increment on the number. Print the result. Perform post increment on the same variable and print the result.
* 3 Declare an integer and assign value to it. Declare second integer and assign value to it using Pre decrement of first integer. Print the value of the second variable
* 4 Declare an integer and assign value to it. Declare another integer of assign value to it using Post decrement of first integer. Print the value of the second variable
* 5 Declare two integers x and y and assign values to them. Print true/false based on if x and y is between 20 and 100 using AND operator
* 6 Declare two integers x and y and assign values to them. Print true/false based on if x or y is a positive integer using OR operator
* 7 Declare an integer variable. Using Assignment Operators,  
Add 5 to the variable and store it to the same variable. Print ne w value of the variable.  
Subtract 15 from the variable and store it to the same variable. Print new value of the variable.  
Multiply variable by 5 and store it to the  same variable. Print ne w value of the variable.  
Divide variable by 5 and store it to the same variable. Print new value of the variable.  
Find the remainder when the variable is divided by 7 and store it to the same variable. Print new value of the variable.
* 8 Using ternary operator assign grade to a student. Declare an integer mark and assign value to it. If mark is more than 90, assign grade A otherwise assign grade B. Print the grade received
