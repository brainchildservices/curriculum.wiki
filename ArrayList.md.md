## C# | ArrayList Class  

It represents an ordered collection of an object that can be indexed individually.  
It is basically an alternative to an array. However, unlike array you can add and remove items from a list at a specified position using an index and the array resizes itself automatically.  
It also allows dynamic memory allocation, adding, searching and sorting items in the list.  

**Difference between Array and ArrayList**  
![image](https://user-images.githubusercontent.com/46965212/123094398-788b5e00-d44a-11eb-9fa9-e83c169634d5.png)  

**How to create an ArrayList?**  
> For using ArrayList we need to add the **System.Collections** namespace  
> For creating an ArrayList the **new** keyword is used  to declare an object of ArrayList  
Two ways to create an ArrayList:  
1. Without specifying the capacity of the ArrayList  
https://dotnetfiddle.net/NIkHV0  
2. By specifying the capacity of the ArrayList  
https://dotnetfiddle.net/hr8CfJ  

**How to Add elements to an ArrayList?**  
> Elements can be added to the ArrayList using the ArrayList.Capacity property.  

**How to find the capacity an ArrayList?**  
> The capacity property in ArrayList class gets or sets the number of elements that the ArrayList can contain.  
* The capacity of an ArrayList can be found using the ArrayList.Capacity property.  
> If the capacity of the ArrayList is not specified at the time of the creation of the ArrayList and no elements are added to it, the capacity of the ArrayList would be 0. 
https://dotnetfiddle.net/uINKBt  

> After adding one element to the array, the capacity is automatically increased to 4.  
https://dotnetfiddle.net/JdNI49  

> Once the ArrayList is about to store the 5th element, the capacity is increased to 8  
https://dotnetfiddle.net/0O5LsW  

> Once the ArrayList is about to store the 9th element, the capacity is increased to 16  
https://dotnetfiddle.net/tYKHZo  

> Once the ArrayList is about to store the 17th element, the capacity is increased to 32 and so on....  

> For ArrayList whose capacity is initialized at the time of creation, the capacity increases in the order of the capacity specified at the stage of creation.  
https://dotnetfiddle.net/CFpClR  

**What elements can be stored to an ArrayList?**  
ArrayList.Add property allows us to add any object to the ArrayList  
https://dotnetfiddle.net/wJ5tN8

**How to access elements an ArrayList?**  





References:  
https://www.youtube.com/watch?v=sqKcvVMz5AM  
https://www.geeksforgeeks.org/how-to-create-the-arraylist-in-c-sharp/  
https://www.tutorialspoint.com/What-is-the-Capacity-property-of-an-ArrayList-class-in-Chash  
https://www.geeksforgeeks.org/c-sharp-arraylist-class/  
https://www.tutorialspoint.com/csharp/csharp_arraylist.htm  

