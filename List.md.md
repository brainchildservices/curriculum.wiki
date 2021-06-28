## C# | List Class  

The List<T> is a collection of strongly typed objects that can be accessed by index and having methods for sorting, searching, and modifying list.   
It is the generic version of the ArrayList that comes under System.Collection.Generic namespace.  

* List<T> equivalent of the ArrayList, which implements IList<T>.  
* It comes under System.Collections.Generic namespace.  
* List<T> can contain elements of the specified type. It provides compile-time type checking and doesn't perform boxing-unboxing because it is generic.  
* If the Count becomes equals to Capacity, then the capacity of the List increased automatically by reallocating the internal array. The existing elements will be copied to the new array before the addition of the new element  
* List<T> class is not sorted by default and elements are accessed by zero-based index.  

**How to create a List?**  
* System.Collections.Generic namespace must added to access the List<T> class..  
* List can be created using the new keyword and List<T> class where T is the type of the object that can be stored in the List. 
* Since it's a Generic Collection, we need to specify the data type the elements in angle brackets after List. 
* List can be created as an empty constructor or with an integer value as argument to the constructor which becomes the capacity of the constructor.  
* If there is no integer passed in the constructor, the size of the list is dynamic and grows every time an item is added to the array.  
* If the Count becomes equals to Capacity, then the capacity of the List increased automatically by reallocating the internal array. The existing elements will be copied to the new array before the addition of the new element  
`List<T> listName = new List<T>();`  
Or  
`List<T> listName = new List<T>(someIntegerValue);`  
https://dotnetfiddle.net/WsHwNd  

**How to add items to a C# List?**  
* Using Add method: The Add method adds an element to a List.  
https://dotnetfiddle.net/sbtVAa  

* Add a collection to a List. The AddRange method is used to add a collection to a List. 
`ListName.AddRange(nameOfTheCollection);`  
https://dotnetfiddle.net/ZV6X3y  

**How to count the number of items in List?**  
The number of elements in a List can be counted using the List.Count property.  
Count: Gets the number of elements actually contained in the List.  
https://dotnetfiddle.net/jjHVAv  

**How to find the capacity of the List?**  
The capacity of the List can be found using the List.Capacity property.  
Capacity: Number of elements List<T> can contain. The default capacity of a List<T> is 0.
https://dotnetfiddle.net/maVCTO  

**How to access/read elements in a List?**  

* Elements of the List can be accessed using the [] and the index .  
`ListName[index];`  
https://dotnetfiddle.net/uLcOFo  

* Interating through the List:  
1. By generalizing: 
https://dotnetfiddle.net/zyvLxG  
2. By specifying the exact datatype:  
https://dotnetfiddle.net/WzF2xI  

**How to insert elements at a position in a C# List?**  
* The Insert method of List class inserts an object at a given position. The first parameter of the method is the 0th based index in the List.  
https://dotnetfiddle.net/SKMlXk  

* The InsertRange method can insert a collection at the given position.  
https://dotnetfiddle.net/JwDs7w  

**How to remove an item from a List**  
* Remove  
The Remove method removes the first occurrence of the given item in the List.  
`ListName.Remove(SomeValue);`  
https://dotnetfiddle.net/Ogkld9  

* RemoveAt  
The RemoveAt method removes an item at the given position  
`ListName.Remove(SomeIndex);`  
https://dotnetfiddle.net/ESmqb1  

* RemoveRange  
The RemoveRange method removes a list of items from the starting index to the number of items  
`ListName.RemoveAt(SomeIndex, Count);`  
https://dotnetfiddle.net/NZ9xme  

* Clear  
The Clear method of List removes all elements from the List.  
`ListName.Clear();`  
https://dotnetfiddle.net/SQ9a2h  

**How to find an element in a C# List?**  
The IndexOf method finds an item in a List. The IndexOf method returns -1 if there are no items found in the List.  
* IndexOf to return to search from start to end  
https://dotnetfiddle.net/htYeUl  






