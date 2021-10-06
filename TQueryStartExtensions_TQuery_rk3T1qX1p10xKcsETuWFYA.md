#### [Dapper.TQuery](index.md 'index')
### [Dapper.TQuery](index.md#Dapper_TQuery 'Dapper.TQuery').[TQueryStartExtensions](TQueryStartExtensions.md 'Dapper.TQuery.TQueryStartExtensions')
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
`sqlDialect` [SqlDialect](SqlDialect.md 'Dapper.TQuery.SqlDialect')  
The relevant [SqlDialect](SqlDialect.md 'Dapper.TQuery.SqlDialect') for the current database. Available options: SQL Server, MySQL, Oracle, SQLite, and PostgreSQL.  
these are all different databases that have their own slightly different SQL dialects.   
If no dialect was given, the default dialect [SqlServer](SqlDialect.md#Dapper_TQuery_SqlDialect_SqlServer 'Dapper.TQuery.SqlDialect.SqlServer') will be used.  
  
#### Returns
[Dapper.TQuery.TQueryable&lt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')[Table](TQueryStartExtensions_TQuery_rk3T1qX1p10xKcsETuWFYA.md#Dapper_TQuery_TQueryStartExtensions_TQuery_Table_(SqlConnection_Dapper_TQuery_SqlDialect)_Table 'Dapper.TQuery.TQueryStartExtensions.TQuery&lt;Table&gt;(SqlConnection, Dapper.TQuery.SqlDialect).Table')[&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')  
An [TQueryable&lt;T&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;') instanse which will be used to query and/or modify the table with TQuery method extensions.  
