1. ### What is a partial class?
   * _C# provides a concept to write source code in separate files and compile it as a single unit. This feature is called partial types._
2. ### Which keyword is used to implement partial class?
   * _The partial keyword is used to create partial types._
3. ### What is the use of partial methods in C#?
   * _A partial method has its signature defined in one part of a partial type, and its implementation defined in another part of the type. Partial methods 
      enable class designers to provide method hooks, similar to event handlers, that developers may decide to implement or not._
4. ### What is a Constant variable?
   * _A variable whose value can not be changed during the execution of the program is called a constant variable._
5. ### Define compile time constants.
   * _The compile time constants are declared by using the const keyword, in which the value can not be changed during the execution of the program._
6. ### Define run time constants.
   * _A runtime constant is a value that is computed only while the program is running._
7. ### When to use const?
   * _The const is used when its value is absolutely constant._
8. ### Define properties of const.
   * _const can be declared at the class level as well as inside the method.<br>
      const can not be declared using static keyword because they are by default static.<br>
      constants are absolute constants in which their value cannot be changed or assigned at the run time.<br>
      constant variables are compile time variables._
9. ### Define properties of readonly.
   * _Readonly can be declared only at the class level, not inside the method.<br>
      Readonly can not be declared using static keywords because they are by default static.<br>
      Readonly constant's value can be set through the reference variable.<br>
      Readonly constant variables are a runtime time constant variable._
10. ### When to use Readonly?
   * _We can use Readonly when its value is not an absolute constant, which means it can be changed frequently._
11. ### Differentiate between readonly and const variable.
   * _const fields need to be initialized with declaration only, while readonly fields can be initialized at declaration or in the constructor.<br>
      const variables can be declared in methods, while readonly fields cannot be declared in methods.<br>
      const fields cannot be used with static modifier, while readonly fields can be used with static modifier.<br>
      const field is a compile-time constant, the readonly field can be used for run time constants._