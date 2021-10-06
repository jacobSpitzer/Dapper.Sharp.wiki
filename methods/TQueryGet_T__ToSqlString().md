#### [Dapper.TQuery](Home 'Home')
### [Dapper.TQuery](Home#Dapper_TQuery 'Dapper.TQuery').[TQueryGet&lt;T&gt;](Home#Dapper_TQuery_TQueryGet_T_ 'Dapper.TQuery.TQueryGet&lt;T&gt;')
## TQueryGet&lt;T&gt;.ToSqlString() Method
Returns the TQuery generated Sql command.<br/>
To modify the Sql command manually, use the TQueryExtended method,
and then use the [ModifySqlString&lt;Table&gt;(TQueryableExtended&lt;Table&gt;, string)](TQueryStartExtensions_ModifySqlString_Table_(TQueryableExtended_Table__string) 'Dapper.TQuery.TQueryStartExtensions.ModifySqlString&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;, string)') method.
```csharp
public string ToSqlString();
```
#### Returns
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
TQuery generated Sql command as a String.
