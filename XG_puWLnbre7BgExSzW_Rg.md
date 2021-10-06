#### [Dapper.TQuery](index.md 'index')
### [Dapper.TQuery](index.md#Dapper_TQuery 'Dapper.TQuery').[TQueryStartExtensions](Rj0uTKfYQFT4JLsDt94CoQ.md 'Dapper.TQuery.TQueryStartExtensions')
## TQueryStartExtensions.TQueryExtended&lt;Table&gt;(SqlConnection, SqlDialect) Method
Initializes a new instance of the [TQueryableExtended&lt;T&gt;](2Q5vx0RdU6Gff+9jT2wizQ.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;') class when taken a class type that contains the [Table] attribute.  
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
`sqlDialect` [SqlDialect](usSWzT3EpPuaeNOlxsJsLg.md 'Dapper.TQuery.SqlDialect')  
The relevant [SqlDialect](usSWzT3EpPuaeNOlxsJsLg.md 'Dapper.TQuery.SqlDialect') for the current database. Available options: SQL Server, MySQL, Oracle, SQLite, and PostgreSQL.  
these are all different databases that have their own slightly different SQL dialects.   
If no dialect was given, the default dialect [SqlServer](usSWzT3EpPuaeNOlxsJsLg.md#Dapper_TQuery_SqlDialect_SqlServer 'Dapper.TQuery.SqlDialect.SqlServer') will be used.  
  
#### Returns
[Dapper.TQuery.TQueryableExtended&lt;](2Q5vx0RdU6Gff+9jT2wizQ.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')[Table](XG_puWLnbre7BgExSzW_Rg.md#Dapper_TQuery_TQueryStartExtensions_TQueryExtended_Table_(SqlConnection_Dapper_TQuery_SqlDialect)_Table 'Dapper.TQuery.TQueryStartExtensions.TQueryExtended&lt;Table&gt;(SqlConnection, Dapper.TQuery.SqlDialect).Table')[&gt;](2Q5vx0RdU6Gff+9jT2wizQ.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')  
An [TQueryableExtended&lt;T&gt;](2Q5vx0RdU6Gff+9jT2wizQ.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;') instanse which will be used to query and/or modify the table with TQuery method extensions with advanced options of the TQuery library, to read/modify the generated SQL command, and more.  
