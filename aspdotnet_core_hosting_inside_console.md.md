## **SLIDE-1**

## STARTING ASPDOTNET CORE HOSTING INSIDE CONSOLE
 
 
In aspdotnet core application program.cs is one of the most important file. Program.cs is the file where the hosting of aspdotnet core application is getting started.

![image](https://user-images.githubusercontent.com/29180114/127449305-570917bd-38a9-49f4-a966-9e1cfc5f1075.png)

Line 16 in Main method is the actual code needed to host any aspdotnet core application. Without that line of code, no hosting can be done.

![image](https://user-images.githubusercontent.com/29180114/121341252-1ad11f00-c93e-11eb-893d-4cda663056a2.png)


## **SLIDE-2**

![image](https://user-images.githubusercontent.com/29180114/127449687-452cf8b7-3e34-4f03-9d2d-d27b9e30ce23.png)

With a breakpoint in line 16 while debugging , will hit in line 16 first.


After line 16 , flow will get in to the CreateHostBuilder method. Then line 23 will access the Startup file, where all services and middleware is got accessed.

![image](https://user-images.githubusercontent.com/29180114/127449792-9e3717ed-a265-4955-b9ca-d5b4872bf4ae.png)

## **SLIDE-2(DOWNWARDS)**

In Startup.cs file ConfigureServices used to access needed services for the application. Here in a simple aspdotnet core application, Razorpages got accessed by the Line 26 inside ConfigureServices method to get Razorpages in that application.

![image](https://user-images.githubusercontent.com/29180114/127449899-d5a415e0-513d-4ce3-bac4-2b0380a33b0a.png)



details included in Doc:
https://docs.google.com/document/d/10HsxrCSd-vGXThct0QfaglxKQ0Rq-4lmd2R0ntL5JD8/edit?usp=sharing

