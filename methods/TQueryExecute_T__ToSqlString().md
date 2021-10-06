#### [Dapper.TQuery](Home 'Home')
### [Dapper.TQuery](Home#Dapper_TQuery 'Dapper.TQuery').[TQueryExecute&lt;T&gt;](Home#Dapper_TQuery_TQueryExecute_T_ 'Dapper.TQuery.TQueryExecute&lt;T&gt;')
## TQueryExecute&lt;T&gt;.ToSqlString() Method
Returns the TQuery generated Sql command.<br/>
To modify the Sql command manually, use the TQueryExtended method,
and then use the ModifySqlString or ReplaceInSqlString method.
```csharp
public string ToSqlString();
```
#### Returns
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
TQuery generated Sql command as a String.
