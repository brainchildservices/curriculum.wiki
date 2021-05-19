* What is Operators?

   Operator in Java is a symbol which is used to perform operations. There are many types of operators in Java which are given below:

   ![image](https://user-images.githubusercontent.com/67912894/118758820-620f4700-b88d-11eb-9ad5-9c07493050e9.png)

     1. **Java Unary Operator.**

        The Java unary operators require only one operand. Unary operators are used to perform various operations i.e.:
         * incrementing/decrementing a value by one.
         * negating an expression.
         * inverting the value of a boolean.

      * Java Unary Operator Example: ++ and --

        <script>
        var x=10;  
        document.write(x++);//10 (11)  
        document.write(++x);//12  
        document.write(x--);//12 (11) 
        document.write(--x);//10  
        </script>

      * Java Unary Operator Example 2 : ~ and !

        <script>
        var x=10;   
        var b=ture;
        document.write(~x); //-11 (minus of total positive value which starts from 0) 
        document.write(!b); //false (opposite of boolean value)   
        </script>

     2. **Java Arithmetic Operator.**

        Java arithmetic operators are used to perform addition, subtraction, multiplication, and division. They act as basic mathematical operations.

      * Java Arithmetic Operator Example: ++ and --

        <script>
        var num1=10;  
        var num2=5; 
        document.write(a + b); //15 (5 + 5 = 10)  
        document.write(a - b); //5 (10 - 5 = 0) 
        document.write(a * b); //50 (10 * 5 = 25) 
        document.write(a / b); //2 (10 / 5 = 0) 
        document.write(a % b); //0 (10 % 5 = 0) 
        </script>
        

     3. **Java Left Shift Operator**

        The Java left shift operator << is used to shift all of the bits in a value to the left side of a specified number of times.

      * Java Left Shift Operator Example: <<

        document.write(10<<2); //output - 40 (10*2^2 = 10*4)  
        document.write(10<<3); //output - 80 (10*2^3 = 10*8)  
        document.write(20<<2); //output - 80 (20*2^2 = 20*4) 

        
     3. **Java Right Shift Operator**

        The Java right shift operator >> is used to move left operands value to right by the number of bits specified by the right operand.

      * Java Right Shift Operator Example: >>

        document.write(10>>2); //output - 10/2^2=10/4= 2 
        document.write(10>>3); //output - 10/2^2=10/4= 2 
        document.write(20>>2); //output - 20/2^3=20/8= 2  


      * Java Shift Operator Example: >> and >>>

        //For positive number, >> and >>> works same  

        document.write(20>>2); //output - 20/2^2=20/4= 5 
        document.write(20>>>2); //output - 20/2^2=20/4= 5

        //For negative number, >>> changes parity bit (MSB) to 0  
        document.write(-20>>2); //output - -20/2^2=-20/4= -5 
        document.write(-20>>>2); //output - 1073741819


     4. **Java Assignment Operator**

        * Java assignment operator is one of the most common operator. It is used to assign the value on its right to the operand on its left.

      * Java Assignment Operator Example

        var num1=10;  
        var num2=20; 
        var num3=30;  
        var num4=40; 
        num1+ = 4; // num1 = num1 + 4 (10 + 4)= 14
        num2- = 4; // num2 = num2 - 4 (20 - 4)= 16
        num3* = 4; // num3 = num3 * 4 (30 * 4)= 120
        num4/ = 4; // num4 = num2 / 4 (40 / 4)= 10
        document.write(num1); //Output - 14
        document.write(num2); //Output - 16
        document.write(num3); //Output - 120
        document.write(num4); //Output - 10

