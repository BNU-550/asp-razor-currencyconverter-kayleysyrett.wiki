ASP.Net Software Tools

## Question 1 (12 marks) – Explain Git
1. What is it? - Git tracks changes in files and is generally used by programmers to share and collaborate on their work
2. What is commit, push and pull - commit is the change in the git, push updates your committed changes from your local repository, pull is used to fetch and download content from the remote repository and updates the local repo. 
3. What is clone - this pulls down a full copy of the repository data
4. What is branching - There can be one or more branches in a repository with a unique name and set of code
5. What is a pull request - This lets other people know about any changes that you have pushed to a branch in a repository in Github.
6. What is an Issue - Allows work to be tracked, during development and people to take on tasks suitable to their skill set. 

## Question 2 (2 marks) – Explain what code “minification” is and why it is useful. - 

This is the process of minimising code in webpages and script files, this in turn reduces load times and bandwidth usage on websites. Thus improving the sites speed, quality and overall user experience. 

## Question 3 (4 marks) – Explain what Bootstrap is 
Why it is useful for building web interface layouts. How many columns is the bootstrap grid system based on?

Bootstrap is an opensource CSS framework, which aids responsive, mobile-first front end development. It is based on a 12 column grid system (flexbox grid) which enables the developer to build many different sized layouts. Bootstrap increases the creation of layouts by providing many different templates and solutions. 


## Question 4 (2 mark) – User Sign Up and Login
Explain why it would not be advantageous to build your own user registration and login system from scratch within ASP.net. What system already exists for this type of functionality?

It would be much more time consuming to build a user registration & login system from scratch, when developers are able to authenticate users using Microsoft Account in ASP.NET Core

## Question 5 (2 marks) – What does the question mark (?) in the following method declaration mean?

```java
{
    public ActionResult Details(int? id)
}
```

The ? means that the the value can be nullable


## Question 6 (8 marks) – demonstrate your understanding of MVC

a) Explain the different roles of Models, Views, and Controllers in the MVC paradigm. 
b) Where should your business logic predominantly reside (Models, Views, or Controllers)?
c) Can you use C# code in your Views? (yes/no – and then explain)
d) Explain the MVVM design pattern used by Razor Pages

a) Model handles the data logic, View displays the information from the model to the user, Controllers controls the data flow into a model object
b) The business logic should reside in the Controller
c) Yes we are able to write C# the filetype is cs.html
d) Model, View, ViewModel - suggests separating the data presentation login from the core business logic 