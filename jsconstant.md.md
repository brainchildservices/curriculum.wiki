* **JavaScript Const**

**const** keyword is used to declare variable globally. If you used this keyword to declare variable then the variable can accessible globally and it is not changeable.

Syntax:- `const variableName = "Varable-Value;`

      const PI = 3.141592653589793;
      PI = 3.14;      // This will give an error
      PI = PI + 10;   // This will also give an error

* **Block Scope**

   * Declaring a variable with const is similar to let when it comes to Block Scope.

   * The x declared in the block, in this example, is not the same as the x declared outside the block:

 Example


      var x = 10; // Here x is 10
      
       {
      
      const x = 2;  // Here x is 2
      
       } // Here x is 10