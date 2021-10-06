#### [Dapper.TQuery](Home 'Home')
### [Getting-Started](Home#Getting-Started 'Getting-Started')

First create a class
```sh
[Table("Sample")]
public class Sample
{
    public int Id { get; set; }
    public string Field { get; set; }
}
```

and then:

```sh
// Create a SqlConnection
var con = new SqlConnection("Server=YOUR.SERVER.COM; Database=DATABASE_NAME; User ID=USER_ID;Password=*******; Trusted_Connection=False; MultipleActiveResultSets=True");
// Get all records from the Sample Table
con.TQuery<Sample>().GetAll();          
```

## TQueryStartExtensions Class
The start point of using this library.
Initialize a new [TQueryable&lt;T&gt;](TQueryable_T_ 'Dapper.TQuery.TQueryable&lt;T&gt;') instanse, to query and/or modify the table with TQuery method extensions.
Or [TQueryableExtended&lt;T&gt;](TQueryableExtended_T_ 'Dapper.TQuery.TQueryableExtended&lt;T&gt;') instanse, for more advanced options.
<br/>
Initialize a new [TQueryDatabase](TQueryDatabase 'Dapper.TQuery.TQueryDatabase') instanse, to modify the Database table defenitions with TQuery method extensions.
Or [TQueryDatabaseExtended](TQueryDatabaseExtended 'Dapper.TQuery.TQueryDatabaseExtended') instanse, for more advanced options.

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; TQueryStartExtensions  

| Methods | |
| :--- | :--- |
| [TQuery&lt;Table&gt;(SqlConnection, SqlDialect)](TQueryStartExtensions_TQuery_rk3T1qX1p10xKcsETuWFYA 'Dapper.TQuery.TQueryStartExtensions.TQuery&lt;Table&gt;(SqlConnection, Dapper.TQuery.SqlDialect)') | Initializes a new instance of the [TQueryable&lt;T&gt;](TQueryable_T_ 'Dapper.TQuery.TQueryable&lt;T&gt;') class when taken a class type that contains the [Table] attribute.  |
| [TQueryDb&lt;Table&gt;(SqlConnection, SqlDialect)](TQueryStartExtensions_TQueryDb_C4xrkIJaDJqHBr9PYG0I8w 'Dapper.TQuery.TQueryStartExtensions.TQueryDb&lt;Table&gt;(SqlConnection, Dapper.TQuery.SqlDialect)') | Initializes a new instance of the [TQueryDatabase](TQueryDatabase 'Dapper.TQuery.TQueryDatabase') class.  |
| [TQueryDbExtended&lt;Table&gt;(SqlConnection, SqlDialect)](TQueryStartExtensions_TQueryDbExtended_UrvC1zWI4uDbm8nCnsKTGw 'Dapper.TQuery.TQueryStartExtensions.TQueryDbExtended&lt;Table&gt;(SqlConnection, Dapper.TQuery.SqlDialect)') | Initializes a new instance of the [TQueryDatabase](TQueryDatabase 'Dapper.TQuery.TQueryDatabase') class.  |
| [TQueryExtended&lt;Table&gt;(SqlConnection, SqlDialect)](TQueryStartExtensions_TQueryExtended_XG_puWLnbre7BgExSzW_Rg 'Dapper.TQuery.TQueryStartExtensions.TQueryExtended&lt;Table&gt;(SqlConnection, Dapper.TQuery.SqlDialect)') | Initializes a new instance of the [TQueryableExtended&lt;T&gt;](TQueryableExtended_T_ 'Dapper.TQuery.TQueryableExtended&lt;T&gt;') class when taken a class type that contains the [Table] attribute.  |
| [ModifySqlString&lt;Table&gt;(TQueryableExtended&lt;Table&gt;, string)](TQueryStartExtensions_ModifySqlString_9uCqtnJ+ksltiNFspH5SNg 'Dapper.TQuery.TQueryStartExtensions.ModifySqlString&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;, string)') | Modifies manually the TQuery SQL command with any given string.<br/> |
| [ReplaceInSqlString&lt;Table&gt;(TQueryableExtended&lt;Table&gt;, string, string)](TQueryStartExtensions_ReplaceInSqlString_CVTApwTP6ReCwA5UH99rFQ 'Dapper.TQuery.TQueryStartExtensions.ReplaceInSqlString&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;, string, string)') | Replaces parts of the TQuery SQL command.<br/> Use this method to replace any part of the SQL string according to the Database language.  |
