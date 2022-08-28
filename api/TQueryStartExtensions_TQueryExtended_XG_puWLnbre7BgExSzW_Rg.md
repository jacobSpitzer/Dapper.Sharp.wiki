#### [DbEasyConnect](Home 'Home')
### [DbEasyConnect](Home#Dapper_TQuery 'DbEasyConnect').[TQueryStartExtensions](TQueryStartExtensions 'DbEasyConnect.TQueryStartExtensions')
## TQueryStartExtensions.TQueryExtended&lt;Table&gt;(SqlConnection, SqlDialect) Method
Initializes a new instance of the [DbEcExtended&lt;T&gt;](DbEcExtended_T_ 'DbEasyConnect.DbEcExtended&lt;T&gt;') class when taken a class type that contains the [Table] attribute.
```csharp
public static DbEasyConnect.DbEcExtended<Table> TQueryExtended<Table>(this SqlConnection sqlConnection, DbEasyConnect.SqlDialect sqlDialect=DbEasyConnect.SqlDialect.SqlServer);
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
`sqlDialect` [SqlDialect](SqlDialect 'DbEasyConnect.SqlDialect')  
The relevant [SqlDialect](SqlDialect 'DbEasyConnect.SqlDialect') for the current database. Available options: SQL Server, MySQL, Oracle, SQLite, and PostgreSQL.
these are all different databases that have their own slightly different SQL dialects. 
If no dialect was given, the default dialect [SqlServer](SqlDialect#Dapper_TQuery_SqlDialect_SqlServer 'DbEasyConnect.SqlDialect.SqlServer') will be used.
  
#### Returns
[DbEasyConnect.DbEcExtended&lt;](DbEcExtended_T_ 'DbEasyConnect.DbEcExtended&lt;T&gt;')[Table](TQueryStartExtensions_TQueryExtended_XG_puWLnbre7BgExSzW_Rg#Dapper_TQuery_TQueryStartExtensions_TQueryExtended_Table_(SqlConnection_Dapper_TQuery_SqlDialect)_Table 'DbEasyConnect.TQueryStartExtensions.TQueryExtended&lt;Table&gt;(SqlConnection, DbEasyConnect.SqlDialect).Table')[&gt;](DbEcExtended_T_ 'DbEasyConnect.DbEcExtended&lt;T&gt;')  
An [DbEcExtended&lt;T&gt;](DbEcExtended_T_ 'DbEasyConnect.DbEcExtended&lt;T&gt;') instanse which will be used to query and/or modify the table with TQuery method extensions with advanced options of the TQuery library, to read/modify the generated SQL command, and more.
