## Slide1

# Definite Assignment Rule

Let's take a look at the example given below in the C# Language; it has a main method having an unassigned variable named "price" but when we run this, a "compile-time error" is issued. Look at the image given below.

![image](https://user-images.githubusercontent.com/67912894/124253099-4c0bcc00-db45-11eb-93ba-99c026141c9d.png)

## Slide 1 Downwards

Try to assign a value to the ariable `price` and look at the output, an error is issued. Look at the image below.

![image](https://user-images.githubusercontent.com/67912894/124253181-647be680-db45-11eb-8f51-76577c73a444.png)

## Slide 2 

## So, finally at the end we have the following points.

* A variable must be definitely assigned at each location where it's value is obtained.
* A variable must be definitely assigned at each location where it is passed as a reference parameter.
* All output parameters of a function member must be definitely assigned at each location where the function member returns.
* The "this" variable of a "struct-type" instance constructor must be definitely assigned at each location where that instance constructor returns.

