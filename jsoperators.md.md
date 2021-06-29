## Slide 1

# What is Operators?**

In JavaScript, an operator is a special symbol used to perform operations on operands (values and variables).

For example,

    2 + 3; // 5

Here `+` is an operator that performs addition, and `2` and `3` are operands.

***

## Slide 2

## Different Types of JavaScript Operator

   1. Assignment Operators
   1. Arithmetic Operators
   1. Comparison Operators
   1. Logical Operators
   1. Bitwise Operators
   1. String Operators
   1. Other Operators

***

## Slide 3

1. JavaScript Assignment Operators

  Assignment operators are used to assign values to variables. For example,

    const x = 5;

  Here, the `=` operator is used to assign value `5` to variable `x`.

Here's a list of commonly used assignment operators:

![image](https://user-images.githubusercontent.com/67912894/118791811-b37efc80-b8b4-11eb-921b-0d8ddaa1285d.png)

    Note: The commonly used assignment operator is `=`. You will understand other assignment operators such as `+=`, `-=`, `*=` etc.
           once we learn arithmetic operators.

***

## Slide 4

2. JavaScript Arithmetic Operators

  Arithmetic operators are used to perform arithmetic calculations. For example,

    const number = 3 + 5; // output :- 8

  Here, the `+` operator is used to add two operands.

  Here's a list of Comparison Operators:

![image](https://user-images.githubusercontent.com/67912894/118792341-33a56200-b8b5-11eb-8219-206155cb3b09.png)

  Example 1: Arithmetic operators in JavaScript

    let x = 5;
    let y = 3;
    //Addition
    console.log('x + y = ', x + y);  // 8

    //subtraction
    console.log('x - y = ', x - y);  // 2

    //multiplication
    console.log('x * y = ', x * y);  // 15

    //division
    console.log('x / y = ', x / y);  // 1.6666666666666667

    //remainder
    console.log('x % y = ', x % y);   // 2

    //increment
    console.log('++x = ', ++x); // x is now 6
    console.log('x++ = ', x++); // prints 6 and then increased to 7
    console.log('x = ', x);     // 7

    //decrement
    console.log('--x = ', --x); // x is now 6
    console.log('x-- = ', x--); // prints 6 and then decreased to 5
    console.log('x = ', x);     // 5
   
***

## Slide 4

3. JavaScript Comparison Operators

      Comparison operators **compare** two values and return a boolean value, either `true` or `false`. For example,

       const a = 5, b = 2;
       console.log(a>b); //True

  Here, the comparison operator `>` is used to compare whether `a` is greater than `b`.

  Here's a list of Comparison Operators:

![image](https://user-images.githubusercontent.com/67912894/118794971-bc250200-b8b7-11eb-8853-b70a1c264f76.png)

## Slide 4 DownWards

Example 2: Comparison operators in JavaScript

    //equal operator
    console.log(3 != 2); // true
    console.log(2 == '2'); // true

    // not equal operator
    console.log(2 == 2); // true
    console.log('hello' != 'Hello'); // true

    // strict equal operator
    console.log(2 === 2); // true
    console.log(2 === '2'); // false

    // strict not equal operator
    console.log(2 !== '2'); // true
    console.log(2 !== 2); // false

***
## Slide 5

4. JavaScript Logical Operators

  Logical operators perform logical operations and return a boolean value, either true or false. For example,

       const x = 5, y = 3;
       (x < 6) && (y < 5); // true

  Here, `&&` is the logical operator AND. Since both `x < 6` and `y < 5` are `true`, the result is `true`.

  Here's a list of Logical Operators:

  ![image](https://user-images.githubusercontent.com/67912894/118797192-f2638100-b8b9-11eb-810e-180894b9cb94.png)

  Example 3: Logical Operators in JavaScript

       // logical AND
       console.log(true && true); // true
       console.log(true && false); // false

       // logical OR
       console.log(true || false); // true

       // logical NOT
       console.log(!true); // false

   Logical operators are used in decision making and loops. You will learn about the use of logical operators in detail in later tutorials.

***

## Slide 6

5. JavaScript Bitwise Operators

  Bitwise operators perform operations on binary representations of numbers.

  ![image](https://user-images.githubusercontent.com/67912894/118798219-0491ef00-b8bb-11eb-98d8-fac098288ef2.png)

  Bitwise operators are rarely used in everyday programming.

***

## Slide 7

6. **JavaScript String Operators**

  In JavaScript, you can also use the `+` operator to concatenate (join) two or more strings.

  Example 4: String operators in JavaScript

       // concatenation operator
       console.log('hello' + 'world');

       let a = 'JavaScript';
       
       a += ' tutorial';  // a = a + ' tutorial';
       console.log(a);

  **Output**

       helloworld
       JavaScript tutorial

***

## Slide 8

7. Other JavaScript Operators

  Here's a list of other operators available in JavaScript. You will learn about these operators in later tutorials.
  
  ![image](https://user-images.githubusercontent.com/67912894/118798935-d19c2b00-b8bb-11eb-8aff-3d4e28dae9da.png)

***