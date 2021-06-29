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
The **CompareTo **method of the IComparable interface returns an int value that shows how two elements are related.  
* Sorting the List objects by ID:  
https://dotnetfiddle.net/ymdYZO  

* Sorting the List objects by Name:  
Comparing Strings Eg:  
https://dotnetfiddle.net/HMpl9X  
Sorting the List objects by Name  
https://dotnetfiddle.net/rProTh  

**IComparer Interface:**  
IComparable is going to help until you have complete control of user-defined class, but let's say you want to apply sorting on a class on which you don't have control.  Meaning you can't change the implementation of a class; e.g., when you access some class from DLL, you can use them but you can't change their implementation.  

In order to achieve sorting on such classes, the IComparer interface is used.   
IComparer interface has **method Compare**. This method compares two objects and returns a value indicating whether one is less than, equal to or greater than other.  
1. Create a class that inherits IComparer interface  
2. Implement the method Compare in the created class to return an int value  
3. Create object of the class 
4. The overloads of the Method Sort can take  IComparer. So pass the created object as parameter to the Sort method.  
https://dotnetfiddle.net/p3u668  

Exercises:  
1. Write a program to create a List of class Employee.  
Employee class has properties: Name(string), age(short), Identity(int) , DOB(DateTime), Designation(string)  
Create a List of employees, Add new employees.  
Use IComparable interface to Sort by Name, Age, Identity, DOB and Designation.  
Print results to show result of sorting by each field.

2. Write a program to create a List of class Student.
Studentclass has properties: Name(string), age(short), Marks(int) , grade(char)
Create a List of Student, Add new Students.  
Use IComparer interface to Sort by Name, age, Marks, grade
Print results to show result of sorting by each field.




References:  
https://www.c-sharpcorner.com/article/icomparable-vs-icomparer-interface-in-c-sharp/  
https://www.csharpstar.com/difference-between-icomparable-and-icomparer-interface-csharp/   
https://www.youtube.com/watch?v=aBXoqJRMToQ&t=809s  
https://stackoverflow.com/questions/10160770/how-to-print-list-as-table-in-console-application  
https://www.c-sharpcorner.com/UploadFile/mahesh/compare-strings-in-C-Sharp/   