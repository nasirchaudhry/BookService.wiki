Welcome to the BookService wiki!

## Unit 3 -- Lab 01

(1) What’s different in the routing between this application and the previous application?

In Web API route processing the URLs map to a controller, and then to the action which matches the HTTP verb of the request and the most parameters of the request is selected. The Action methods defined in the API controller must either have the HTTP action verbs (GET, POST, PUT, DELETE) or have one of the HTTP action verbs as a prefix for the Actions methods name.

In Asp.Net MVC route processing the URLs map to a controller, and then to the action which matches the HTTP verb of the request and the most parameters of the request is selected. The Action methods defined in the MVC controller do not have HTTP action verbs as a prefix for the Actions methods but they have name like as normal method.

(2) Which region did you select for hosting your application?

Local host project folder.

## Unit 3 -- Lab 02
 
(1) What are the names of your controller methods?

We have two controllers named AuthorsController and BookServiceContext:
* AuthorsController defines a Web API controller. The controller implements the REST API that clients use to perform CRUD operations on the list of authors. 
* BookServiceContext manages entity objects during run time, which includes populating objects with data from a database, change tracking, and persisting data to the database. It inherits from DbContext. 

(2) How many tables will your database contain?
 
Our database will contain two tables.

(3) What model types did you create, and what do they store?

We created two models named: Author and Book. 
Entity Framework will use these models to create database tables. For each model, the Id property will become the primary key column of the database table. Author table will store the name of the Author whereas Book table will store the Title, Year, Price and Genre of the book.

## Unit 3 -- Lab 03

(1) What class handles seeding the database?

In Migration folder there is a Configuration.cs file which has an Internal sealed class and this is the class which handles seeding the database. 

(2) What method do you use to add initial data?

Seed is the method we use to add initial data.

(3) How do you make sure you don’t add the data twice?

To make sure that we don’t duplicate the data we use unique key in our case it is a primary key.

