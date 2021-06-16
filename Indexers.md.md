### Indexers  

**What is an indexer?**  

_Example1:_  
We have a Marks class with fields englishMark, scienceMarks and mathsMark that needs to assigned value and retrieve value from another class.  
We are writing a program to store values to the fields of the class and then print it  
https://dotnetfiddle.net/KiaiDS  

Here we have to call each field value. But what if the fields are private which should be the case. 
One of the options for us is to define the fields are properties.  
The next option is for us to use Indexers.  

**How to declare an Indexer?**  
![image](https://user-images.githubusercontent.com/46965212/122198763-12856080-ceb7-11eb-8b72-29772707bdd7.png)  

The return type of the indexer is int because the dealing with fields(englishMark, scienceMarks and mathsMark) that are integers.  
The parameter type of the indexer is decided as integer so that we can access each field with an integer index
https://dotnetfiddle.net/ZXnRM7  
The index values doesn'thave to start at 0. We get to decide what index value points to which field.  
https://dotnetfiddle.net/zHOXuy  

In the same way, we used an integer to access the fields, we can use string or char or another datatype as index values to access the fields. In this case, the parameter type would change to string or char.  
https://dotnetfiddle.net/7jJRMy  


https://dotnetfiddle.net/CeFqha
https://dotnetfiddle.net/qKf7uG


