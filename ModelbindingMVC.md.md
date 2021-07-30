## **SLIDE-1**

# Model Binding

ASP.NET MVC model binder allows you to map Http Request data with the model. Http Request data means when a user makes a request with form data from the browser to a Controller, at that time, Model binder works as a middleman to map the incoming HTTP request with Controller action method

## **SLIDE-2**

## ASP.NET MVC Model Binder's Graphical flow

As we know once a user makes the HTTP request with form data, the request will redirect to the respective Controller Action method and Model. Once the request reaches the controller, the model binder will map the request with respective action method.

Basically, Model binder gives the option to map the http request with respective Controller’s action method and Model. It works like a middleman between View and Controller and Model.

![Screenshot 2021-06-19 at 12 31 24 PM](https://user-images.githubusercontent.com/67912894/122634212-86fc1180-d0fa-11eb-8b77-f293b47fc0c6.png)

ASP.net MVC provides various options to map the http request (browser request or form data) /view’s data to model properties via controller action method.

* Form Collection
* Model binding

#

## **SLIDE-3**

### Http request mapping using FormCollection in Asp.net mvc

FormCollection

The main objective of FormCollection class capture the  form’s input values  and  map with the respective controller’s action method & model’s data field

Let we see practical approach how form’s data will map using Form Collection class.

_**Step1**_

Open the VS 2013 and select the  ASP.NET web application.

![Screenshot 2021-06-19 at 12 36 20 PM](https://user-images.githubusercontent.com/67912894/122634349-510b5d00-d0fb-11eb-8297-3870d3905183.png)

## **SLIDE-3(DOWNWARDS)**

And select the MVC template with individual User account.

![Screenshot 2021-06-19 at 12 39 45 PM](https://user-images.githubusercontent.com/67912894/122634366-77c99380-d0fb-11eb-8890-60a16d8798c2.png)

Let add the home controller with index action method.

     public ActionResult Index()  
     {  
         return View();  
     }  
     /*Form data submission with simple type binding*/  
     [HttpPost]  
     public ActionResult Index(int Emp_Id, string Emp_Name, String Emp_Add)  
     {  
         ViewBag.SucessMessage = "Employee Info save" + Emp_Id;  
         return View();  
  
     }  

## **SLIDE-4**

_**Step 2**_

Creating the view

     @{  
         ViewBag.Title = "Home Page";  
     }  
  
     <div class="jumbotron">  
         <strong>ASP.NET MVC</strong>  
     </div>  
  
     <tr class="form-group">  
         @using (Html.BeginForm())  
         {  
             <table align="center">  
                 <tr >  
                     <td align="center">  
                         @Html.Label("EmployeeID:")  
                         @Html.TextBox("Emp_Id")  
                     </td>  
                 </tr>  
                 <tr>  
                     <td align="center">  
                         @Html.Label("EmployeeName:")  
                         @Html.TextBox("Emp_Name")  
                     </td>  
                 </tr>  
                 <tr>  
                     <td align="center">  
                         @Html.Label("EmployeeAdd:")  
                         @Html.TextBox("Emp_Add")  
                     </td>  
                 </tr>  
                 <tr>  
                     <td align="center">  
                         <input type="submit" value="Submit" class="btn-primary" />  
                     </td>  
                 </tr>  
                 <tr>  
                     <td>  
                         @ViewBag.SucessMessage  
                     </td>  
                 </tr>  
  
             </table>  
  
         }  

## **SLIDE-5**

_**Step3**_

Now our code is ready for run .press f5 and sees the output.

![Screenshot 2021-06-19 at 12 39 45 PM](https://user-images.githubusercontent.com/67912894/122634487-1950e500-d0fc-11eb-8d17-26bf88a77d5e.png)

Now let understand the code flow. Once we enter the input values and submit the data, form collection will capture these input values and hit the respective controller action method.

## **SLIDE-5(DOWNWARDS)**

For better understanding I have put the debugger breakpoint   in post Index action method .

![Screenshot 2021-06-19 at 12 45 14 PM](https://user-images.githubusercontent.com/67912894/122634519-38e80d80-d0fc-11eb-9880-74a860201f2c.png)

Ones we click on the submit button control will go to Post Index action method with the captured form’s data.

## **SLIDE-5(DOWNWARDS)**

![Screenshot 2021-06-19 at 12 46 06 PM](https://user-images.githubusercontent.com/67912894/122634539-5a48f980-d0fc-11eb-9d20-6af3f93cff35.png)

Now we can see that Form Collection captures the form’s data value.

Cons of form collection:

1. It’s not suitable if our number of input field increases
1. In form collection data mapping approach, we need to do extra type casting work. As we see in the above example, before assigning the value into respective data variable we need to do type casting. 

So to overcome these scenarios ASP.net MVC provides the model binder concept.

#

## **SLIDE-6**

### **Http request mapping using  ASP.net MVC model Binder with class type**
 
In Model binder we need to create the Model class with required data field and after that we  can pass this Model class’s object  into  controller’s action method for  data mapping.
Let’s understand the above statement with practical example.

_**Step1**_

Create the Model Class with name EmployeeModel. Go to Model’s folder and add the model class like below snapshot.

![Screenshot 2021-06-19 at 12 48 47 PM](https://user-images.githubusercontent.com/67912894/122634599-b57aec00-d0fc-11eb-9a7f-2856f912c065.png)

## **SLIDE-7**

_**Step 2**_

Model class(EmployeeModel) add the required filed. 

     using System;    
     using System.Collections.Generic;    
     using System.Linq;    
     using System.Web;    
     namespace MVC_ModelBinding.Models    
     {    
         public class EmployeeModel    
         {    
             public int Emp_Id { get; set; }    
             public string Emp_Name { get; set; }    
             public string  Emp_Add { get; set; }   
         }    
     } 

## **SLIDE-8**

_**Step 3**_

Now we need to add the reference of this model in to Controller with help of using statement. Now we need to pass the  EmployeeModel's object  as parameter into Index  Action method, so that  our form’s data/http request data will be map, below is the code

     [Httppost]     
     public ActionResult Index(EmployeeModel obj)    
     {  
         ViewBag.SucessMessage = "Employee Info save" +"-" + obj.Emp_Id;    
         return View();   
     } 

_Note_

ASP.net MVC uses the System.Web.MVC.DeafulBinder.

Let put the debugger and see the capture values.

![Screenshot 2021-06-19 at 12 51 19 PM](https://user-images.githubusercontent.com/67912894/122634660-0f7bb180-d0fd-11eb-8a36-83caa0ba8b5d.png)

## **SLIDE-8(DOWNWARDS)**

Click the submit button.

![Screenshot 2021-06-19 at 12 51 57 PM](https://user-images.githubusercontent.com/67912894/122634673-26220880-d0fd-11eb-8218-74cdd79786b8.png)

Now we can see the model binder capture value, which will map into our Employee Model’s class field.

#

## **SLIDE-9**

### **ASP.net MVC Model Binder with UpdateModel function**

UpdateModel() function observe the all  form’s input value/HttpRequest and updates into the model class.

Note

In Update Model concept instead of passing the Model class’s object   as parameter in Action method, we will pass the Model class’s object   as parameter in UpdateModel ()

Let understand with example, 

     [HttpPost]    
     /* Binding With Update model*/    
     public ActionResult Index()    
     {    
         if (ModelState.IsValid)    
         {    
             EmployeeModel obj=new EmployeeModel();    
             UpdateModel(obj);    
             ViewBag.SucessMessage = "Employee Info save" + "-" + obj.Emp_Id;    
             return View();    
         }    
         return View();  
     } 

Now once we compile this code we will get the below compile time error (same name index method). To remove this error we need to use the Action Name attribute.

## **SLIDE-10**

Action Name attribute is responsible for changing the action method name.

![Screenshot 2021-06-19 at 12 53 50 PM](https://user-images.githubusercontent.com/67912894/122634717-697c7700-d0fd-11eb-87c6-63bef5f69c12.png)

     [HttpPost]  
     [ActionName("Index")]  
     public ActionResult Index_Post()  
     {  
         if (ModelState.IsValid)  
         {  
             EmployeeModel obj=new EmployeeModel();  
             UpdateModel(obj);  
             ViewBag.SucessMessage = "Employee Info save" + "-" + obj.Emp_Id;  
             return View();  
         }  
         return View();  
     }  

## **SLIDE-11**

Now with the help of above code that error will not come . Let's put the debugger and see the flow of UpdateFunction.

![Screenshot 2021-06-19 at 12 55 01 PM](https://user-images.githubusercontent.com/67912894/122634728-93ce3480-d0fd-11eb-839e-b23d8f51e468.png)

![Screenshot 2021-06-19 at 12 55 38 PM](https://user-images.githubusercontent.com/67912894/122634738-aba5b880-d0fd-11eb-8bb4-1444743848cb.png)

#

## **SLIDE-12**

### **Model Class validation using ModelState.IsValid property**

ModelState.IsValid is responsible for the Model data validation.

Suppose that If we will enter the wrong data which will not map with Model class Field data type at that time it will return false.

Let's take the below example. Here our EmployeId is an integer type which will map with Our EmployeeModel class data field  Emp_Id  as integer type.

Now if we enter the EmployeeID as starting at that time it will throw the exception and ModelState will return as False.

![Screenshot 2021-06-19 at 12 59 31 PM](https://user-images.githubusercontent.com/67912894/122634849-5027fa80-d0fe-11eb-8dd2-59689d89c038.png)

## **SLIDE-12(DOWNWARDS)**

Now click on the submit button it will return as False, it means our input data is wrong.

![Screenshot 2021-06-19 at 12 59 53 PM](https://user-images.githubusercontent.com/67912894/122634851-5322eb00-d0fe-11eb-88b9-6a823b0bc7e8.png)

## **SLIDE-12(DOWNWARDS)**

Now if we enter the correct data we will not get that error.

![Screenshot 2021-06-19 at 1 00 09 PM](https://user-images.githubusercontent.com/67912894/122634854-55854500-d0fe-11eb-8704-1e0f04a6c43d.png)


* REF LINK:
   * https://www.c-sharpcorner.com/article/introduction-to-asp-net-mvc-model-binding/