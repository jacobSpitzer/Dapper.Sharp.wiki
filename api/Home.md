#### [Dapper.Sharp](Home 'Home')

## Dapper.Sharp Summary
Communicate with any database the fastest way with easiest configuration, and strongly typed written.
<br/>This Library was created to replace [Entity Framework](https://docs.microsoft.com/en-us/ef/ 'https://docs.microsoft.com/en-us/ef/') complexity, Slow-performing, diagnose issues, (Learn more [here](https://www.iamtimcorey.com/blog/137806/entity-framework 'https://www.iamtimcorey.com/blog/137806/entity-framework')) and allows you to read/update the SQL string before executing.
<br/>

It is based on the Dapper library, with the following advantages:

* Use Dapper with most of Linq methods as an [System.Linq.IQueryable](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.IQueryable 'System.Linq.IQueryable') object without downloading the records. see also [Dapper.NET and IQueryable issue](https://stackoverflow.com/q/27563096/6509536 'https://stackoverflow.com/q/27563096/6509536').

* Use Code First feature, or/and modify the database from the code, with just one or two lines of code.

* Use the fastest easiest way for CRUD (Create, Read, Update, and Delete) operations, Find by ID, bulk insert/update/delete even with Entity List.

* Gives a strong typed coding experience, to querying the database similar to entity framework, which avoids spelling mistakes on table and field names.

## Installation
Install with the Package Manager Console in Visual Studio (PowerShell)

```sh
PM> Install-Package Dapper.Sharp

```

Install via Dotnet CLI

```sh
dotnet add package Dapper.Sharp

```

[Check out the 'Getting Started' wiki](https://github.com/jacobSpitzer/Dapper.Sharp/wiki/TQueryStartExtensions)

## Classes reference

| Class | Description |
| :--- | :--- |
| [TQueryStartExtensions](TQueryStartExtensions 'Dapper.Sharp.TQueryStartExtensions') | The start point of using this library. <br/> Initialize a new [TQueryable&lt;T&gt;](TQueryable_T_ 'Dapper.Sharp.TQueryable&lt;T&gt;') instanse, to query and/or modify the table with TQuery method extensions. Or [TQueryableExtended&lt;T&gt;](TQueryableExtended_T_ 'Dapper.Sharp.TQueryableExtended&lt;T&gt;') instanse, for more advanced options. <br/> Initialize a new [TQueryDatabase](TQueryDatabase 'Dapper.Sharp.TQueryDatabase') instanse, to modify the Database table defenitions with TQuery method extensions. Or [TQueryDatabaseExtended](TQueryDatabaseExtended 'Dapper.Sharp.TQueryDatabaseExtended') instanse, for more advanced options.  |
| [TQueryLinqExtensions](TQueryLinqExtensions 'Dapper.Sharp.TQueryLinqExtensions') | Use [Dapper](https://www.nuget.org/packages/Dapper/ 'https://www.nuget.org/packages/Dapper/') with most of [Linq](https://docs.microsoft.com/en-us/dotnet/api/system.linq 'https://docs.microsoft.com/en-us/dotnet/api/system.linq') methods as an [System.Linq.IQueryable](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.IQueryable 'System.Linq.IQueryable') object without downloading the records. [Dapper.NET and IQueryable issue](https://stackoverflow.com/q/27563096/6509536 'https://stackoverflow.com/q/27563096/6509536').  |
| [TQueryCrudExtensions](TQueryCrudExtensions 'Dapper.Sharp.TQueryCrudExtensions') | Use the fastest easiest way for CRUD (Create, Read, Update, and Delete) operations, Find by ID, bulk insert/update/delete even with Entity List.  |
| [TQueryTableExtensions](TQueryTableExtensions 'Dapper.Sharp.TQueryTableExtensions') | Handle table defenitions, create/modify/delete tables based on the code table classes, and compare between server database and code tables, and more. <br/>Use Code First feature, or/and modify the database from the code, with just one or two lines of code.  |
| [Types](Types) | |