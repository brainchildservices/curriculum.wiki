Slide 1

### Model Object creating requirements included in the given PPT:
   - [Learning Portal Plan.pptx](https://github.com/brainchildservices/Brainchildschool.in/files/6647575/Learning.Portal.Plan.pptx)

## Creation Process to follow:

1. Pull to main branch
2. Create new branch Database
3. Create Model Facilitator: 

## Slide 2

To create a model you can simply copy paste any of the existing model.cs file in the `Models` folder in solution explorer and rename it as per your requirement. Or you can simply right click on the models folder and add a file with `YourModelName.cs` and you can add content as per your requirement.

![image](https://user-images.githubusercontent.com/67912894/122010239-8c92e800-cdd8-11eb-85df-c4f4b709944c.png)

in the above example I've created Several model. 

## Slide 3

A property is like a combination of a variable and a method, and it has two methods: a get and a set method:

For Example:- Below Code is a Model Example for a CandidateDetails. 

        using System;
        using System.Collections.Generic;
        using System.ComponentModel.DataAnnotations;
        using System.ComponentModel.DataAnnotations.Schema;
        using System.Linq;
        using System.Threading.Tasks;

        namespace SimpleApp.Models
        {
            public class CandidateDetails
            {
                [Key]
                public int CandidateID { get; set; }
                [Required]
                public string EmailID { get; set; }
                [Phone]
                [Required]
                public string MobileNo { get; set; }
                public int TypeId { get; set; }
                [ForeignKey("TypeId")]
                public EducationLevel EducationLevel { get; set; }
                public Shedule Shedule { get; set; }
                [Required]
                public string Attendance { get; set; }
                [Required]
                public string Message { get; set; }
            }
        }

## Slide 4

You can use Above example as a basic template for your models, So create your own Model and required properties Facilitator. Below are the required properties you need to add in your model.

## Facilitator

Properties: FacilitatorID(int), FacilitatorName(varchar50), Qualification(Enum), Email(varchar50), ContactNO(varchar), Specialization(Enum), Password(varchar(20))
    
Qualification(Enum): Btech, Mtech, BCA, MCA, BSc, PhD, Others
Specialization(Enum): C#, HTML, CSS, JAVASCRIPT, SQL, ADO.NET, ASP.NET

## Course
 
* Create Model Course: 

Properties: CourseID(int), CourseName(varchar(50)), FacilitatorID(FKEY), CourseFee(int), Specialization(FKey), Schedule(Enum),
No of Seats(int)
    
Schedule(Enum): Fulltime, Parttime

## CourseContent

*  Create Model CourseContent:

Properties: CourseContentID(int), Section(nvarchar(50)), SubSection(nvarchar(50)),Assignments(nvarchar(50)),Index(nvarchar(50)), ContentType(enum), CourseID(Fkey), Content Order(int)

ContentType(enum): HTML, PDF,  Mark Down, Youtube Video, Assignments, Images

## Learner

*  Create Model Learner:
Properties: LearnerID(int), Qualification (nvarchar(50)), Email(nvarchar(50)), ContactNO(nvarchar(50)), CourseID(FKey), Password((nvarchar(20)), Assignment(FKey)

Commit and create pull request



