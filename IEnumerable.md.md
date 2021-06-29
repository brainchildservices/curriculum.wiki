## IEnumerable in C#  

IEnumerable in C# is an interface that is a parent for all the collection class.  
![image](https://user-images.githubusercontent.com/46965212/123784324-f04b0400-d8f4-11eb-9d79-35ba27ed51ad.png)  

**What is the importance of IEnumerable interface?**  
We are able to iterate over a List, Array, etc using the forach loop.  
What makes it possible to iterate over the array.  
It is a method called **GetEnumerator**, defied in the IEnumerable interface. Each of the collections (IList, IDictionary) that are inheriting from the IEnumerable is supposed to have the GetEnumerator method implemented. 
It defines one method, GetEnumerator which returns an IEnumerator interface.
