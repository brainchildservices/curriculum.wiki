- Database creating requirements included in the given PPT:
   - [Learning Portal Plan.pptx](https://github.com/brainchildservices/Brainchildschool.in/files/6647575/Learning.Portal.Plan.pptx)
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