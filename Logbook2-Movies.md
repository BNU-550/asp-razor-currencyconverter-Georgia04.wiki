# ASP.Net Web Applications

## Task 1 Razor Pages Movies (8 Marks)

Complete Step 1-3 of the ASP.NET Core Razor Pages Movies tutorial here:

[ASP.NET Core 5.0 Razor Pages Movies Tutorial](https://docs.microsoft.com/en-gb/aspnet/core/tutorials/razor-pages/?view=aspnetcore-5.0)     
[GitHub Classroom Repository Link](https://classroom.github.com/a/Q4VLQ4bn)

Provide suitable evidence in the form of screenshots that you have:

1. Successfully created a Razor Pages App
2. Added a model
3. Scaffolded the model 
4. Added your 3 favourite movies

Screenshot your code and working UI where appropriate

**Note:** Problem with pushing from Visual Studio into github

**Screenshots:**

![](https://github.com/BNU-550/asp-razor-movies-Georgia04/blob/main/wiki_images/LogBook%202%20Task%201PNG.PNG)
![](https://github.com/BNU-550/asp-razor-movies-Georgia04/blob/main/wiki_images/Logbook%202%20Task%201A.PNG)
![](https://github.com/BNU-550/asp-razor-movies-Georgia04/blob/main/wiki_images/Logbook%202%20Task%201B.PNG)
![](https://github.com/BNU-550/asp-razor-movies-Georgia04/blob/main/wiki_images/Logbook%202%20Task%201C.PNG)
![](https://github.com/BNU-550/asp-razor-movies-Georgia04/blob/main/wiki_images/Logbook%202%20Task%201D.PNG)

 
## Task 2 MVC Movies (8 Marks)

Complete Step 1-2 of the ASP.NET Core MVC Movies tutorial here:

[ASP.NET Core 5.0 MVC Movies Tutorial](https://docs.microsoft.com/en-gb/aspnet/core/tutorials/first-mvc-app/start-mvc?view=aspnetcore-5.0&tabs=visual-studio)     
[GitHub Classroom Repository Link](https://classroom.github.com/a/XsXjq5mZ)

Provide suitable evidence in the form of screenshots that you have:
1. Created an MVC App
2. Added and model
3. Scaffolded a model
4. Added your three favourite movies

Screenshot your code and working UI where appropriate

**Note:** Problem with pushing from Visual Studio into github

**Screenshots**

( **The genres of each movie are appeared in the scrolling list but when I create a new, the genre of the movied is not desplayed on the final table**)

![](https://github.com/BNU-550/asp-mvc-movies-Georgia04/blob/main/wiki_images/Logbook%202%20Task%202.PNG)
![](https://github.com/BNU-550/asp-mvc-movies-Georgia04/blob/main/wiki_images/Logbook%202%20Task%202A.PNG)
![](https://github.com/BNU-550/asp-mvc-movies-Georgia04/blob/main/wiki_images/Logbook%202%20Task%202B.PNG)
![](https://github.com/BNU-550/asp-mvc-movies-Georgia04/blob/main/wiki_images/Logbook%202%20Task%202C.PNG)

( **The genres of each movie are appeared in the scrolling list but when I create a new, the genre of the movies is not desplayed on the final table**)

![](https://github.com/BNU-550/asp-mvc-movies-Georgia04/blob/main/Logbook%202%20Task%202E.PNG)
![](https://github.com/BNU-550/asp-mvc-movies-Georgia04/blob/main/wiki_images/Logbook%202%20Task2D.PNG)
![](https://github.com/BNU-550/asp-mvc-movies-Georgia04/blob/main/wiki_images/Logbook%202%20Task2F.PNG)
![](https://github.com/BNU-550/asp-mvc-movies-Georgia04/blob/main/wiki_images/Logbook%202%20Task2G.PNG)


## Task 3 Razor Pages Contoso (10 marks)

Complete Step 1 of the ASP.NET Core Razor Pages tutorial here:

ASP.NET Core 5.0 Razor Pages Contoso Tutorial 

Provide suitable evidence in the form of screenshots that you have:
5. Successfully setup the ASP.NET core web app
6. Configured a model
7. Scaffolded the model 
8. Initialised a database and seeded the database

Use test data where the first five student names are people you know.

Screenshot your code and working UI where appropriate

**Note:** Problem with pushing from Visual Studio into github.

**Screenshots:** 

![](https://github.com/BNU-550/asp-razor-contoso-Georgia04/blob/main/wiki_images/Logbook%202%2C%20Razor%20Contoso.PNG)

![](https://github.com/BNU-550/asp-razor-contoso-Georgia04/blob/main/wiki_images/Logbook%202%2C%20razor%20pages%20contoso.PNG)

## Task 4 MVC Contoso (10 marks)

Complete Step 1 of the ASP.NET Core MVC Contoso tutorial here:

ASP.NET Core 5.0 MVC Contoso Tutorial 

Provide suitable evidence in the form of screenshots that you have:
5. Successfully setup the ASP.NET core web app
6. Configured a model
7. Scaffolded the model 
8. Initialised a database and seeded the database 

Use test data where the first five student names are people you know.

Screenshot your code and working UI where appropriate

**Note:** Problem with pushing from Visula Studio into github.

**Screenshots:**

![](https://github.com/BNU-550/asp-mvc-contoso-Georgia04/blob/master/wiki_images/Students.Logbook%205%20.PNG)

![](https://github.com/BNU-550/asp-mvc-contoso-Georgia04/blob/master/wiki_images/MVC%20CONTOSO.PNG)

![](https://github.com/BNU-550/asp-mvc-contoso-Georgia04/blob/master/wiki_images/Logbook%202%2C%20MVC%20Contoso.PNG)

## Question 5 (1 mark)

Explain one benefit of using the Entity Framework (EF) approach instead of direct database querying?

**Answer:** The main  benefit of Entity framework is it auto-generates code for the Model, Data Access Layer and mapping code, thus reducing a lot of development time.

## Question 6 (6 marks)

Research the following concepts and explain in your own words what they are and how they differ from each other 
- Database First
- Model First
- Code First

(Reference: https://msdn.microsoft.com/en-us/library/ms178359.aspx#dbfmfcf)

**Answer:** Database First allows you to reverse engineer a model from an existing database. The model is stored in an EDMX file  and can be viewed and edited in the Entity Framework Designer. 
Model First allows you to create a new model using the Entity Framework Designer and then generate a database schema from the model. The model is stored in an EDMX file  and can be viewed and edited in the Entity Framework Designer.
Code First allows you to define your model using C# or VB.Net classes. Additional configuration can optionally be performed using attributes on your classes and properties or by using a fluent API.
Database first and model first has no real differences. Generated code are the same and you can combine this approaches. 
When you using code first you can't alter model without recreation database and losing all data.


## Question 7 (2 mark): 

Which of the approaches in question 3 are we using in the ASP.NET Razor Pages tutorial (from Task 1)?

**Answer:** We're using the Code First approach as we are writing the C# code containing the classes and its properties, then using the Entity Framework through scaffolding in Visual Studio to generate the database.
