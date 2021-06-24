## Hashtable Class

* The Hashtable is a **non-generic** collection that stores key-value pairs.   
* It uses the key to access the elements in the collection.  
* It optimizes lookups by computing the hash code of each key and stores it in a different bucket internally and then matches the hash code of the specified * key at the time of accessing values.  
* It is defined in the System.Collections namespace
* A Hashtable implements IDictionary interface. 
* Keys must be unique and cannot be null.  
* Values can be null or duplicate.  
  
**How to create a Hashtable?**  
We have to add using System.Collections to create a Hashtable.  
Hashtable can be created using the new keyword and Hashtable class.  
`Hashtable HashTableName = new Hashtable();`  
https://dotnetfiddle.net/T29F9s  

**How to Add elements to a Hashtable?**  
Items can be added to the Hashtable using the Add Method. The Add method has two parameters, a key and a value.  
`HashTableName.Add(Key, Value);`  
https://dotnetfiddle.net/k9HBrY  
* Key and Value can be any object.
* Key cannot be duplicate  : System.ArgumentException: Item has already been added
https://dotnetfiddle.net/ozk9X4  
* Value can be duplicate  
https://dotnetfiddle.net/nvkhyW  

**How to count the number of elements in a Hashtable?**  
The number of elements in an Hashtablecan be counted using the Hashtable.Count property.
Count: Gets the number of elements actually contained in the Hashtable.
https://dotnetfiddle.net/XGk4h3  

**What elements can be stored to a Hashtable?**  
Hashtable.Add property allows us to add any object value and any object key to the Hashtable  
https://dotnetfiddle.net/rTBCQK  

**How to access/read elements in a Hashtable?**  
* Elements of the Hashtable can be accessed using the [] and the key value.  
`HashTableName[key];`  
https://dotnetfiddle.net/wOQwah  

* We can iterate through the Hashtable using the for each loop.  
We would use the **.Key and .Value property** for that and using the **DictionaryEntry object**  
Key: Gets an ICollection containing the keys in the hash table.  
Value: Gets an ICollection containing the values in the hash table.  
https://dotnetfiddle.net/SbCQTz  





References:  

https://www.c-sharpcorner.com/UploadFile/e83792/CSharp-HashTable/  
https://www.c-sharpcorner.com/blogs/hashtable-in-c-sharp-with-example  
https://www.geeksforgeeks.org/c-sharp-hashtable-with-examples/  
https://www.dotnetperls.com/hashtable#:~:text=You%20can%20loop%20through%20the,DictionaryEntry%20in%20a%20foreach%2Dloop.&text=DictionaryEntry%20In%20foreach%20we%20use,the%20key%20and%20the%20value.  
https://docs.microsoft.com/en-us/dotnet/api/system.collections.hashtable?view=net-5.0  
https://www.tutorialspoint.com/csharp/csharp_hashtable.htm  







