## Slide 1

# C# - Dictionary

We had earlier looked at the collections ArrayList and Hashtable. They were Non-Generic collections as we could store any type of data in the same and we don't specify while creating the ArrayList and Hashtable that only this kind of specific value needs to be stored.  

With the introduction of Generics in C# 2.0, we can create type safe Collections.  
The Dictionary<TKey, TValue> is a generic collection that stores key-value pairs in no particular order.  It is quite similar to the non-generic hashtable.  

## Slide 2

Dictionary is defined under System.Collection.Generic namespace. It is dynamic in nature means the size of the dictionary is grows according to the need.  

* In Dictionary, the key cannot be null, but value can be.  
* In Dictionary, key must be unique. Duplicate keys are not allowed if you try to use duplicate key then compiler will throw an exception.  
* In Dictionary, you can only store same types of elements.  
* The capacity of a Dictionary is the number of elements that Dictionary can hold  

## Slide 3

### Hashtable VS Dictionary

![image](https://user-images.githubusercontent.com/46965212/123429724-e53a6000-d5e4-11eb-92bf-aa277b59cc77.png)  
![image](https://user-images.githubusercontent.com/46965212/123429782-fa16f380-d5e4-11eb-8784-e70260aab41f.png)  

## Slide 4

**How to create a Dictionary?**  
* We have to add using Collections.Generic to create a Dictionary.  
* Dictionary can be created using the new keyword and Dictionary class. 
* Since its a Generic Collection, we need to specify the data type of the Key and Value in angle brackets after Dictionary.  

`Dictionary<KeyDataType, ValueDataType> DictionaryName = new Dictionary<string,string> ();`  	

     using System;
     using System.Collections.Generic; 			//Adding Collections.Generic Namespace for using Dictionary  

     public class Program
     {
	     public static void Main()
	     {
		Dictionary<string, string> myDtStrStr = new Dictionary<string, string>(); 	//Declaring a new Dictionary Key type String and Value type string
		
		Dictionary<string, int> myDtStrInt = new Dictionary<string, int>(); 		//Declaring a new Dictionary Key type String and Value type int
		
		Dictionary<double, string> myDtDblStr = new Dictionary<double, string>(); 	//Declaring a new Dictionary Key type double and Value type string.
	     }
     }  

## Slide 5

### How to Add elements to a Dictionary?
Items can be added to the Dictionary using the Add Method. The Add method has two parameters, a key and a value.  
`DictionaryName.Add(Key, Value);`  
The Key and the Value should match the datatype when the Dictionary was defined.  

     using System;
     using System.Collections.Generic;

     public class Program
     {
	     public static void Main()
	     {
		Dictionary<string, string> myDtStrStr = new Dictionary<string, string>();
		
		myDtStrStr.Add("FirstName", "John"); 		//Adding string Key and string value to Dictionary myDtStrStr
		myDtStrStr.Add("LastName", "Sydney");
		myDtStrStr.Add("Address", "Sydney");
		
		Dictionary<string, int> myDtStrInt = new Dictionary<string, int>();
		
		myDtStrInt.Add("Marks", 88); 			//Adding string Key and int value to Dictionary myDtStrInt
		myDtStrInt.Add("Age", 23);
		myDtStrInt.Add("IdNo", 102123);
		
		Dictionary<double, string> myDtDblStr = new Dictionary<double, string>();
		
		myDtDblStr.Add(10.1, "Kumar"); 			//Adding Double Key and String value to Dictionary myDtDblStr
		myDtDblStr.Add(10.2, "Kevin");
		myDtDblStr.Add(10.3, "Peter");
	     }
     } 

## Slide 6

* Key cannot be null (System.ArgumentNullException: Value cannot be null. (Parameter 'key'))
  
     using System;
     using System.Collections.Generic;

     public class Program
     {
	     public static void Main()
	     {
		     Dictionary<string, string> myDtStrStr = new Dictionary<string, string>();
		     myDtStrStr.Add(null,"Suresh");				//Key value cannot be null
		
	     }
     }

## Slide 7

* Value can be null  

      using System;
      using System.Collections.Generic;

     public class Program
     {
	     public static void Main()
	     {
		     Dictionary<string, string> myDtStrStr = new Dictionary<string, string>();
		
		     myDtStrStr.Add("Name",null);				//Value can be null
		
	     }
     }

## Slide 8
 
* Key cannot be duplicate (System.ArgumentException: An item with the same key has already been added)  

      using System;
      using System.Collections.Generic;

      public class Program
      {
	     public static void Main()
	     {
		Dictionary<string, string> myDtStrStr = new Dictionary<string, string>();
		
		myDtStrStr.Add("Name","Suresh");			//Trying to add value with same key results in error: Keys cannot be duplicate
		myDtStrStr.Add("Name","Ramesh");	
	     }
      } 

## Slide 9

* Value can be duplicate  

      using System;

      using System.Collections.Generic;

      public class Program
      {
	      public static void Main()
	      {
		      Dictionary<string, string> myDtStrStr = new Dictionary<string, string>();
		
		      myDtStrStr.Add("Name1","Suresh");			//Trying to add same value to differet Keys: No error
		      myDtStrStr.Add("Name2","Suresh");	
	      }
      } 

## Slide 10

## How to count the number of items in Dictionary?
The number of elements in a Dictionary can be counted using the Dictionary.Count property.  
Count: Gets the number of elements actually contained in the Dictionary.
  
      using System;
      using System.Collections.Generic;

      public class Program
      {
	      public static void Main()
	      {
		      Dictionary<string, string> myDtStrStr = new Dictionary<string, string>();
		
		      myDtStrStr.Add("FirstName", "John"); 				
		      myDtStrStr.Add("LastName", "Sydney");
		      myDtStrStr.Add("Address", "Sydney");
		
		      Console.WriteLine(myDtStrStr.Count);		//Using Count property to check the number of elements in the Dictionary
	      }
      } 

## Slide 11

## What elements can be stored to a Dictionary?

Dictionary.Add property allows us to add objects that have the same datatype when the Dictionary declaration was made.  

      using System;
      using System.Collections.Generic;

      public class Program
      {
	      public static void Main()
	      {
		      Dictionary<string, string> myDtStrStr = new Dictionary<string, string>();
		      myDtStrStr.Add("FirstName", "John"); 		//Adding Key of type String and value of type String		
		      myDtStrStr.Add("LastName", "Sydney");
		      myDtStrStr.Add("Address", "Sydney");
		
	      }
      }  

## Slide 12

If the datatype of the Key and the value in Add method doesn't match the datatype of Key and Value in Dictionary declaration, error is thrown.  

      using System;
      using System.Collections.Generic;

      public class Program
      {
	      public static void Main()
	      {
		      Dictionary<string, string> myDtStrStr = new Dictionary<string, string>();
		      myDtStrStr.Add("FirstName", "John"); 				
		      myDtStrStr.Add("LastName", "Sydney");
		      myDtStrStr.Add("Address", "Sydney");
		      myDtStrStr.Add(1, "Sydney");	//The key is defined as type string. But we are trying to add key of type int which throws an error.
	      }
      } 

## Slide 13

## How to access/read elements in a Dictionary?  

Elements of the Dictionary can be accessed using the [] and the key value. 
 
`DictionaryName[key];`  

      using System;
      using System.Collections.Generic;

      public class Program
      {
	      public static void Main()
	      {
		      Dictionary<string, string> myDtStrStr = new Dictionary<string, string>();
		      myDtStrStr.Add("FirstName", "John");
		      myDtStrStr.Add("LastName", "Smith");
		      myDtStrStr.Add("Address", "Sydney");
		      //Accessing the element using the Key value. 
		      Console.WriteLine("Element with key FirstName is: " + myDtStrStr["FirstName"]);
	      }
      }

## Slide 14

We can iterate through the Dictionary using the for each loop in two ways.  
1. Lazy way. Generalizing the key and value as var and using it to iterate over the Dictionary.   

       using System;
       using System.Collections.Generic;

       public class Program
       {
	       public static void Main()
	       {
		       Dictionary<string, string> myDtStrStr = new Dictionary<string, string>();
		       myDtStrStr.Add("FirstName", "John");
		       myDtStrStr.Add("LastName", "Sydney");
		       myDtStrStr.Add("Address", "Sydney");
		       foreach(var item in myDtStrStr)		//Generalizing the items in Dictionary as var to iterate
		       {
			 Console.WriteLine("Key: "+item.Key+"\tValue: "+item.Value);
		       }
	       }
       }

## Slide 15

2. The Perfect way(statically typed):  Using the `KeyValuePair` and specifying the the data type of the Key and Value  

       using System;
       using System.Collections.Generic;

       public class Program
       {
	       public static void Main()
	       {
		       Dictionary<string, string> myDtStrStr = new Dictionary<string, string>();
		       myDtStrStr.Add("FirstName", "John");
		       myDtStrStr.Add("LastName", "Sydney");
		       myDtStrStr.Add("Address", "Sydney");
		       foreach(KeyValuePair<string, string> item in myDtStrStr)		//Specifying the exact datatype of Key and Value using KeyValuePair
		       {
			Console.WriteLine("Key: "+item.Key+"\tValue: "+item.Value);
		       }
	       }
       }

## Slide 16

## How to change an element in the Dictionary?
The value in a dictionary can be updated by using its key as the key is unique for every value.  

https://dotnetfiddle.net/rL6VL6  

**How to remove an item from a Dictionary**  
*Remove  
The Remove method removes an item with the specified key from the collection.  
https://dotnetfiddle.net/qZ3E1T  

## Slide 17

* Clear  
The Clear method of Dictionary removes all the Key-Value pairs from the Dictionary.
https://dotnetfiddle.net/fWFKeh  

**How to check the availability of key/value pair in Dictionary ?**  
In Dictionary, you can check whether the given pair is present or not using the following methods:  

* ContainsKey: This method is also used to check whether the Dictionary contains a specific key.  
* ContainsValue: This method is used to check whether the Dictionary contains a specific value.  
https://dotnetfiddle.net/9o1esO  

**Exercise:**  

1. Create a Dictionary with int key and string value.  
Add items to the Dictionary.  
Show all the keys of the Dictionary.  
Show all the Values of the Dictionary.  
Show all the Key-Value pairs of the Dictionary.  
Delete 2 Key-Value pairs of the Dictionary.  
Show all the contents of the Dictionary using Lazy way and the Perfect way.  
Clear all contents of the Hashtable  
Show all the contents of the Dictionary.  

2. Exercise2:
Create a C# program that uses a Dictionary to store a list of Employees. First prepare a class called Employees.cs with two properties (name and salary) and a ToString() method to print the result.
Then define a Dictionary and request the information (name and age) of three people from the user.
To end the program it prints the data of the Employees going through the list of data.  








References:  
https://www.youtube.com/watch?v=MQXOuYk8qtg  
https://www.geeksforgeeks.org/c-sharp-dictionary-with-examples/  
https://www.tutorialsteacher.com/csharp/csharp-dictionary  
https://www.geeksforgeeks.org/difference-between-hashtable-and-dictionary-in-c-sharp/  
https://www.geeksforgeeks.org/c-sharp-dictionary-add-method/
https://social.technet.microsoft.com/wiki/contents/articles/48007.c-different-ways-of-iterating-over-a-dictionary-and-their-performance.aspx  
https://www.tutorialspoint.com/how-to-update-the-value-stored-in-a-dictionary-in-chash  

