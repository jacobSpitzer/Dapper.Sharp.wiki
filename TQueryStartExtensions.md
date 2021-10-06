#### [Dapper.TQuery](index.md 'index')
### [Dapper.TQuery](index.md#Dapper_TQuery 'Dapper.TQuery')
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

| Methods | |
| :--- | :--- |
| [ModifySqlString&lt;Table&gt;(TQueryableExtended&lt;Table&gt;, string)](TQueryStartExtensions_ModifySqlString_9uCqtnJ+ksltiNFspH5SNg.md 'Dapper.TQuery.TQueryStartExtensions.ModifySqlString&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;, string)') | Modifies manually the TQuery SQL command with any given string.<br/> |
| [ReplaceInSqlString&lt;Table&gt;(TQueryableExtended&lt;Table&gt;, string, string)](TQueryStartExtensions_ReplaceInSqlString_CVTApwTP6ReCwA5UH99rFQ.md 'Dapper.TQuery.TQueryStartExtensions.ReplaceInSqlString&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;, string, string)') | Replaces parts of the TQuery SQL command.<br/><br/>Use this method to replace any part of the SQL string according to the Database language.<br/> |
| [TQuery&lt;Table&gt;(SqlConnection, SqlDialect)](TQueryStartExtensions_TQuery_rk3T1qX1p10xKcsETuWFYA.md 'Dapper.TQuery.TQueryStartExtensions.TQuery&lt;Table&gt;(SqlConnection, Dapper.TQuery.SqlDialect)') | Initializes a new instance of the [TQueryable&lt;T&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;') class when taken a class type that contains the [Table] attribute.<br/> |
| [TQueryDb&lt;Table&gt;(SqlConnection, SqlDialect)](TQueryStartExtensions_TQueryDb_C4xrkIJaDJqHBr9PYG0I8w.md 'Dapper.TQuery.TQueryStartExtensions.TQueryDb&lt;Table&gt;(SqlConnection, Dapper.TQuery.SqlDialect)') | Initializes a new instance of the [TQueryDatabase](TQueryDatabase.md 'Dapper.TQuery.TQueryDatabase') class.<br/> |
| [TQueryDbExtended&lt;Table&gt;(SqlConnection, SqlDialect)](TQueryStartExtensions_TQueryDbExtended_UrvC1zWI4uDbm8nCnsKTGw.md 'Dapper.TQuery.TQueryStartExtensions.TQueryDbExtended&lt;Table&gt;(SqlConnection, Dapper.TQuery.SqlDialect)') | Initializes a new instance of the [TQueryDatabase](TQueryDatabase.md 'Dapper.TQuery.TQueryDatabase') class.<br/> |
| [TQueryExtended&lt;Table&gt;(SqlConnection, SqlDialect)](TQueryStartExtensions_TQueryExtended_XG_puWLnbre7BgExSzW_Rg.md 'Dapper.TQuery.TQueryStartExtensions.TQueryExtended&lt;Table&gt;(SqlConnection, Dapper.TQuery.SqlDialect)') | Initializes a new instance of the [TQueryableExtended&lt;T&gt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;') class when taken a class type that contains the [Table] attribute.<br/> |
