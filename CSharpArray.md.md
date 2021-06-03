### C# Arrays

An array is a group of like-typed variables that are referred to by a common name.  
And each data item is called an element of the array. The data types of the elements may be any valid data type like char, int, float, etc.  

**Declaring different types of arrays.**  
https://dotnetfiddle.net/dDMok8

**3 Different ways to declare and initialize an array.**  
https://dotnetfiddle.net/N0RLC1 

**Access the Elements of an Array**  
You access an array element by referring to the index number.
Index number of the array start from 0.  
https://dotnetfiddle.net/3C5biN

**Array Length**  
To find out how many elements an array has, use the _Length_ property:  
https://dotnetfiddle.net/ozKTwF  
First element of the array is at index 0 and the last element of the array is at index (array.Length-1)

**Loop Through an Array**  
You can loop through the array elements with the for loop, and use the Length property to specify how many times the loop should run.
https://dotnetfiddle.net/3MWLDZ

Simple Exercise:
1. Declare an integer array of size 7. Save values to each index, one by one. Print values at index 2, 4, 6 one by one.
2. Declare a string array of size 10. Save values to each index, one by one. Print values at index 0, 1, 9 one by one.
3. Declare an integer array of size 10. Save values to each index, one by one. Check if the value at index 4 is even.
4. Declare an integer array of size 8. Save values to each index, one by one. Check if the value at index 6 is odd.
5. Declare an integer array of size 10. Save values to each index, one by one. Check if the value at index 7 is prime.
6. Declare an integer array of size 10. Save values to each index, one by one. Find the factorial of value at index 9.


Exercise:

1. Write a program that stores first 50 odd numbers to an array. Print the elements of the array using a different loop.  

2. Write a program that stores even numbers from 200 to 300 in  an array. Print the elements of the array using a different loop.  

3. Write a program that stores prime numbers from 1 to 100 in  an array. Print the elements of the array using a different loop.  

4. Declare an int array of size 10. Take the input from the user and store it to the array. 
* 4.1 Print all the elements of the array.  
* 4.2 Print first 4 elements of the array.  
* 4.3 Print last 4 elements of the array.  
* 4.4 Print elements from index 2 to 8 of the array.  

Q5: Write a program to accept 10 numbers from the user and store it to an array. Print the largest number in the array

Q6: Write a program that first takes the size of the array as an input from the user. Create an array with with the specified size. In another for loop add all the elements of the array. Print the sum of elements of the array  
Test Data:  
Enter the size of Array:  4  
Enter elements of array: 1  
2  
4  
6  
Expected:  
Sum of elements of array is: 13  

Q7: Write a program that takes 10 elements from the user and saves it to array1. Declare another array array2. Copy the contents of array1 to array 2. Print elements of array2

Q8: Write a program that takes 10 elements from the user and saves it to array1. Declare another array array2. Copy the contents of array1 to array 2 in reverse order. Print elements of array2

Q9.1: Write a program that takes 13 elements from the user and saves it to array1. Declare another array array2. Copy the contents of array1 to array 2 in reverse order. Print elements of array2

Q9.2: Write a program that takes size of the array from the user. Create a1 array with the size and store the elements input by the user. Declare another array array2. Copy the contents of array1 to array 2 in reverse order. Print elements of array2

Q10: Write a program that first takes the size of the array as an input from the user. Create an array with with the specified size. Allow the user to input the array values. Count the number of even and odd elements in the array.

Q11: Write a program that first takes the size of the array as an input from the user. Create an array with with the specified size. Create two different arrays, arrayEven and arrayOdd that stores even and odd numbers respectively from the original array.

Q12: There are two arrays: array1 and array2. The user gets the option to select the size of the array. Get the values of array 1 and arraay2 from the user. Combine both arrays to make a single array, array 3. Print array3

Q13.1 Write a program to take size of array as input from the user, store elements to array 1. Check the prime numbers in array1 and print them.  
Q13.2 Write a program to take size of array as input from the user, store elements to array 1. Check the prime numbers in array1 and store it to array2. Print array2  
Q13.3 Write a program to take size of array as input from the user, store elements to array 1. Check the prime numbers in array1 and store it to array2. Reverse array2 and store it to array3. Print array3  

