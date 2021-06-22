### Enumerations Type - Enum  
An enum is a special "class" that represents a group of constants (unchangeable/read-only variables).  

To create an enum, use the **enum keyword** (instead of class or interface), and separate the enum items with a comma:  
https://dotnetfiddle.net/V3kW0I  

**How to access the elements of enum?**  
You can access enum items with the dot syntax:  

**Can values be assigned to enum members? Do they have a default value?**  
By default, the first item of an enum has the value 0. The second has the value 1, and so on.  
The enum members are accessed using enumName.MemberName where as the member value is accessed by casting the enumName.MemberName to an integer.

https://dotnetfiddle.net/zrZkCA


