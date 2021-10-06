#### [Dapper.TQuery](Home.md 'Home')
### [Dapper.TQuery](Home.md#Dapper_TQuery 'Dapper.TQuery')
## TQueryStartExtensions Class
The start point of using this library.  
<br/>  
Initialize a new [TQueryable&lt;T&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;') instanse, to query and/or modify the table with TQuery method extensions.  
Or [TQueryableExtended&lt;T&gt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;') instanse, for more advanced options.  
<br/>  
Initialize a new [TQueryDatabase](TQueryDatabase.md 'Dapper.TQuery.TQueryDatabase') instanse, to modify the Database table defenitions with TQuery method extensions.  
Or [TQueryDatabaseExtended](TQueryDatabaseExtended.md 'Dapper.TQuery.TQueryDatabaseExtended') instanse, for more advanced options.  
```csharp
public static class TQueryStartExtensions
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; TQueryStartExtensions  
### Methods
<a name='Dapper_TQuery_TQueryStartExtensions_ModifySqlString_Table_(Dapper_TQuery_TQueryableExtended_Table__string)'></a>
## TQueryStartExtensions.ModifySqlString&lt;Table&gt;(TQueryableExtended&lt;Table&gt;, string) Method
Modifies manually the TQuery SQL command with any given string.<br/>
```csharp
public static Dapper.TQuery.TQueryableExtended<Table> ModifySqlString<Table>(this Dapper.TQuery.TQueryableExtended<Table> tQuery, string sql);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryStartExtensions_ModifySqlString_Table_(Dapper_TQuery_TQueryableExtended_Table__string)_Table'></a>
`Table`  
  
#### Parameters
<a name='Dapper_TQuery_TQueryStartExtensions_ModifySqlString_Table_(Dapper_TQuery_TQueryableExtended_Table__string)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryableExtended&lt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')[Table](TQueryStartExtensions.md#Dapper_TQuery_TQueryStartExtensions_ModifySqlString_Table_(Dapper_TQuery_TQueryableExtended_Table__string)_Table 'Dapper.TQuery.TQueryStartExtensions.ModifySqlString&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;, string).Table')[&gt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')  
An [TQueryable&lt;T&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;') that contains the queryable table to apply the predicate to.  
  
<a name='Dapper_TQuery_TQueryStartExtensions_ModifySqlString_Table_(Dapper_TQuery_TQueryableExtended_Table__string)_sql'></a>
`sql` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
A given string for SQL command.  
           
  
#### Returns
[Dapper.TQuery.TQueryableExtended&lt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')[Table](TQueryStartExtensions.md#Dapper_TQuery_TQueryStartExtensions_ModifySqlString_Table_(Dapper_TQuery_TQueryableExtended_Table__string)_Table 'Dapper.TQuery.TQueryStartExtensions.ModifySqlString&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;, string).Table')[&gt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')  
An [TQueryableExtended&lt;T&gt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;') instanse with the updated SQL command.  
  
<a name='Dapper_TQuery_TQueryStartExtensions_ReplaceInSqlString_Table_(Dapper_TQuery_TQueryableExtended_Table__string_string)'></a>
## TQueryStartExtensions.ReplaceInSqlString&lt;Table&gt;(TQueryableExtended&lt;Table&gt;, string, string) Method
Replaces parts of the TQuery SQL command.<br/>  
Use this method to replace any part of the SQL string according to the Database language.  
```csharp
public static Dapper.TQuery.TQueryableExtended<Table> ReplaceInSqlString<Table>(this Dapper.TQuery.TQueryableExtended<Table> tQuery, string oldValue, string newValue);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryStartExtensions_ReplaceInSqlString_Table_(Dapper_TQuery_TQueryableExtended_Table__string_string)_Table'></a>
`Table`  
  
#### Parameters
<a name='Dapper_TQuery_TQueryStartExtensions_ReplaceInSqlString_Table_(Dapper_TQuery_TQueryableExtended_Table__string_string)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryableExtended&lt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')[Table](TQueryStartExtensions.md#Dapper_TQuery_TQueryStartExtensions_ReplaceInSqlString_Table_(Dapper_TQuery_TQueryableExtended_Table__string_string)_Table 'Dapper.TQuery.TQueryStartExtensions.ReplaceInSqlString&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;, string, string).Table')[&gt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')  
An [TQueryable&lt;T&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;') that contains the queryable table to apply the predicate to.  
  
<a name='Dapper_TQuery_TQueryStartExtensions_ReplaceInSqlString_Table_(Dapper_TQuery_TQueryableExtended_Table__string_string)_oldValue'></a>
`oldValue` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
Old value
  
<a name='Dapper_TQuery_TQueryStartExtensions_ReplaceInSqlString_Table_(Dapper_TQuery_TQueryableExtended_Table__string_string)_newValue'></a>
`newValue` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
New value
  
#### Returns
[Dapper.TQuery.TQueryableExtended&lt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')[Table](TQueryStartExtensions.md#Dapper_TQuery_TQueryStartExtensions_ReplaceInSqlString_Table_(Dapper_TQuery_TQueryableExtended_Table__string_string)_Table 'Dapper.TQuery.TQueryStartExtensions.ReplaceInSqlString&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;, string, string).Table')[&gt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')  
An [TQueryableExtended&lt;T&gt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;') instanse with the updated SQL command.  
  
<a name='Dapper_TQuery_TQueryStartExtensions_TQuery_Table_(SqlConnection_Dapper_TQuery_SqlDialect)'></a>
## TQueryStartExtensions.TQuery&lt;Table&gt;(SqlConnection, SqlDialect) Method
Initializes a new instance of the [TQueryable&lt;T&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;') class when taken a class type that contains the [Table] attribute.  
```csharp
public static Dapper.TQuery.TQueryable<Table> TQuery<Table>(this SqlConnection sqlConnection, Dapper.TQuery.SqlDialect sqlDialect=Dapper.TQuery.SqlDialect.SqlServer);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryStartExtensions_TQuery_Table_(SqlConnection_Dapper_TQuery_SqlDialect)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.  
  
#### Parameters
<a name='Dapper_TQuery_TQueryStartExtensions_TQuery_Table_(SqlConnection_Dapper_TQuery_SqlDialect)_sqlConnection'></a>
`sqlConnection` [System.Data.SqlClient.SqlConnection](https://docs.microsoft.com/en-us/dotnet/api/System.Data.SqlClient.SqlConnection 'System.Data.SqlClient.SqlConnection')  
The SqlConnection to be used to connect to the Server Database.  
  
<a name='Dapper_TQuery_TQueryStartExtensions_TQuery_Table_(SqlConnection_Dapper_TQuery_SqlDialect)_sqlDialect'></a>
`sqlDialect` [SqlDialect](Home.md#Dapper_TQuery_SqlDialect 'Dapper.TQuery.SqlDialect')  
The relevant [SqlDialect](Home.md#Dapper_TQuery_SqlDialect 'Dapper.TQuery.SqlDialect') for the current database. Available options: SQL Server, MySQL, Oracle, SQLite, and PostgreSQL.  
these are all different databases that have their own slightly different SQL dialects.   
If no dialect was given, the default dialect [SqlServer](Home.md#Dapper_TQuery_SqlDialect_SqlServer 'Dapper.TQuery.SqlDialect.SqlServer') will be used.  
  
#### Returns
[Dapper.TQuery.TQueryable&lt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')[Table](TQueryStartExtensions.md#Dapper_TQuery_TQueryStartExtensions_TQuery_Table_(SqlConnection_Dapper_TQuery_SqlDialect)_Table 'Dapper.TQuery.TQueryStartExtensions.TQuery&lt;Table&gt;(SqlConnection, Dapper.TQuery.SqlDialect).Table')[&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')  
An [TQueryable&lt;T&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;') instanse which will be used to query and/or modify the table with TQuery method extensions.  
  
<a name='Dapper_TQuery_TQueryStartExtensions_TQueryDb_Table_(SqlConnection_Dapper_TQuery_SqlDialect)'></a>
## TQueryStartExtensions.TQueryDb&lt;Table&gt;(SqlConnection, SqlDialect) Method
Initializes a new instance of the [TQueryDatabase](TQueryDatabase.md 'Dapper.TQuery.TQueryDatabase') class.  
```csharp
public static Dapper.TQuery.TQueryDatabase TQueryDb<Table>(this SqlConnection sqlConnection, Dapper.TQuery.SqlDialect sqlDialect=Dapper.TQuery.SqlDialect.SqlServer);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryStartExtensions_TQueryDb_Table_(SqlConnection_Dapper_TQuery_SqlDialect)_Table'></a>
`Table`  
  
#### Parameters
<a name='Dapper_TQuery_TQueryStartExtensions_TQueryDb_Table_(SqlConnection_Dapper_TQuery_SqlDialect)_sqlConnection'></a>
`sqlConnection` [System.Data.SqlClient.SqlConnection](https://docs.microsoft.com/en-us/dotnet/api/System.Data.SqlClient.SqlConnection 'System.Data.SqlClient.SqlConnection')  
The SqlConnection to be used to connect to the Server Database.  
  
<a name='Dapper_TQuery_TQueryStartExtensions_TQueryDb_Table_(SqlConnection_Dapper_TQuery_SqlDialect)_sqlDialect'></a>
`sqlDialect` [SqlDialect](Home.md#Dapper_TQuery_SqlDialect 'Dapper.TQuery.SqlDialect')  
The relevant [SqlDialect](Home.md#Dapper_TQuery_SqlDialect 'Dapper.TQuery.SqlDialect') for the current database. Available options: SQL Server, MySQL, Oracle, SQLite, and PostgreSQL.  
these are all different databases that have their own slightly different SQL dialects.   
If no dialect was given, the default dialect [SqlServer](Home.md#Dapper_TQuery_SqlDialect_SqlServer 'Dapper.TQuery.SqlDialect.SqlServer') will be used.  
  
#### Returns
[TQueryDatabase](TQueryDatabase.md 'Dapper.TQuery.TQueryDatabase')  
An [TQueryDatabase](TQueryDatabase.md 'Dapper.TQuery.TQueryDatabase') instanse which will be used to modify the Database table defenitions with TQuery method extensions.  
  
<a name='Dapper_TQuery_TQueryStartExtensions_TQueryDbExtended_Table_(SqlConnection_Dapper_TQuery_SqlDialect)'></a>
## TQueryStartExtensions.TQueryDbExtended&lt;Table&gt;(SqlConnection, SqlDialect) Method
Initializes a new instance of the [TQueryDatabase](TQueryDatabase.md 'Dapper.TQuery.TQueryDatabase') class.  
```csharp
public static Dapper.TQuery.TQueryDatabase TQueryDbExtended<Table>(this SqlConnection sqlConnection, Dapper.TQuery.SqlDialect sqlDialect=Dapper.TQuery.SqlDialect.SqlServer);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryStartExtensions_TQueryDbExtended_Table_(SqlConnection_Dapper_TQuery_SqlDialect)_Table'></a>
`Table`  
  
#### Parameters
<a name='Dapper_TQuery_TQueryStartExtensions_TQueryDbExtended_Table_(SqlConnection_Dapper_TQuery_SqlDialect)_sqlConnection'></a>
`sqlConnection` [System.Data.SqlClient.SqlConnection](https://docs.microsoft.com/en-us/dotnet/api/System.Data.SqlClient.SqlConnection 'System.Data.SqlClient.SqlConnection')  
The SqlConnection to be used to connect to the Server Database.  
  
<a name='Dapper_TQuery_TQueryStartExtensions_TQueryDbExtended_Table_(SqlConnection_Dapper_TQuery_SqlDialect)_sqlDialect'></a>
`sqlDialect` [SqlDialect](Home.md#Dapper_TQuery_SqlDialect 'Dapper.TQuery.SqlDialect')  
The relevant [SqlDialect](Home.md#Dapper_TQuery_SqlDialect 'Dapper.TQuery.SqlDialect') for the current database. Available options: SQL Server, MySQL, Oracle, SQLite, and PostgreSQL.  
these are all different databases that have their own slightly different SQL dialects.   
If no dialect was given, the default dialect [SqlServer](Home.md#Dapper_TQuery_SqlDialect_SqlServer 'Dapper.TQuery.SqlDialect.SqlServer') will be used.  
  
#### Returns
[TQueryDatabase](TQueryDatabase.md 'Dapper.TQuery.TQueryDatabase')  
An [TQueryDatabase](TQueryDatabase.md 'Dapper.TQuery.TQueryDatabase') instanse which will be used to modify the Database table defenitions with TQuery method extensions with advanced options of the TQuery library, to read/modify the generated SQL command, and more.  
  
<a name='Dapper_TQuery_TQueryStartExtensions_TQueryExtended_Table_(SqlConnection_Dapper_TQuery_SqlDialect)'></a>
## TQueryStartExtensions.TQueryExtended&lt;Table&gt;(SqlConnection, SqlDialect) Method
Initializes a new instance of the [TQueryableExtended&lt;T&gt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;') class when taken a class type that contains the [Table] attribute.  
```csharp
public static Dapper.TQuery.TQueryableExtended<Table> TQueryExtended<Table>(this SqlConnection sqlConnection, Dapper.TQuery.SqlDialect sqlDialect=Dapper.TQuery.SqlDialect.SqlServer);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryStartExtensions_TQueryExtended_Table_(SqlConnection_Dapper_TQuery_SqlDialect)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.  
  
#### Parameters
<a name='Dapper_TQuery_TQueryStartExtensions_TQueryExtended_Table_(SqlConnection_Dapper_TQuery_SqlDialect)_sqlConnection'></a>
`sqlConnection` [System.Data.SqlClient.SqlConnection](https://docs.microsoft.com/en-us/dotnet/api/System.Data.SqlClient.SqlConnection 'System.Data.SqlClient.SqlConnection')  
The SqlConnection to be used to connect to the Server Database.  
  
<a name='Dapper_TQuery_TQueryStartExtensions_TQueryExtended_Table_(SqlConnection_Dapper_TQuery_SqlDialect)_sqlDialect'></a>
`sqlDialect` [SqlDialect](Home.md#Dapper_TQuery_SqlDialect 'Dapper.TQuery.SqlDialect')  
The relevant [SqlDialect](Home.md#Dapper_TQuery_SqlDialect 'Dapper.TQuery.SqlDialect') for the current database. Available options: SQL Server, MySQL, Oracle, SQLite, and PostgreSQL.  
these are all different databases that have their own slightly different SQL dialects.   
If no dialect was given, the default dialect [SqlServer](Home.md#Dapper_TQuery_SqlDialect_SqlServer 'Dapper.TQuery.SqlDialect.SqlServer') will be used.  
  
#### Returns
[Dapper.TQuery.TQueryableExtended&lt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')[Table](TQueryStartExtensions.md#Dapper_TQuery_TQueryStartExtensions_TQueryExtended_Table_(SqlConnection_Dapper_TQuery_SqlDialect)_Table 'Dapper.TQuery.TQueryStartExtensions.TQueryExtended&lt;Table&gt;(SqlConnection, Dapper.TQuery.SqlDialect).Table')[&gt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')  
An [TQueryableExtended&lt;T&gt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;') instanse which will be used to query and/or modify the table with TQuery method extensions with advanced options of the TQuery library, to read/modify the generated SQL command, and more.  
  