Q14. Write a program to take size of array as input from the user, store elements to array 1. Find prime numbers from 100 to 200 in array 2. Copy array1 and array2 to array3. Print array3.

Q15. Write a program to find even numbers from 100 to 200 in array1. Find odd numbers from 200 to 300, store in array2. Reverse array 2 and store to array3. Copy array1 and array3 to array4. Print array4.

Q16. Write a program to find even numbers between n1 and n2(excluding n1 and n2), store to an array and print the array, where are n1 and n2 are two numbers input by the user.
If the user gives n1 as 10 and n2 as 20. You need to find the even numbers between 10 and 20 and store to array

Q17. Write a program to find prime numbers between n1 and n2(excluding n1 and n2), store to an array and print the array, where are n1 and n2 are two numbers input by the user.
If the user gives n1 as 10 and n2 as 20. You need to find the prime numbers between 10 and 20 and store to array

Q18. Write a program to find prime numbers between n1 and n2(excluding n1 and n2), store to an array1; find the even numbers between n3 and n4(excluding n3 and n4) store to an array2, where are n1, n2,n3,n4  are four numbers input by the user. Reverse array1 and array2 and store to array3 and array4 respectively. Combine array3 and array4 to array5. Print array5

**Sorting Algorithms:**  

Sorting algorithms are a set of instructions that take an array or list as an input and arrange the items into a particular order.  

Some of the most common sorting algorithms we are going to learn are :  

* Selection Sort  : Smallest number is found and saved to the start of the index on first iteration. In the next iteration, the next smallest number is found and is saved to the second index and so on.
* Bubble Sort  
* Insertion Sort  
* Merge Sort 
* Quick Sort  

Simple Exercise to be completed before learning Sorting Algorithms:  

Q1: Take the size of array as input from user. Prompt user to enter elements to the array. Prompt user to enter any number. Create a program that checks if the number input by the user is present in the array and at which index.  
Test Data:  
Enter the size of array: 4  
Enter elements to array:  
1  
14  
15  
17  
Enter the element to be searched: 17  
Expected Output:  
Found 17 at index 3  
--------  
Enter the size of array: 3  
Enter elements to array:  
1  
13  
10  
Enter the element to be searched: 17  
Expected Output:  
17 not found in the array  
--------------------------------------------------------------------  
Q2: Take the size of array as input from user. Prompt user to enter elements to the array. Prompt user to enter two index numbers. Write a program that the numbers at the index position provided by the user: Print the array with swapped numbers  
Test Data:  
Enter the size of array: 4  
Enter elements to array:  
1  
14  
15  
17  
Enter the index to be swapped:  
1  
3  
Expected Output:  
Array after swapping is  
1 17 15 14  
--------  
Enter the size of array: 6  
Enter elements to array:  
1  
13  
10  
6   
8  
78  
Enter the index to be swapped:  
0  
3  
Expected Output:  
Array after swapping is  
6 13 10 1 8 78  
--------------------------------------------------------------------  
Q3: Take the size of array as input from user. Prompt user to enter elements to the array. Write a program to print the largest number in the array  
Test Data:  
Enter the size of array: 4  
Enter elements to array:  
1  
14  
15  
17  
Expected Output:  
Largest number is: 17  
--------------------------------------------------------------------
Q3: Take the size of array as input from user. Prompt user to enter elements to the array. Write a program to print the smallest number in the array
Test Data:  
Enter the size of array: 4  
Enter elements to array:  
1  
14  
-15  
17  
Expected Output:  
Smallest number is: -15  
--------------------------------------------------------------------
Q4: Take the size of array as input from user. Prompt user to enter elements to the array. Write a program to print the second largest number in the array  
Test Data:  
Enter the size of array: 4  
Enter elements to array:  
1  
14  
-15  
17  
Expected Output:  
2nd largest number is: 14  













