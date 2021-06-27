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

**How to create a Dictionary?**  
* We have to add using Collections.Generic to create a Dictionary.  
* Dictionary can be created using the new keyword and Dictionary class. 
* Since its a Generic Collection, we need to specify the data type of the Key and Value in angle brackets after Dictionary.  

`Dictionary<KeyDataType, ValueDataType> DictionaryName = new Dictionary<string,string> ();`  	
https://dotnetfiddle.net/7WV6lN  

**How to Add elements to a Dictionary?**
Items can be added to the Dictionary using the Add Method. The Add method has two parameters, a key and a value.  
`DictionaryName.Add(Key, Value);`  
The Key and the Value should match the datatype when the Dictionary was defined.  
https://dotnetfiddle.net/TJs8PZ  
* Key cannot be null (System.ArgumentNullException: Value cannot be null. (Parameter 'key'))  
https://dotnetfiddle.net/u9vG1h  
* Value can be null  
https://dotnetfiddle.net/2hq3QL  
* Key cannot be duplicate (System.ArgumentException: An item with the same key has already been added)  
https://dotnetfiddle.net/o8383G  
* Value can be duplicate  
https://dotnetfiddle.net/6nv10h  

**How to count the number of items in Dictionary?**  
The number of elements in a Dictionary can be counted using the Dictionary.Count property.  
Count: Gets the number of elements actually contained in the Dictionary.  
https://dotnetfiddle.net/bfAwHs  

**What elements can be stored to a Dictionary?**  
Dictionary.Add property allows us to add objects that have the same datatype when the Dictionary declaration was made.  
https://dotnetfiddle.net/q857ry  
If the datatype of the Key and the value in Add method doesn't match the datatype of Key and Value in Dictionary declaration, error is thrown.  
https://dotnetfiddle.net/k22wpF  

How to access/read elements in a Dictionary?

Elements of the Dictionary can be accessed using the [] and the key value.
`DictionaryName[key];`  
https://dotnetfiddle.net/N9MHvT  

We can iterate through the Dictionary using the for each loop.
We would use the .Key and .Value property for that and using the DictionaryEntry object
https://dotnetfiddle.net/SbCQTz








References:  
https://www.youtube.com/watch?v=MQXOuYk8qtg  
https://www.geeksforgeeks.org/c-sharp-dictionary-with-examples/  
https://www.tutorialsteacher.com/csharp/csharp-dictionary  
https://www.geeksforgeeks.org/difference-between-hashtable-and-dictionary-in-c-sharp/  
https://www.geeksforgeeks.org/c-sharp-dictionary-add-method/

