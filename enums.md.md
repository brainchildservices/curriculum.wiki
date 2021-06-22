### Enumerations Type - Enum  
An enum is a special "class" that represents a group of constants (unchangeable/read-only variables).  

To create an enum, use the **enum keyword** (instead of class or interface), and separate the enum items with a comma:  
https://dotnetfiddle.net/V3kW0I  

**How to access the elements of enum?**  

You can access enum items with the dot syntax:  
https://dotnetfiddle.net/MmvmuX

**Can values be assigned to enum members? Do they have a default value?**  

* By default, the first item of an enum has the value 0. The second has the value 1, and so on.  
The enum members are accessed using enumName.MemberName where as the member value is accessed by casting the enumName.MemberName to an integer.

https://dotnetfiddle.net/zrZkCA  

* You can also assign your own enum values, and the next items will update the number accordingly(incrementing by 1 with the previous value):  
https://dotnetfiddle.net/8ATt6p  

* Two more enum names can have the same value. But not that is not a desirable thing. 
https://dotnetfiddle.net/uX5oUP  
Cases where there are changes of members having duplicate values, explicitly change the values of other members so that duplicate values can be avoided
https://dotnetfiddle.net/Po8q9n  

**Why And When To Use Enums?**  
Use enums when you have values that you know aren't going to change, like month days, days, colors, deck of cards, etc.  

**Where can enums be declared**  
* Inside a class:  
https://dotnetfiddle.net/MmvmuX  
* Outside class under namespace  
https://dotnetfiddle.net/aICSZH  

**Can we define an enums inside a class?**  
No.

**Enum in a Switch Statement**  




**References:**  
https://www.tutorialsteacher.com/csharp/csharp-enum  
https://www.w3schools.com/cs/cs_enums.php  
https://docs.microsoft.com/en-us/dotnet/fundamentals/code-analysis/quality-rules/ca1069  

