## C# - Dictionary

We had earlier looked at the collections ArrayList and Hashtable. They were Non-Generic collections as we could store any type of data in the same and we don't specify while creating the ArrayList and Hashtable that only this kind of specific value needs to be stored.  

With the introduction of Generics in C# 2.0, we can create type safe Collections.  
The Dictionary<TKey, TValue> is a generic collection that stores key-value pairs in no particular order.  It is quite similar to the non-generic hashtable.  
Dictionary is defined under System.Collection.Generic namespace. It is dynamic in nature means the size of the dictionary is grows according to the need.  

* In Dictionary, the key cannot be null, but value can be.  
* In Dictionary, key must be unique. Duplicate keys are not allowed if you try to use duplicate key then compiler will throw an exception.  
* In Dictionary, you can only store same types of elements.  
* The capacity of a Dictionary is the number of elements that Dictionary can hold  

![image](https://user-images.githubusercontent.com/46965212/123429724-e53a6000-d5e4-11eb-92bf-aa277b59cc77.png)  
![image](https://user-images.githubusercontent.com/46965212/123429782-fa16f380-d5e4-11eb-8784-e70260aab41f.png)  

References:  
https://www.youtube.com/watch?v=MQXOuYk8qtg  
https://www.geeksforgeeks.org/c-sharp-dictionary-with-examples/  
https://www.tutorialsteacher.com/csharp/csharp-dictionary  
https://www.geeksforgeeks.org/difference-between-hashtable-and-dictionary-in-c-sharp/  

