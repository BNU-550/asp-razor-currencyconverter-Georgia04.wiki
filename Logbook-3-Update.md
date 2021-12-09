# CO550 ASP.NET Web Applications

# ASP.Net Web Applications
## Task 1 (4 marks) Scaffolding
 
Research and explain what ASP.NET Scaffolding is and why it is useful

**Answer:** ASP.NET Scaffolding is a code generation framework for ASP.NET Web applications. You can add scaffolding to your project when you want to quickly add code that interacts with data models. Using scaffolding can reduce the amount of time to develop standard data operations in your project. Scaffolding is a technique used by many MVC frameworks like ASP.NET MVC, Ruby on Rails, Cake PHP and Node.JS etc., to generate code for basic CRUD (create, read, update, and delete) operations against your database effectively. Scaffolding consists of page templates, entity page templates, field page templates, and filter templates. These templates are called Scaffold templates and allow you to quickly build a functional data-driven Website.

## Task 2 (8 marks) – Showing Related Data

[Part 2, Razor Pages Contoso](https://docs.microsoft.com/en-us/aspnet/core/data/ef-rp/crud?view=aspnetcore-5.0#overposting)     
[Part 2, MVC Contoso](https://docs.microsoft.com/en-us/aspnet/core/data/ef-mvc/crud?view=aspnetcore-5.0)

Modify the Student Details page so that it shows the student details together with
their enrolled course details on the one page/view

**Note:** Problem with pushing form Visual Studio inti github.




## Task 3 (4 marks) Overposting

Explain what over posting is and how to protect against it.

**Answer:**  Over posting is a type of attack targeting ASP.NET Core web applications where a malicious user exploits the MVC model link by manipulating HTML code. Some ways to protect against this is to use data annotations to enforce data validation on models, "BindAttribute" in the IActionResult method of the page to create a list of allowed properties that are linked by incoming requests and / or have a base class from which they inherit the other models.



## Task 4 (20 marks) – Sort, Filter, Paging and Group

Complete all the steps outlined on the ASP.NET Contoso tutorial third step here: (you can choose MVC or Razor Pages)

Provide evidence for the following in the form of screenshots:

-	Sorting students
-	Searching or filtering students
-	Paging the student results
-	Student statistics page

[INSERT LINKT TO YOUR CODE REPOSITORY HERE] [INSERT SCREENSHOTS HERE]
