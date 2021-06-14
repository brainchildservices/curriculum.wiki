- Model Object creating requirements included in the given PPT:
   - [Learning Portal Plan.pptx](https://github.com/brainchildservices/Brainchildschool.in/files/6647575/Learning.Portal.Plan.pptx)

- Creation Process to follow:
1. Pull to main branch
2. Create new branch Database
3. Create Model Facilitator: 
    Properties: FacilitatorID(int), FacilitatorName(varchar50), Qualification(Enum), Email(varchar50), ContactNO(varchar), 
    Specialization(Enum), Password(varchar(20))
    
    Qualification(Enum): Btech, Mtech, BCA, MCA, BSc, PhD, Others
    Specialization(Enum): C#, HTML, CSS, JAVASCRIPT, SQL, ADO.NET, ASP.NET
    
4. Create Model Course: 
    Properties: CourseID(int), CourseName(varchar(50)), FacilitatorID(FKEY), CourseFee(int), Specialization(FKey), Schedule(Enum),
    No of Seats(int)
    
    Schedule(Enum): Fulltime, Parttime
5. Create Model CourseContent:
    Properties: CourseContentID(int), Section(nvarchar(50)), SubSection(nvarchar(50)),Assignments(nvarchar(50)),Index(nvarchar(50)),
    ContentType(enum), CourseID(Fkey), Content Order(int)
    ContentType(enum): HTML, PDF,  Mark Down, Youtube Video, Assignments, Images
6. Create Model Learner:
    Properties: LearnerID(int), Qualification (nvarchar(50)), Email(nvarchar(50)), ContactNO(nvarchar(50)), CourseID(FKey), 
    Password((nvarchar(20)), Assignment(FKey)

 
Commit and create pull request