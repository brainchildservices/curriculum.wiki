# Quiz Sesion

### 1. **_What is JavaScript `Const`?_**
  * A: _const keyword is used to declare variable globally._
      * _Variables defined with const cannot be Redeclared._
      * _Variables defined with const cannot be Reassigned._
      * _Variables defined with const have Block Scope._

### 2. _**Is it possible to reassign the value of a constant? why?**_
  * A: _A const variable cannot be reassigned:_
       
_Example_

    const PI = 3.141592653589793;
    PI = 3.14;      // This will give an error_
    PI = PI + 10;   // This will also give an error

### 3. _When to use JavaScript const?_
  * A: _As a general rule, always declare a variables with const unless you know that the value will change. Always use const when you declare:_
     * _A new Array_
     * _A new Object_
     * _A new Function_
    _* _A new RegExp_

### 4. _What ate the Different ways to use Constants?_
  * A: _Constant Objects and Arrays: It does not define a constant value. It defines a constant reference to a value._
     * _Constant Arrays: You can change the elements of a constant array._
     * _You can change the properties of a constant object._

### 5. _Is it possible to change the properties of a constant object? why?_
  * A: _Yes, Javascript allows to change the properties of a constant object but it cannot allow to reassign an object._

### 6. _What is Naming Constant?_
  * A: _ES6 introduced the declaration const which isn’t a “constant” in the purest sense. ES6 added the terms const and let as ways to create variables with different intentions. With those two terms, you may think that we either:_
    * _don’t need to capitalize anything since we can clearly see which variables are intended to remain the same_
    * _we should capitalize everything that we declare with const._

### 7. _Is it possible to Declarer a constant variable without assigning a value?_
  * A: you cannot declare a constant without initializing it. it will throw an error `Error! Missing initializer in const declaration.`