## Slide 1

# Can values be assigned to enum members? Do they have a default value?

1. By default, the first item of an enum has the value 0. The second has the value 1, and so on.  
The enum members are accessed using enumName.MemberName where as the member value is accessed by casting the enumName.MemberName to an integer.

using System;

     public class Program
     {
	     enum Weeks
	     {
		Sunday, 		//0
		Monday, 		//1
		Tuesday, 		//2
		Wednesday, 		//3
		Thursday, 		//4
		Friday, 		//5
		Saturday 		//6
	     }

	     public static void Main()
	     {
	     	int sundayValue = (int)Weeks.Sunday;
		Console.WriteLine(sundayValue);
	     }
     }

## Slide 2

1. You can also assign your own enum values, and the next items will update the number accordingly(incrementing by 1 with the previous value):  

       using System;

       public class Program
       {
       enum Weeks
       {
        Sunday,    //0
        Monday,    //1
        Tuesday=4, //4 //Changing value of member Tuesday from 2 to 4, so the value of the rest of members starts one plus the current value
        Wednesday, //5
        Thursday,  //6
        Friday,    //7
        Saturday   //8
       }

     	 public static void Main()
     	 {
     	 int saturdayValue = (int)Weeks.Saturday;
     	 Console.WriteLine(saturdayValue); //The value changed from 6 to 8 because we have assigned a value 4 to the member Tuesday
     	 }
       }

Output

      8

1. Two more enum names can have the same value. But not that is not a desirable thing. 

using System;

public class Program
{
	enum Weeks
	{
		Sunday, 		//0
		Monday, 		//1
		Tuesday = 3, 	//3		//Changing value of member Tuesday from 2 to 4, so the value of the rest of members starts one plus the current value
		Wednesday, 		//4		//3+1	
		Thursday = 0, 	//0	
		Friday, 		//1		//0+1
		Saturday 		//2		//1+2
	}

	public static void Main()
	{
		// We have explicitly assigned values 3 to Tuesday and 0 to Sunday.
		// 1 was assigned to Monday intially, and after we explicity gave values to Tuesday and Sunday, few other members have duplicate values.
		//int saturdayValue = (int)Weeks.Friday;
		Console.WriteLine("Sunday:   " + (int)Weeks.Sunday); //The value changed from 6 to 8 because we have assigned a value 4 to the member Tuesday
		Console.WriteLine("Monday:   " + (int)Weeks.Monday);
		Console.WriteLine("Tuesday:  " + (int)Weeks.Tuesday);
		Console.WriteLine("Wednesday:" + (int)Weeks.Wednesday);
		Console.WriteLine("Thursday: " + (int)Weeks.Thursday);
		Console.WriteLine("Friday:   " + (int)Weeks.Friday);
		Console.WriteLine("Saturday: " + (int)Weeks.Saturday);
	}
    