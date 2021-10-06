#### [Dapper.TQuery](Home 'Home')
### Namespaces
<a name='Dapper_TQuery'></a>
## Dapper.TQuery Namespace

| Classes | |
| :--- | :--- |
| [TQueryable&lt;T&gt;](TQueryable_T_ 'Dapper.TQuery.TQueryable&lt;T&gt;') | An [TQueryable&lt;T&gt;](TQueryable_T_ 'Dapper.TQuery.TQueryable&lt;T&gt;') instanse which will be used to query and/or modify the Database with Dapper.TQuery method extensions.  |
| [TQueryableBool&lt;T&gt;](TQueryableBool_T_ 'Dapper.TQuery.TQueryableBool&lt;T&gt;') | An [TQueryableBool&lt;T&gt;](TQueryableBool_T_ 'Dapper.TQuery.TQueryableBool&lt;T&gt;') instanse which will be used for the 'Boolean' method extensions.  |
| [TQueryableCreate&lt;T&gt;](TQueryableCreate_T_ 'Dapper.TQuery.TQueryableCreate&lt;T&gt;') | An [TQueryableCreate&lt;T&gt;](TQueryableCreate_T_ 'Dapper.TQuery.TQueryableCreate&lt;T&gt;') instanse which will be used for all 'Create/Modify/Delete Table' method extensions.  |
| [TQueryableDelete&lt;T&gt;](TQueryableDelete_T_ 'Dapper.TQuery.TQueryableDelete&lt;T&gt;') | An [TQueryableDelete&lt;T&gt;](TQueryableDelete_T_ 'Dapper.TQuery.TQueryableDelete&lt;T&gt;') instanse which will be used for the 'Delete' method extensions.  |
| [TQueryableExtended&lt;T&gt;](TQueryableExtended_T_ 'Dapper.TQuery.TQueryableExtended&lt;T&gt;') | An [TQueryableExtended&lt;T&gt;](TQueryableExtended_T_ 'Dapper.TQuery.TQueryableExtended&lt;T&gt;') instanse which will be used to query and/or modify the Database with TQuery method extensions with advanced options of the TQuery library, to read/modify the generated SQL command, and more.  |
| [TQueryableOrder&lt;T&gt;](TQueryableOrder_T_ 'Dapper.TQuery.TQueryableOrder&lt;T&gt;') | An [TQueryableOrder&lt;T&gt;](TQueryableOrder_T_ 'Dapper.TQuery.TQueryableOrder&lt;T&gt;') instanse which will be used for the 'Order' method extensions.  |
| [TQueryableSelect&lt;T&gt;](TQueryableSelect_T_ 'Dapper.TQuery.TQueryableSelect&lt;T&gt;') | An [TQueryableSelect&lt;T&gt;](TQueryableSelect_T_ 'Dapper.TQuery.TQueryableSelect&lt;T&gt;') instanse which will be used for the 'Select' method extensions.  |
| [TQueryableUpdate&lt;T&gt;](TQueryableUpdate_T_ 'Dapper.TQuery.TQueryableUpdate&lt;T&gt;') | An [TQueryableUpdate&lt;T&gt;](TQueryableUpdate_T_ 'Dapper.TQuery.TQueryableUpdate&lt;T&gt;') instanse which will be used for the 'Update' method extensions.  |
| [TQueryCrudExtensions](TQueryCrudExtensions 'Dapper.TQuery.TQueryCrudExtensions') | Use the fastest easiest way for CRUD (Create, Read, Update, and Delete) operations, Find by ID, bulk insert/update/delete even with Entity List.  |
| [TQueryDatabase](TQueryDatabase 'Dapper.TQuery.TQueryDatabase') | An [TQueryDatabase](TQueryDatabase 'Dapper.TQuery.TQueryDatabase') instanse which will be used to handle with all tables at once on the Database with Dapper.TQuery method extensions. <br/>Like create/drop all tables, get all table defenitions and compare with the code tables, and more.  |
| [TQueryDatabaseExtended](TQueryDatabaseExtended 'Dapper.TQuery.TQueryDatabaseExtended') | An [TQueryDatabase](TQueryDatabase 'Dapper.TQuery.TQueryDatabase') instanse which will be used to handle with all tables at once on the Database with Dapper.TQuery method extensions, with some advanced options of the TQuery library, to read/modify the generated SQL command, and more.  |
| [TQueryExecute&lt;T&gt;](TQueryExecute_T_ 'Dapper.TQuery.TQueryExecute&lt;T&gt;') |  |
| [TQueryGet&lt;T&gt;](TQueryGet_T_ 'Dapper.TQuery.TQueryGet&lt;T&gt;') |  |
| [TQueryLinqExtensions](TQueryLinqExtensions 'Dapper.TQuery.TQueryLinqExtensions') | Use [Dapper](https://www.nuget.org/packages/Dapper/ 'https://www.nuget.org/packages/Dapper/') with most of [Linq](https://docs.microsoft.com/en-us/dotnet/api/system.linq 'https://docs.microsoft.com/en-us/dotnet/api/system.linq') methods as an [System.Linq.IQueryable](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.IQueryable 'System.Linq.IQueryable') object without downloading the records. [Dapper.NET and IQueryable
            issue](https://stackoverflow.com/q/27563096/6509536 'https://stackoverflow.com/q/27563096/6509536').  |
| [TQueryStartExtensions](TQueryStartExtensions 'Dapper.TQuery.TQueryStartExtensions') | The start point of using this library. <br/> Initialize a new [TQueryable&lt;T&gt;](TQueryable_T_ 'Dapper.TQuery.TQueryable&lt;T&gt;') instanse, to query and/or modify the table with TQuery method extensions. Or [TQueryableExtended&lt;T&gt;](TQueryableExtended_T_ 'Dapper.TQuery.TQueryableExtended&lt;T&gt;') instanse, for more advanced options. <br/> Initialize a new [TQueryDatabase](TQueryDatabase 'Dapper.TQuery.TQueryDatabase') instanse, to modify the Database table defenitions with TQuery method extensions. Or [TQueryDatabaseExtended](TQueryDatabaseExtended 'Dapper.TQuery.TQueryDatabaseExtended') instanse, for more advanced options.  |
| [TQueryTableExtensions](TQueryTableExtensions 'Dapper.TQuery.TQueryTableExtensions') | Handle table defenitions, create/modify/delete tables based on the code table classes, and compare between server database and code tables, and more. <br/>Use Code First feature, or/and modify the database from the code, with just one or two lines of code.  |
| [TQueryTableExtensions.CompareDb](TQueryTableExtensions_CompareDb 'Dapper.TQuery.TQueryTableExtensions.CompareDb') | An object that contains comperasion information between code table fields, properties, and server database table defenitions.   |
### Enums
<a name='Dapper_TQuery_JoinType'></a>
## JoinType Enum
SQL Join Type enumeration
```csharp
public enum JoinType

```
#### Fields
<a name='Dapper_TQuery_JoinType_FullJoin'></a>
`FullJoin` 3  
FULL (OUTER) JOIN: Returns all records when there is a match in either left or right table
  
<a name='Dapper_TQuery_JoinType_InnerJoin'></a>
`InnerJoin` 0  
(INNER) JOIN: Returns records that have matching values in both tables
  
<a name='Dapper_TQuery_JoinType_LeftJoin'></a>
`LeftJoin` 1  
LEFT (OUTER) JOIN: Returns all records from the left table, and the matched records from the right table
  
<a name='Dapper_TQuery_JoinType_RightJoin'></a>
`RightJoin` 2  
RIGHT (OUTER) JOIN: Returns all records from the right table, and the matched records from the left table
  
  
<a name='Dapper_TQuery_SqlDialect'></a>
## SqlDialect Enum
SQL dialect enumeration
```csharp
public enum SqlDialect

```
#### Fields
<a name='Dapper_TQuery_SqlDialect_MySql'></a>
`MySql` 1  
MySql
  
<a name='Dapper_TQuery_SqlDialect_Oracle'></a>
`Oracle` 2  
Oracle
  
<a name='Dapper_TQuery_SqlDialect_PostgreSql'></a>
`PostgreSql` 4  
PostgreSql
  
<a name='Dapper_TQuery_SqlDialect_SQLite'></a>
`SQLite` 3  
SQLite
  
<a name='Dapper_TQuery_SqlDialect_SqlServer'></a>
`SqlServer` 0  
MS SQL Server
  
  
  
