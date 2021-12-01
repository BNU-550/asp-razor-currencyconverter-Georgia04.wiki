# ASP.Net Software Tools

## Question 1 (12 marks) – Explain Git
1. What is it?
2. What is commit, push and pull
3. What is clone
4. What is branching
5. What is a pull request
6. What is an Issue

**Answer:**

**1.** Git is a distributed Version Control System (VCS), which means it is a useful tool for easily tracking changes to your code, collaborating, and sharing. With Git you can track the changes you make to your project so you always have a record of what you’ve worked on and can easily revert back to an older version if need be. It also makes working with others easier—groups of people can work together on the same project and merge their changes into one final source.

**2.** Committing and pushing are how you can add the changes you made on your local machine to the remote repository in GitHub.  You can make a commit when you have made changes to your project that you want to checkpoint. Once you have a commit  that you’re ready to add to your repository, you can use the push command to add those changes to your remote repository. Pull will get any changes from the remote repository and update your local copy.

**3.** You can clone a repository to create a local copy on your computer and then use Git to sync the two. This makes it easier to fix issues, add or remove files, and push larger commits. Cloning a repository also pulls down all the repository data that GitHub has at that point in time, including all versions of every file and folder for the project.

**4.** Branches allow you to develop features, fix bugs, or safely experiment with new ideas in a contained area of your repository. You can create a new branch and this makes a new working copy of your repository for you to experiment with. Once you have made the new changes, you can  you can merge your changes into the default branch of your repository.

**5.** Pull request is about to tell others about the changes you want to make and ask for their feedback. Once a pull request is opened, you can discuss and review the potential changes with collaborators and add more changes if need be. You can add specific people as reviewers of your pull request which shows you want their feedback on your changes. Once a pull request is ready to execute, it can be merged into the main branch.

**6:** Issues are a way to track enhancements, tasks, or bugs for your work on GitHub. Issues are a great way to keep track of all the tasks you want to work on for your project and let others know what you plan to work on.

## Question 2 (2 marks) – Explain what code “minification” is and why it is useful. 

**Answer:** Code inification is the process of minimizing code and markup in your web pages and script files. It’s one of the main methods used to reduce load times and bandwidth usage on websites. Minification improves site speed and accessibility, directly translating into a better user experience.

## Question 3 (4 marks) – Explain what Bootstrap is 
Why it is useful for building web interface layouts. How many columns is the bootstrap grid system based on?

**Answer:** Bootstrap is a giant collection of handy, reusable bits of code written in HTML, CSS, and JavaScript. It’s also a frontend development framework that enables developers and designers to quickly build fully responsive websites. It's a grid system is based on 12 columns that makes it flexible for a range of different layout sizes.

## Question 4 (2 mark) – User Sign Up and Login
Explain why it would not be advantageous to build your own user registration and login system from scratch within ASP.net. What system already exists for this type of functionality?

**Answer:** By developing a new user registration and login system from scratch within ASP.net it would be very time consuming.  Αlready exists  a system within Visual Studio that can do that process.

## Question 5 (2 marks) – What does the question mark (?) in the following method declaration mean?

```java
{
    public ActionResult Details(int? id)
}
```

**Answer:** int?" displays the parameter data type is a nullable data type, meaning the value  "id" can be null.

## Question 6 (8 marks) – demonstrate your understanding of MVC

a) Explain the different roles of Models, Views, and Controllers in the MVC paradigm. 
b) Where should your business logic predominantly reside (Models, Views, or Controllers)?
c) Can you use C# code in your Views? (yes/no – and then explain)
d) Explain the MVVM design pattern used by Razor Pages

**Answer:**

**a)** The model is responsible for managing the data of the application. It receives user input from the controller. The view renders presentation of the model in a particular format. he controller responds to the user input and performs interactions on the data model objects. The controller receives the input, optionally validates it and then passes the input to the model.

**b)** Business logic should predominantly reside in Models.

**c)** You can use C# code in Views but code must be written with  @ symbol to mark it as appropriate code.

**d)** MVVM has models to contain the business logic of the application and views for the front-end. MVVM has a view model insted of controller for better functionality and organization in the front end user interface.
 