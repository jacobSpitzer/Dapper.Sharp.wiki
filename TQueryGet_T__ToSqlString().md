#### [Dapper.TQuery](index.md 'index')
### [Dapper.TQuery](index.md#Dapper_TQuery 'Dapper.TQuery').[TQueryGet&lt;T&gt;](TQueryGet_T_.md 'Dapper.TQuery.TQueryGet&lt;T&gt;')
## TQueryGet&lt;T&gt;.ToSqlString() Method
Returns the TQuery generated Sql command.<br/>  
To modify the Sql command manually, use the TQueryExtended method,  
and then use the [ModifySqlString&lt;Table&gt;(TQueryableExtended&lt;Table&gt;, string)](TQueryStartExtensions_ModifySqlString_9uCqtnJ+ksltiNFspH5SNg.md 'Dapper.TQuery.TQueryStartExtensions.ModifySqlString&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;, string)') method.  
```csharp
public string ToSqlString();
```
#### Returns
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
TQuery generated Sql command as a String.
