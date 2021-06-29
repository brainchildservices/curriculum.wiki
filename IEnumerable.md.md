## IEnumerable in C#  

IEnumerable in C# is an interface that is a parent for all the collection class.  

![image](https://user-images.githubusercontent.com/46965212/123792503-4d978300-d8fe-11eb-9a5a-e37dc7f7dfcf.png)  
![image](https://user-images.githubusercontent.com/46965212/123793316-32794300-d8ff-11eb-9f4d-cc4fe2f69a83.png)

**What is the importance of IEnumerable interface?**  
We are able to iterate over a List, Array, etc using the forach loop.  
What makes it possible to iterate over the array.  
It is a method called **GetEnumerator**, defied in the IEnumerable interface.  
Each of the collections (IList, IDictionary) that are inheriting from the IEnumerable is supposed to have the GetEnumerator method implemented. 
It defines one method, GetEnumerator which returns an **IEnumerator** interface.  

In Visual Studio create a List. Right click and click on "Go to Defintion". We could see that the class List inherits the IEnumerable interface.  
Right click on IEnumerable and click on "Go to Defintion".  
Here we could see the IEnumerable which has only one method GetEnumerator() with return type IEnumerator.  

**Key Points**  
* IEnumerable interface contains the System.Collections.Generic namespace.  
* IEnumerable interface is a generic interface that allows looping over generic or non-generic lists.  
* IEnumerable interface Returns an enumerator that iterates through the collection.  

**IEnumerator**  
The enumerator is an object that can return each item in a collection, one by one,in order, as they’re requested. The enumerator “knows” the order of the items and keeps track of where it is in the sequence. It then returns the current item when it is requested.  
Right-click and go to IEnumerator and click on "Go to Defintion".  
![image](https://user-images.githubusercontent.com/46965212/123796237-89cce280-d902-11eb-8206-c692ddcb820e.png)  
It has two methods called MoveNext and Reset. It has a property called Current.  



References:  
https://www.youtube.com/watch?v=zyhGO4GXTQI  


