# What is Database?

Before we learn about a database, let us understand -

## What is Data?

In simple words, data can be facts related to any object in consideration. For example, your name, age, height, weight, etc. are some data related to you. A picture, image, file, pdf, etc. can also be considered data.

## Database

A database is a systematic collection of data. They support electronic storage and manipulation of data. Databases make data management easy.

Let us discuss a database example: An online telephone directory uses a database to store data of people, phone numbers, and other contact details. Your electricity service provider uses a database to manage billing, client-related issues, handle fault data, etc.

Let us also consider Facebook. It needs to store, manipulate, and present data related to members, their friends, member activities, messages, advertisements, and a lot more. We can provide a countless number of examples for the usage of databases.

## What is a Database Management System (DBMS)?

**Database Management System (DBMS)** is a collection of programs that enable its users to access databases, manipulate data, report, and represent data. It also helps to control access to the database. Database Management Systems are not a new concept and, as such, had been first implemented in the 1960s.

## Why use a database?

Databases are useful in many different scenarios for storing data. It is typical to use a database when different sets of data needs to be linked together, such as:

* Pupils in a school and their grades
* Customer records and sales information
* Patients’ and doctors’ records
* Transactions between different bank accounts
* Taxpayers and income tax payments

#

- Database Table creation should follow below given Details:

![image](https://user-images.githubusercontent.com/29180114/121878391-49c60700-cd29-11eb-88cd-b4b95bd0634a.png)

- Creation Process to follow:
1. Pull to main branch
2. Create new branch Database
3. Create Table Facilitator: 
    Fields: FacilitatorID(int), FacilitatorName(varchar50), Qualification(Enum), Email(varchar50), ContactNO(varchar), 
    Specialization(Enum), Password(varchar(20))
    
    Qualification(Enum): Btech, Mtech, BCA, MCA, BSc, PhD, Others
    Specialization(Enum): C#, HTML, CSS, JAVASCRIPT, SQL, ADO.NET, ASP.NET
    
4. Create INSERT, UPDATE, DELETE, SELECT SQL Commands for table Facilitator
5. Add dummy data to Facilitator, test SQL Commands for table Facilitator
6. Create Table Course: 
    Fields: CourseID(int), CourseName(varchar(50)), FacilitatorID(FKEY), CourseFee(int), Specialization(FKey), Schedule(Enum),
    No of Seats(int)
    
    Schedule(Enum): Fulltime, Parttime
7. Create Table CourseContent:
    Fields: CourseContentID(int), Section(nvarchar(50)), SubSection(nvarchar(50)),Assignments(nvarchar(50)),Index(nvarchar(50)),
    ContentType(enum), CourseID(Fkey), Content Order(int)
    ContentType(enum): HTML, PDF,  Mark Down, Youtube Video, Assignments, Images
8. Create Table Learner:
    Fields: LearnerID(int), Qualification (nvarchar(50)), Email(nvarchar(50)), ContactNO(nvarchar(50)), CourseID(FKey), 
    Password((nvarchar(20)), Assignment(FKey)
9. Insert dummy data on to the tables and 
10. Inside Database folder create another folder table include the create sql query of tables one by one inside that folder.
The file names to be saved as dbo.Name.sql
11.Inside Database folder create another folder SQLCommands include the create sql query commands that were used on the dummy data
 
Commit and create pull request