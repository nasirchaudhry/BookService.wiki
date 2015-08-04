## Unit 3 – Lab 04

(1) Describe how you display SQL queries in the debug console.

To trace the SQL queries we have to add the following line of code to the BookServiceContext constructor: this.Database.Log = s => System.Diagnostics.Debug.WriteLine(s);

(2) What method controls if related entities are loaded?

Entity Framework controls if related entities are loaded.

(3) What columns are used to create relationships between tables?

AuthorId columns in both the tables are used to create relationship between tables.

(4) How does Entity Framework map key relationships? What are the Model object properties?

A foreign key (FK) is a column or combination of columns that is used to establish and enforce a link between the data in two tables by Entity Framework. Public ICollection<Book> Books { get; set; }

(5) What problems are caused by Circular Refrences?

We defined a navigation property on the Book class for the Book-Author relationship, but I did not define a navigation property in the other direction. If we add the corresponding navigation property to the Author class also it will create a problem when we serialize the models. When we load the related data, it creates a circular object graph and when JSON or XML formatter tries to serialize the graph, the two formatters throw different exception messages.

## Unit 3 – Lab 05

(1) What does a select statement do?

The SELECT statement is used to select data from a database.

(2) What does the Reference() method do?

Gets an object that represents the reference (i.e. non-collection) navigation property from this entity to another entity.

(3) What does the Include method do?

Specifies the related objects to include in the query results.

## Unit 3 – Lab 06

(1) What does Install-Package do?

Install-Package will install the selected package to the project.

(2) What is Knockout.js?

Knockout is a JavaScript library that helps you to create rich, responsive display and editor user interfaces with a clean underlying data model.

(3) What is a view model?

The view model is a JavaScript object that holds the models. The view model is a code abstraction of the UI. It has no knowledge of the HTML representation. Instead, it represents abstract features of the view, such as "a list of books".
