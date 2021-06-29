## IComparable Vs IComparer Interface In C#  

**Q: How do we sort a list of integers?**  
We just use the Sort method to sort the integer elements.  
https://dotnetfiddle.net/DUN0oz  

**Q: How do we Sort a User Defined User Defined List of objects?**  
We have a student class with few properties. We create list of Student objects and Add it to StudentList in the main method.  
https://dotnetfiddle.net/Nd1LLK  

Let's see what happens when we try to sort the StudentList.  
https://dotnetfiddle.net/OOdzug  
Error: _System.InvalidOperationException: Failed to compare two elements in the array. System.ArgumentException: At least one object must implement IComparable._  

For the ordered data types like numbers or strings, comparison can be done easily.  
As there can be many different data members for the object, comparison of two objects cannot be done directly.  

**IComparable**  
We can see from the error that it is asking to implement IComparable.  
IComparable interface is used to sort elements and compare the current instance with another object of the same type.  
The CompareTo method of the IComparable interface returns an int value that shows how two elements are related.  
* Sorting the List objects by ID:  
https://dotnetfiddle.net/ymdYZO  

* Sorting the List objects by Name:  
Comparing Strings Eg:  
https://dotnetfiddle.net/HMpl9X  
Sorting the List objects by Name  
https://dotnetfiddle.net/rProTh  




References:  
https://www.c-sharpcorner.com/article/icomparable-vs-icomparer-interface-in-c-sharp/  
https://www.csharpstar.com/difference-between-icomparable-and-icomparer-interface-csharp/   
https://www.youtube.com/watch?v=aBXoqJRMToQ&t=809s  
https://stackoverflow.com/questions/10160770/how-to-print-list-as-table-in-console-application  