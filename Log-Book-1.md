# ASP.NET Web Applications
Logbook 1 (Unit 2)


## Task 1 (4 marks)

Create a simple Razor Pages script which lets a user enter their name and email address into input fields, press a button, and then a message which displays their name should appear. See Unit 2 slides for the relevant walkthrough. 

Make sure that your form can only accept a valid email address, and displays a suitable error message if no name
is entered. 

https://github.com/BNU-550/asp-razor-currencyconverter-kayleysyrett.git


![](https://user-images.githubusercontent.com/73078305/137315836-ac0879f3-99c5-437b-8b84-cba6a14d8a8f.JPG)

![](https://user-images.githubusercontent.com/73078305/137315841-c4ac08c3-5126-4d37-b255-607b88c1c67d.JPG)

![](https://user-images.githubusercontent.com/73078305/137315839-b80d1b38-89ec-4547-a27c-77ff50269584.JPG)

![](https://user-images.githubusercontent.com/73078305/137315842-8f7007d9-970a-4816-ad2b-b8d971a35315.JPG)


## Task 2 (4 marks)

Implement a simple currency convertor script using Razor Pages.  You may hard-code the exchange rate into the script. 

https://github.com/BNU-550/asp-razor-currencyconverter-kayleysyrett/commit/70761ade75c62541f0341024e014bff63952b451

![](https://user-images.githubusercontent.com/73078305/137315856-1643ed3e-51f5-4d62-872f-8c44b884e759.JPG)

![](https://user-images.githubusercontent.com/73078305/137315860-2801e7df-256a-4bbc-b2ec-7311d9c68fe7.JPG)

![](https://user-images.githubusercontent.com/73078305/137315862-08200b38-cdc0-44ec-a9eb-10ca2dcf3aff.JPG)

![](https://user-images.githubusercontent.com/73078305/137315863-879893f1-1f6f-4ea1-8c15-6d46438cf777.JPG)


## Question 3 (2 markS)

Explain the difference between client-side code and server-side code.

The client side refers to the front end - web browser.
The server side refers to the backend - where the data is stored. 

## Question 4 (2 marks)
Databases are used to search, sort and filter information to present to the user following their web requests. They also support requests from web browsers by performing calculations on the data. 

## Question 5 (4 marks)
https://stackoverflow.com/questions/11380607/asp-net-webforms-vs-asp-net-websiterazor-vs-asp-net-mvc

Razor is an engine that parses server-side code an emits Html, just like ASP.NET Web Forms only with 
different and arguably more streamlined and terse syntax.

ASP.NET Web Pages is a framework for creating simple Web Applications. ASP.NET MVC is a framework for 
creating web applications with either the Web Forms or Razor engine using the Model-View-Controller (MVC) pattern.
ASP.NET Web Forms is a framework for creating web applications using the Web Forms render engine.

-----------------------------------------------------------

Youtube - https://www.youtube.com/watch?v=kzQHp7XcMM0

RAZOR:

Razor is an advanced view engine that was introduced with MVC3
Defined in System.Web.Razor namespace
file extensions used with Razor are .cshtml or .vbhtml
Syntax is like Markup i.e. HTML
Razor engine support TDD (Test Driven Development)

WebForm:

Web form engine is included with ASP.net MVC from the beginning 
Defined in System.Web.Mvc.WebFormViewEngine

The file extensions used are: .aspx, .ascx, or.master

Syntax is like .aspx page

Web Form Engine doesnt support TDD 

RAZOR vs WebForm

Razor is slower than webform
Razor uses PartialPage whereas Webform uses ViewUserControls
Razor prevents Cross-Site Scripting Attacks - Webform does not do this
Razor doesnt support design mode - Webform supports this.
Razor View Engine does not require the code block to be closed and 
Web Form Engine requires it to be closed properly. 


--------------------------------------------------------------

https://www.telerik.com/blogs/razor-pages-the-natural-successor-to-web-forms

MVC adds complexity to the development process, therefore pages are more appropriate 
for modern web development. The new page-centric development Razor pages is the natural successor
to MVC and you dont need to know anything about MVC to work with Razor. 

