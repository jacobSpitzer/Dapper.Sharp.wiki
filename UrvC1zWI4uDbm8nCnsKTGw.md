#### [Dapper.TQuery](index.md 'index')
### [Dapper.TQuery](index.md#Dapper_TQuery 'Dapper.TQuery').[TQueryStartExtensions](Rj0uTKfYQFT4JLsDt94CoQ.md 'Dapper.TQuery.TQueryStartExtensions')
## TQueryStartExtensions.TQueryDbExtended&lt;Table&gt;(SqlConnection, SqlDialect) Method
Initializes a new instance of the [TQueryDatabase](AXTU_AGNYMREyXhF+1Tr0A.md 'Dapper.TQuery.TQueryDatabase') class.  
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
`sqlDialect` [SqlDialect](usSWzT3EpPuaeNOlxsJsLg.md 'Dapper.TQuery.SqlDialect')  
The relevant [SqlDialect](usSWzT3EpPuaeNOlxsJsLg.md 'Dapper.TQuery.SqlDialect') for the current database. Available options: SQL Server, MySQL, Oracle, SQLite, and PostgreSQL.  
these are all different databases that have their own slightly different SQL dialects.   
If no dialect was given, the default dialect [SqlServer](usSWzT3EpPuaeNOlxsJsLg.md#Dapper_TQuery_SqlDialect_SqlServer 'Dapper.TQuery.SqlDialect.SqlServer') will be used.  
  
#### Returns
[TQueryDatabase](AXTU_AGNYMREyXhF+1Tr0A.md 'Dapper.TQuery.TQueryDatabase')  
An [TQueryDatabase](AXTU_AGNYMREyXhF+1Tr0A.md 'Dapper.TQuery.TQueryDatabase') instanse which will be used to modify the Database table defenitions with TQuery method extensions with advanced options of the TQuery library, to read/modify the generated SQL command, and more.  
