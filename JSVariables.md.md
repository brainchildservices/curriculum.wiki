*  **WHAT IS JAVASCRIPT VARIABLES?**

   * **Variables** are used to store information to be referenced & manipulated in a computer program.
   *  In programming, a variable is a value that can be changed depending on the conditions or information being passed to the program.
   *  Before you use a variable in a JavaScript program, you must declare it. Variables are declared with the **var** keyword
   *  Variables can be thought of as named containers.
   *  You can place data into these containers and then refer to the data simply by naming the container.
   *  You can also declare multiple variables with the same var keyword



*  **VARIABLES SYNTAX**

1. **var**
     * var variableName = "Varable-Value;" // Right Syntax

        Eg: 

            var name = "Brainchild";

            var age= 20;

            var placeName = "Brainchild";

     * var variableName = "Varable-Value" // Wrong Syntax

        Eg:       
      
             var name = "Brainchild" // Semicolon ( ; ) is missing.

            var placeName = Brainchild; // Quotation mark ( " " ) is missing.

2.  **let**

     * let variableName = "Varable-Value;" // Right Syntax

       Eg: 

            var placeName = "Cochin";


     * var variableName = "Varable-Value"; // Wrong Syntax

       Eg:       
      

            var placeName = Brainchild; // Quotation mark ( " " ) is missing.

3.  **const** 

     * const variableName = "Varable-Value;" // Right Syntax

       Eg: 

            const placeName = "Cochin";


     * var variableName = Varable-Value; // Wrong Syntax

       Eg:       
      

            var placeName = Cochin; // Quotation mark ( " " ) is missing.
            var placeName = "Cochin"; // not a Constant variable.

            Const placeName = "Cochin"; 
            placeName = "Brainchild"; //cannot change the value of a constant.

*  **Declaring Variables?**

In JavaScript, we can declare a variable in different ways by using different keywords. Each keyword holds some specific reason or feature in JavaScript. Basically we can declare variables in three different ways by using **var, let** and **const** keyword. Each keyword is used in some specific conditions.

* **var** : This keyword is used to declare variable globally. If you used this keyword to declare variable then the variable can accessible globally and changeable also. It is good for a short length of codes, if the codes get huge then you will get confused.

* **let** : This keyword is used to declare variable locally. If you used this keyword to declare variable then the variable can accessible locally and it is changeable as well. It is good if the code gets huge.

*  **const** : This keyword is used to declare variable globally. If you used this keyword to declare variable then the variable can accessible globally and it is not changeable.

*  **JAVASCRIPT IDENTIFIERS?**

All JavaScript variables must be identified with unique names.

These unique names are called identifiers.

Identifiers can be short names (like x and y) or more descriptive names (age, sum, totalVolume).

The general rules for constructing names for variables (unique identifiers) are:

   * Names can contain letters, digits, underscores, and dollar signs.
   * Names must begin with a letter
   * Names can also begin with $ and _ (but we will not use it in this tutorial)
   * Names are case sensitive (y and Y are different variables)
   * Reserved words (like JavaScript keywords) cannot be used as names
