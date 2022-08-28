#### [DbEasyConnect](Home 'Home')
### [DbEasyConnect](Home#Dapper_TQuery 'DbEasyConnect')
## TQueryGet&lt;T&gt; Class
```csharp
public abstract class TQueryGet<T> : DbEasyConnect.TQuery<T>
```
#### Type parameters
<a name='Dapper_TQuery_TQueryGet_T__T'></a>
`T`  
  

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [DbEasyConnect.TQuery&lt;](https://docs.microsoft.com/en-us/dotnet/api/DbEasyConnect.TQuery-1 'DbEasyConnect.TQuery`1')[T](TQueryGet_T_#Dapper_TQuery_TQueryGet_T__T 'DbEasyConnect.TQueryGet&lt;T&gt;.T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/DbEasyConnect.TQuery-1 'DbEasyConnect.TQuery`1') &#129106; TQueryGet&lt;T&gt;  

Derived  
&#8627; [DbEc&lt;T&gt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;')  
&#8627; [DbEcExtended&lt;T&gt;](DbEcExtended_T_ 'DbEasyConnect.DbEcExtended&lt;T&gt;')  
&#8627; [DbEcOrder&lt;T&gt;](DbEcOrder_T_ 'DbEasyConnect.DbEcOrder&lt;T&gt;')  
&#8627; [DbEcSelect&lt;T&gt;](DbEcSelect_T_ 'DbEasyConnect.DbEcSelect&lt;T&gt;')  

| Methods | |
| :--- | :--- |
| [AsEnumerable()](TQueryGet_T__AsEnumerable() 'DbEasyConnect.TQueryGet&lt;T&gt;.AsEnumerable()') | Executes a query, returning an IEnumerable object with the data typed as T.  |
| [ToList()](TQueryGet_T__ToList() 'DbEasyConnect.TQueryGet&lt;T&gt;.ToList()') | Executes a query, returning an List object with the data typed as T.  |
| [ToListAsync()](TQueryGet_T__ToListAsync() 'DbEasyConnect.TQueryGet&lt;T&gt;.ToListAsync()') | Execute a query asynchronously using Task, returning an List object with the data typed as T.  |
| [ToSqlString()](TQueryGet_T__ToSqlString() 'DbEasyConnect.TQueryGet&lt;T&gt;.ToSqlString()') | Returns the TQuery generated Sql command.<br/> To modify the Sql command manually, use the TQueryExtended method, and then use the [ModifySqlString&lt;Table&gt;(DbEcExtended&lt;Table&gt;, string)](TQueryStartExtensions_ModifySqlString_9uCqtnJ+ksltiNFspH5SNg 'DbEasyConnect.TQueryStartExtensions.ModifySqlString&lt;Table&gt;(DbEasyConnect.DbEcExtended&lt;Table&gt;, string)') method.  |
