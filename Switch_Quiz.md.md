1. Define C# Switch Statements?

   In C#, Switch statement is a multiway branch statement. It provides an efficient way to transfer the execution to different parts of a code based on 
   the value of the expression. The switch expression is of integer type such as int, char, byte, or short, or of an enumeration type, or of string type. 
   The expression is checked for different cases and the one match is executed.

2. Why do we use Switch Statements instead of if-else statements?

   <ul>
       <li>We use a switch statement instead of if-else statements because if-else statement only works for a small number of logical evaluations of a value. If you use if-else statement for a larger number of possible conditions then, it takes more time to write and also become difficult to read.</li>
       <li>break statement is used to exit from the switch statement.</li>
       <li>goto statement can be used to go to a different case of the switch statement.</li>
   </ul>

3. What will be the output of the following C# code?

     static void Main(string[] args) <br>
       { <br>
         int movie = 1; <br>
         switch (movie << 2 + movie) <br>
         { <br>
           default: <br>
            Console.WriteLine("3 Idiots"); <br>
            break;<br> 
           case 4: <br>
            Console.WriteLine("Ghazini");<br>
            break; <br> 
           case 5: 
            Console.WriteLine("Krishh"); <br>
            break; <br> 
           case 8: 
            Console.WriteLine("Race"); <br>
            break;<br>
         } <br>
       Console.ReadLine(); <br>
    } <br>

     <ul>
         <li>3 Idiots</li>
         <li>Ghazini</li>
         <li>Race</li>
         <li>Krishh</li>
     </ul>

Ans  :- Race

4. What will be the output of the following C# code?

   static void Main(string[] args) <br>
  { <br>
      int i = 2, j = 4; <br>
      switch (i + j * 2) <br>
      { <br> 
        case 1 : <br>
        case 2 : <br>
          Console.WriteLine("1 and 2"); <br>
          break; <br>
        case 3 to 10: <br>
          Console.WriteLine("3 to 10"); <br>
          break; <br>
      } <br>
      Console.ReadLine(); <br>
  } 

   <ul>
         <li>3 to 10 will be printed</li>
         <li>1 and 2 will be printed</li>
         <li>The code reports an error as missing ; before :</li>
         <li>The code gives output as 3 to 10</li>
     </ul>

Ans :- The code reports an error as missing ; before :