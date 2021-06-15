- Model Object creating requirements included in the given PPT:
   - [Learning Portal Plan.pptx](https://github.com/brainchildservices/Brainchildschool.in/files/6647575/Learning.Portal.Plan.pptx)

- Creation Process to follow:
1. Pull to main branch
2. Create new branch Database
3. Create Model Facilitator: 

To create a model you can simply copy paste any of the existing Page in the `Pages` folder in solution explorer and rename it as per your requirement.

then expand the page in the solution explorer, as per the Area Calculator you can see a page Names `Area.cshtml` once you expand it you can see another file named `Area.cshtml.cs` 

![image](https://user-images.githubusercontent.com/67912894/122007007-222c7880-cdd5-11eb-8a7f-3e22c0e2a206.png)

in `Area.cshtml.cs` you can add  properties or action methods as per your requirement.

A property is like a combination of a variable and a method, and it has two methods: a get and a set method:

For Example:- Below Code is a Model Example for an Area Calculator. 

        using System;
        using System.Collections.Generic;
        using System.Linq;
        using System.Threading.Tasks;
        using Microsoft.AspNetCore.Mvc;
        using Microsoft.AspNetCore.Mvc.RazorPages;
        using Microsoft.Extensions.Logging;

        namespace newWebapp.Pages
        {
            public class AreaModel : PageModel
            {
                private readonly ILogger<AreaModel> _logger;

                public int Length { get; set; }
                public int Width { get; set; }
                public int Result { get; set; }

                public AreaModel(ILogger<AreaModel> logger)
                {
                    _logger = logger;
                }

                public void OnGet()
                {
                }
                public void OnPost()
                {
                        int length = Int32.Parse(Request.Form["Length"]);
                        int width = Int32.Parse(Request.Form["Width"]); 
                        int TotalArea = length * width;
                        this.Result = TotalArea;
                }
            }
        }


in the Above example I've created 3 Properties,

*   public int Length { get; set; }
*   public int Width { get; set; }
*   public int Result { get; set; }

So create your own Model and required properties Facilitator.

## 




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



