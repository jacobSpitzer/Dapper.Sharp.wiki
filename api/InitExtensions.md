#### [DbEasyConnect](Home 'Home')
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
Initialize a new [DbEc&lt;T&gt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;') instanse, to query and/or modify the table with TQuery method extensions.
Or [DbEcExtended&lt;T&gt;](DbEcExtended_T_ 'DbEasyConnect.DbEcExtended&lt;T&gt;') instanse, for more advanced options.
<br/>
Initialize a new [TQueryDatabase](TQueryDatabase 'DbEasyConnect.TQueryDatabase') instanse, to modify the Database table defenitions with TQuery method extensions.
Or [TQueryDatabaseExtended](TQueryDatabaseExtended 'DbEasyConnect.TQueryDatabaseExtended') instanse, for more advanced options.

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; TQueryStartExtensions  

| TQuery Methods | Description |
| :--- | :--- |
| **TQuery&lt;Table&gt;** | **Basic TQuery extension methods for tables** |
| [TQuery&lt;Table&gt;(SqlConnection, SqlDialect)](TQueryStartExtensions_TQuery_rk3T1qX1p10xKcsETuWFYA 'DbEasyConnect.TQueryStartExtensions.TQuery&lt;Table&gt;(SqlConnection, DbEasyConnect.SqlDialect)') | Initializes a new instance of the DbEc&lt;T&gt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;') class when taken a class type that contains the [Table] attribute.  |
| [Execute()](TQueryExecute_T__Execute() 'DbEasyConnect.TQueryExecute&lt;T&gt;.Execute()') | Execute TQuery SQL command, and returns the number of rows affected. |
| [ExecuteAsync()](TQueryExecute_T__ExecuteAsync() 'DbEasyConnect.TQueryExecute&lt;T&gt;.ExecuteAsync()') | Execute TQuery SQL command asynchronously using Task, and returns the number of rows affected. |
| [Execute()](DbEcBool_T__Execute() 'DbEasyConnect.DbEcBool&lt;T&gt;.Execute()') | Execute TQuery SQL boolean command and returns true or false.  |
| [ExecuteAsync()](DbEcBool_T__ExecuteAsync() 'DbEasyConnect.DbEcBool&lt;T&gt;.ExecuteAsync()') | Execute TQuery SQL boolean command asynchronously using Task, and returns true or false.  |
| [AsEnumerable()](TQueryGet_T__AsEnumerable() 'DbEasyConnect.TQueryGet&lt;T&gt;.AsEnumerable()') | Executes a query, returning an IEnumerable object with the data typed as T.  |
| [ToList()](TQueryGet_T__ToList() 'DbEasyConnect.TQueryGet&lt;T&gt;.ToList()') | Executes TQuery SQL query, returning an List object with the data typed as T.  |
| [ToListAsync()](TQueryGet_T__ToListAsync() 'DbEasyConnect.TQueryGet&lt;T&gt;.ToListAsync()') | Executs TQuery SQL query asynchronously using Task, returning an List object with the data typed as T.  |
| [ToSqlString()](TQueryGet_T__ToSqlString() 'DbEasyConnect.TQueryGet&lt;T&gt;.ToSqlString()') | Returns the TQuery generated Sql command.<br/> To modify the Sql command manually, use the TQueryExtended method, and then use the [ModifySqlString&lt;Table&gt;(DbEcExtended&lt;Table&gt;, string)](TQueryStartExtensions_ModifySqlString_9uCqtnJ+ksltiNFspH5SNg 'DbEasyConnect.TQueryStartExtensions.ModifySqlString&lt;Table&gt;(DbEasyConnect.DbEcExtended&lt;Table&gt;, string)') method.  |
| [ToSqlString()](TQueryExecute_T__ToSqlString() 'DbEasyConnect.TQueryExecute&lt;T&gt;.ToSqlString()') | Returns the TQuery generated Sql command.<br/> To modify the Sql command manually, use the TQueryExtended method, and then use the ModifySqlString or ReplaceInSqlString method.  |
| **TQueryDb** | **TQuery extension methods for the database** |
| [TQueryDb&lt;Table&gt;(SqlConnection, SqlDialect)](TQueryStartExtensions_TQueryDb_C4xrkIJaDJqHBr9PYG0I8w 'DbEasyConnect.TQueryStartExtensions.TQueryDb&lt;Table&gt;(SqlConnection, DbEasyConnect.SqlDialect)') | Initializes a new instance of the [TQueryDatabase](TQueryDatabase 'DbEasyConnect.TQueryDatabase') class.  |
| [Execute()](TQueryDatabase_Execute() 'DbEasyConnect.TQueryDatabase.Execute()') | Execute TQuery SQL command.  |
| [ExecuteAsync()](TQueryDatabase_ExecuteAsync() 'DbEasyConnect.TQueryDatabase.ExecuteAsync()') | Execute TQuery SQL command asynchronously using Task.  |
| **TQueryExtended&lt;Table&gt;** | **Advanced TQuery extension methods for tables** |
| [TQueryExtended&lt;Table&gt;(SqlConnection, SqlDialect)](TQueryStartExtensions_TQueryExtended_XG_puWLnbre7BgExSzW_Rg 'DbEasyConnect.TQueryStartExtensions.TQueryExtended&lt;Table&gt;(SqlConnection, DbEasyConnect.SqlDialect)') | Initializes a new instance of the [DbEcExtended&lt;T&gt;](DbEcExtended_T_ 'DbEasyConnect.DbEcExtended&lt;T&gt;') class when taken a class type that contains the [Table] attribute.  |
| [ModifySqlString&lt;Table&gt;(DbEcExtended&lt;Table&gt;, string)](TQueryStartExtensions_ModifySqlString_9uCqtnJ+ksltiNFspH5SNg 'DbEasyConnect.TQueryStartExtensions.ModifySqlString&lt;Table&gt;(DbEasyConnect.DbEcExtended&lt;Table&gt;, string)') | Modifies manually the TQuery SQL command with any given string.<br/> |
| [ReplaceInSqlString&lt;Table&gt;(DbEcExtended&lt;Table&gt;, string, string)](TQueryStartExtensions_ReplaceInSqlString_CVTApwTP6ReCwA5UH99rFQ 'DbEasyConnect.TQueryStartExtensions.ReplaceInSqlString&lt;Table&gt;(DbEasyConnect.DbEcExtended&lt;Table&gt;, string, string)') | Replaces parts of the TQuery SQL command.<br/> Use this method to replace any part of the SQL string according to the Database language.  |
| **TQueryDbExtended** | **Advanced TQuery extension methods for the database** |
| [TQueryDbExtended&lt;Table&gt;(SqlConnection, SqlDialect)](TQueryStartExtensions_TQueryDbExtended_UrvC1zWI4uDbm8nCnsKTGw 'DbEasyConnect.TQueryStartExtensions.TQueryDbExtended&lt;Table&gt;(SqlConnection, DbEasyConnect.SqlDialect)') | Initializes a new instance of the [TQueryDatabase](TQueryDatabase 'DbEasyConnect.TQueryDatabase') class.  |
| [Execute()](TQueryDatabaseExtended_Execute() 'DbEasyConnect.TQueryDatabaseExtended.Execute()') | Execute TQuery SQL command.  |
| [ExecuteAsync()](TQueryDatabaseExtended_ExecuteAsync() 'DbEasyConnect.TQueryDatabaseExtended.ExecuteAsync()') | Execute TQuery SQL command asynchronously using Task.  |
