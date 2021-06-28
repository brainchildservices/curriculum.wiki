## C# | List Class  

The List<T> is a collection of strongly typed objects that can be accessed by index and having methods for sorting, searching, and modifying list.   
It is the generic version of the ArrayList that comes under System.Collection.Generic namespace.  

* List<T> equivalent of the ArrayList, which implements IList<T>.  
* It comes under System.Collections.Generic namespace.  
* List<T> can contain elements of the specified type. It provides compile-time type checking and doesn't perform boxing-unboxing because it is generic.  
* If the Count becomes equals to Capacity, then the capacity of the List increased automatically by reallocating the internal array. The existing elements will be copied to the new array before the addition of the new element  
* List<T> class is not sorted by default and elements are accessed by zero-based index.  

**How to create a List?**  




