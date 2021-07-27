## Slide 1

# C# | SortedList Class

SortedList class is a collection of (key, value) pairs which are sorted according to keys. Those pairs can be accessible by key and as well as by index(zero-based indexing). This comes under System.Collections namespace.

> ### Characteristics of SortedList Class:
> * A SortedList element can be accessed by its key or by its index.
> * A SortedList object internally maintains two arrays to store the elements of the list, i.e, one array for the keys and another array for the associated values.
> * A key cannot be null, but a value can be.
> * The capacity of a SortedList object is the number of elements the SortedList can hold.
> * A SortedList does not allow duplicate keys.
> * Operations on a SortedList object tend to be slower than operations on a Hashtable object because of the sorting.
> * Elements in this collection can be accessed using an integer index. Indexes in this collection are zero-based.

## Slide 2

## Constructors

| Constructor | Description |
| ----------- | ----------- |
| SortedList() | Initializes a new instance of the SortedList class that is empty, has the default initial capacity, and is sorted according to the IComparable interface implemented by each key added to the SortedList object. |
| SortedList(IComparer) | 	Initializes a new instance of the SortedList class that is empty, has the default initial capacity, and is sorted according to the specified IComparer interface. |
| SortedList(IComparer, Int32) | Initializes a new instance of the SortedList class that is empty, has the specified initial capacity, and is sorted according to the specified IComparer interface. |
| SortedList(IDictionary) | 	Initializes a new instance of the SortedList class that contains elements copied from the specified dictionary, has the same initial capacity as the number of elements copied, and is sorted according to the IComparable interface implemented by each key. |
| SortedList(IDictionary, IComparer) | Initializes a new instance of the SortedList class that contains elements copied from the specified dictionary, has the same initial capacity as the number of elements copied, and is sorted according to the specified IComparer interface. |
| SortedList(Int32) | 	Initializes a new instance of the SortedList class that is empty, has the specified initial capacity, and is sorted according to the IComparable interface implemented by each key added to the SortedList object. |

## Slide 3

## Example

      // C# Program to create a SortedList
      using System;
      using System.Collections;

      class Geeks {

	      // Main Method
	      public static void Main(String[] args)
	      {

		      // Creating object of SortedList
		      // fslist is the SortedList object
		      SortedList fslist = new SortedList();

		      // Count property is used to get the
		      // number of key/value pairs in fslist
		      // It will give 0 as no pairs are present
		      Console.WriteLine(fslist.Count);
	      }
      }

##### Output:

     0

## Properties

| Property | Description |
| -------- | ----------- |
| Capacity | Gets or sets the capacity of a SortedList object. |
| Count | Gets the number of elements contained in a SortedList object. |
| IsFixedSize | Gets a value indicating whether a SortedList object has a fixed size. |
| IsReadOnly | 	Gets a value indicating whether a SortedList object is read-only. |
| IsSynchronized | Gets a value indicating whether access to a SortedList object is synchronized (thread safe). |
| Item[Object] | Gets and sets the value associated with a specific key in a SortedList object. |
| Keys | Gets the keys in a SortedList object. |
| Values | Gets the values in a SortedList object. |

Example:

      // C# Program to illustrate the
      // properties of SortedList Class
      using System;
      using System.Collections;

      class GFG {

	      // Driver code
	      public static void Main()
	      {

		      // Creating an SortedList
		      SortedList mySortedList = new SortedList();

		      // Adding elements to SortedList
		      mySortedList.Add("1", "one");
		      mySortedList.Add("2", "two");
		      mySortedList.Add("3", "three");
		      mySortedList.Add("4", "four");
		      mySortedList.Add("5", "five");

		      // Checking if a SortedList
		      // object has a fixed size
		      Console.WriteLine(mySortedList.IsFixedSize);

		      // Checking if the created
		      // SortedList is read-only or not
		      Console.WriteLine(mySortedList.IsReadOnly);
	      }
      }

Output:

      False
      False

Methods

|  |  |
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |
