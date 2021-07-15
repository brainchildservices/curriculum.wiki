## Slide 1

# Enumerations Type - Enum  
An enum is a special "class" that represents a group of constants (unchangeable/read-only variables).  

To create an enum, use the **enum keyword** (instead of class or interface), and separate the enum items with a comma:  

     using System;

     public class Program
     {
          	enum Weeks
     	{
		Sunday,
		Monday,
		Tuesday,
		Wednesday,
		Thursday,
		Friday,
		Saturday
	        }

	     public static void Main()
	     {
	     }
    }

## Slide 2

# How to access the elements of enum?

You can access enum items with the dot syntax:
  
    using System;

    public class Program
    {
	    enum Weeks
	    {
		Sunday,
		Monday,
		Tuesday,
		Wednesday,
		Thursday,
		Friday,
		Saturday
	    }

	    public static void Main()
	    {
		Console.WriteLine(Weeks.Saturday);
	    }
    }

Output

     Saturday