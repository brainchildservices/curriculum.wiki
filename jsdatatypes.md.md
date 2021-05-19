  **JavaScript Data Types**
  
  Data types are a particular type of data item that determines what operations can be applied to them. Once a variable is assigned a data type it can be 
  used for computations in the program. There are different types of data that we can use in a JavaScript program. For example,

     const x = 5;
     const y = "Hello";

  Here,
  
  * `5` is an integer data.
  * `"Hello"` is a string data.

***

  **Different ways/types to Use Datatypes**

  There are eight basic data types in JavaScript. They are:

  ![image](https://user-images.githubusercontent.com/67912894/118800551-a9adc700-b8bd-11eb-8b9b-5c940fc5e830.png)

  Here, all data types except `Object` are primitive data types, whereas `Object` is non-primitive.


![image](https://user-images.githubusercontent.com/67912894/118803994-bb916900-b8c1-11eb-9812-ca1dd98ba35e.png)

_Note: The Object data type (non-primitive type) can store collections of data, whereas primitive data type can only store a single data._

***

  1. JavaScript String

  Strings are used to store data that involves characters, like names or addresses. You can perform operations like string concatenation, in JavaScript. 
  Strings are written with quotes. We can use single or double quotes. `String` is used to store text. In JavaScript, strings are surrounded 
  by quotes:

  * Single quotes: 'Hello'
  * Double quotes: "Hello"
  * Backticks: `Hello`

For example,

     //strings example
     const name = 'ram';
     const name1 = "hari";
     const result = `The names are ${name} and ${name1}`;

  Single quotes and double quotes are practically the same and you can use either of them.

Wrong Syntax Example

    var str = Hello;
    var str2 = 'Single quotes are ok too';
    var phrase = str + " " + str2; //concatenation of strings 
    document.write(phrase)

  Backticks are generally used when you need to include variables or expressions into a string. This is done by wrapping variables or expressions with 
  `${variable or expression}` as shown above.

  You will learn about the use of backticks in the JavaScript String tutorial.

***

  2.  JavaScript Number

  `Number` type stands for both `integers` and floating `points`. Many mathematical operations are carried out using these numbers. `Number` represents 
  `integer` and `floating` numbers (decimals and exponentials). For example,

     const number1 = 3;
     const number2 = 3.433;
     const number3 = 3e5 // 3 * 10^5

  A number type can also be `+Infinity`, `-Infinity`, and `NaN` (not a number). For example,

     const number1 = 3/0;
     console.log(number1); // Infinity

     const number2 = -3/0;
     console.log(number2); // -Infinity

     // strings can't be divided by numbers
     const number3 = "abc"/3; 
     console.log(number3);  // NaN


Wrong Syntax Example

     const x1 = "34.00";// In quotes, represents as strings, not a number
     const x2 = "34";//In quotes, represents as strings, not a number

***

  3. JavaScript BigInt

  In JavaScript, `Number` type can only represent numbers less than **(253 - 1)** and more than **-(253 - 1)**. However, if you need to use a larger 
  number than that, you can use the `BigInt `data type.

  A `BigInt` number is created by appending n to the end of an integer. For example,

     // BigInt value
     const value1 = 900719925124740998n;

     // Adding two big integers
     const result1 = value1 + 1n;
     console.log(result1); // "900719925124740999n"

     const value2 = 900719925124740998n;

     // Error! BitInt and number cannot be added
     const result2 = value2 + 1; 
     console.log(result2); // BigInt value
     const value1 = 900719925124740998n;

     // Adding two big integers
     const result1 = value1 + 1n;
     console.log(result1); // "900719925124740999n"

     const value2 = 900719925124740998n;

     Wrong Syntax Example

     // Error! BitInt and number cannot be added
     const result2 = value2 + 1; 
     console.log(result2); 

  _**Output**_

     900719925124740999n
     Uncaught TypeError: Cannot mix BigInt and other types

   _Note: BigInt was introduced in the newer version of JavaScript and is not supported by many browsers including Safari_

***

  4. JavaScript Boolean

  This data type represents logical entities. `Boolean` represents one of two values: `true` or `false`. This type is usually used to check if something 
  is correct or incorrect.
  For example,

    const dataChecked = true;
    const valueCounted  = false;

Example 

    var x = 5;
    var y = 5;
    var z = 6;
    (x == y)       // Returns true
    (x == z)       // Returns false


Wrong Syntax Example

     var x = 5;
     var y = 5;
     var z = 6;var x = 5;
     var y = 5;
     var z = 6;
     (x == y)       // Returns true
     (x == z)       // Returns false
 

***

  5. JavaScript undefined

  The `undefined` data type represents value that is not assigned. If a variable is declared but the value is not assigned, then the value of that 
  variable will be `undefined`. An undefined value is very similar to null value as it also makes a type of its own. The meaning of undefined is “value 
  is not assigned”. For example,

     let name;
     document.write("Name is " + name); //age is a undefined

  It is also possible to explicitly assign a variable value undefined. For example,

     let name = undefined;
     document.write("Name is " + name); //age is a undefined

 _Note: It is recommended not to explicitly assign undefined to a variable. Usually, null is used to assign 'unknown' or 'empty' value to a variable._

Wrong Syntax Example

     var age = 30; //we assigned a value
     document.write("age is " + age);
     //Output
     //age is 30 ,not a undefined value as it is assigned


***

  6. JavaScript null

  In JavaScript, A null value is used to declare a variable as empty, or as a variable with an unknown value. For example,
  
     var age= null; 
     document.write("age is " + age); //age is null 

Wrong Syntax Example

    var age = 30; //we assigned a value
    document.write("age is " + age);
    //Output
    //age is 30 ,not a null value as it is assigned

  The code above suggests that the `number` variable is empty.

  _Note: null is not the same as NULL or Null._

***

  7. JavaScript Symbol

  This data type was introduced in a newer version of JavaScript (from ES2015).

  A value having the data type `Symbol` can be referred to as a **symbol value**. `Symbol` is an immutable primitive value that is unique. For example,

     // two symbols with the same description

     const value1 = Symbol('hello');
     const value2 = Symbol('hello');

  Though `value1` and `value2` both contain 'hello', they are different as they are of the Symbol type.

***

  8. JavaScript Object

  An `object` is a complex data type that allows us to store collections of data. An object contains properties, defined as a key-value pair. Property 
  key (name) is always a string, but the value can be any data type, like strings, numbers, booleans, or complex data types like arrays, 
  function and other objects. JavaScript objects are written with curly braces {} For example,

     const student = {
        firstName: 'ram',
        lastName: null,
        class: 10
     };

Wrong Syntax Example

     var person = (
	firstName : "John",
	lastName  : "Doe",
	age       : 50,
	eyeColor  : "blue"
     );
       document.write(person.firstName + " is " + person.age + " years old.");
       //Output
       //undefined


***

  * JavaScript Type

  JavaScript is a dynamically typed (loosely typed) language. JavaScript automatically determines the variables' data type for you.

  It also means that a variable can be of one data type and later it can be changed to another data type. For example,

     // data is of undefined type
     let data;

     // data is of integer type
     data = 5;

     // data is of string type
     data = "JavaScript Programming";
  
  * JavaScript typeof

  To find the type of a variable, you can use the `typeof` operator. For example,

     const name = 'ram';
     typeof(name); // returns "string"

     const number = 4;
     typeof(number); //returns "number"

     const valueChecked = true;
     typeof(valueChecked); //returns "boolean"

     const a = null;
     typeof(a); // returns "object"

  _Notice that typeof returned "object" for the null type. This is a known issue in JavaScript since its first release._


***

Exercise

  * Task 1:

    * Declare two variable

    * Assign two string variable

    * Print it using concatenation

  * Task 2:

    * write two program showing undefined and null value

  * Task 3:

    * write a program of object datatype using four properties below

      firstName,

      lastName,

      age,

      and eyeColor

  * Task 4:

    * Use comments to describe the correct data type of the following variables:

      var length = 16; //----------

      var lastName = "Johnson"; //-------

      x = {

      firstName: "John",

      lastName: "Doe"

      }; //----------

  * Task 5:

    * please identify which type of data holding in each variable

      var myNum = 20; //----------

      var Name = "Johnson"; //-------

      var result="true"//------------

      var number;//-------------------

