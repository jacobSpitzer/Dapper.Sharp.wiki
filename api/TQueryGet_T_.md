#### [Dapper.TQuery](Home 'Home')
### [Dapper.TQuery](Home#Dapper_TQuery 'Dapper.TQuery')
## TQueryGet&lt;T&gt; Class
```csharp
public abstract class TQueryGet<T> : Dapper.TQuery.TQuery<T>
```
#### Type parameters
<a name='Dapper_TQuery_TQueryGet_T__T'></a>
`T`  
  

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [Dapper.TQuery.TQuery&lt;](https://docs.microsoft.com/en-us/dotnet/api/Dapper.TQuery.TQuery-1 'Dapper.TQuery.TQuery`1')[T](TQueryGet_T_#Dapper_TQuery_TQueryGet_T__T 'Dapper.TQuery.TQueryGet&lt;T&gt;.T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/Dapper.TQuery.TQuery-1 'Dapper.TQuery.TQuery`1') &#129106; TQueryGet&lt;T&gt;  

Derived  
&#8627; [TQueryable&lt;T&gt;](TQueryable_T_ 'Dapper.TQuery.TQueryable&lt;T&gt;')  
&#8627; [TQueryableExtended&lt;T&gt;](TQueryableExtended_T_ 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')  
&#8627; [TQueryableOrder&lt;T&gt;](TQueryableOrder_T_ 'Dapper.TQuery.TQueryableOrder&lt;T&gt;')  
&#8627; [TQueryableSelect&lt;T&gt;](TQueryableSelect_T_ 'Dapper.TQuery.TQueryableSelect&lt;T&gt;')  

| Methods | |
| :--- | :--- |
| [AsEnumerable()](TQueryGet_T__AsEnumerable() 'Dapper.TQuery.TQueryGet&lt;T&gt;.AsEnumerable()') | Executes a query, returning an IEnumerable object with the data typed as T.  |
| [ToList()](TQueryGet_T__ToList() 'Dapper.TQuery.TQueryGet&lt;T&gt;.ToList()') | Executes a query, returning an List object with the data typed as T.  |
| [ToListAsync()](TQueryGet_T__ToListAsync() 'Dapper.TQuery.TQueryGet&lt;T&gt;.ToListAsync()') | Execute a query asynchronously using Task, returning an List object with the data typed as T.  |
| [ToSqlString()](TQueryGet_T__ToSqlString() 'Dapper.TQuery.TQueryGet&lt;T&gt;.ToSqlString()') | Returns the TQuery generated Sql command.<br/> To modify the Sql command manually, use the TQueryExtended method, and then use the [ModifySqlString&lt;Table&gt;(TQueryableExtended&lt;Table&gt;, string)](TQueryStartExtensions_ModifySqlString_9uCqtnJ+ksltiNFspH5SNg 'Dapper.TQuery.TQueryStartExtensions.ModifySqlString&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;, string)') method.  |
