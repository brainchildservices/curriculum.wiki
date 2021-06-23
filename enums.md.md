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

**Can we define an enum inside a method?**  
No.

**Enum in a Switch Statement**  
To use Enum in switch statement, we need to create a variable of the Enum class and assign one of the enum member values to it.
This enum variable is then used as the expression in the switch statement  
https://dotnetfiddle.net/6uLsqT  

**Enum underlying type**  
By default the underlying type of each element in the enum is int. This means that, an enum declaration that does not explicitly declare an underlying type has an underlying type of int.  
You can specify another integral numeric type by using a colon . You can explicitly declare an underlying type of byte, sbyte, short, ushort, int, uint, long or long.  
_Example1_: Default underlying type int. So while casting, we use (int)  
https://dotnetfiddle.net/kg3hr5  

_Example2_: Changed the numeric type of enum elements to byte and casting it using byte  
https://dotnetfiddle.net/RlOfwV   

_Example3_: Changed the numeric type of enum elements to long and casting it using long  
https://dotnetfiddle.net/ksuWVd  

**How to cast an Enum directly to int?**  
Using (int) operation  
`int enumValue = (int)EnumName.ElementName;`  
https://dotnetfiddle.net/z5dIVE  

**How to cast int to enum?**  
EnumName variable = (EnumName)IntgerValue;  
https://dotnetfiddle.net/W4rcxS  

**How to check If a Enum contain a number?**  
The **Enum.IsDefined()** method tests if a particular value or name is defined within an enumeration's list of constants.  
`Enum.IsDefined(Type, Object)`  
The return value is a Boolean that is, true if the value exists and false if it does not.  
This method requires two parameters.  
The first one is the type of the enumeration to be checked. This type is usually obtained using a **typeof** expression.  
The second one is defined as a basic object. It is used to specify either the integer value or a string containing the name of the constant to find.  

https://dotnetfiddle.net/pzv8cA  

**How to Loop through all enum values**   
The Enum.GetValues() method returns an array that contains a value for each member of the enum Type . If more than one members have the same value, it returned array includes duplicate values  
Case1: Printing the enum elements in string  
https://dotnetfiddle.net/HV0Ozk  
Case2: Printing the enum values of the elements  
https://dotnetfiddle.net/6DHVgK  















**References:**  
https://www.tutorialsteacher.com/csharp/csharp-enum  
https://www.w3schools.com/cs/cs_enums.php  
https://docs.microsoft.com/en-us/dotnet/fundamentals/code-analysis/quality-rules/ca1069  
http://csharp.net-informations.com/statements/enum.htm  
