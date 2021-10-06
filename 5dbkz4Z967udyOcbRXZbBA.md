#### [Dapper.TQuery](index.md 'index')
### [Dapper.TQuery](index.md#Dapper_TQuery 'Dapper.TQuery')
## TQueryGet&lt;T&gt; Class
```csharp
public abstract class TQueryGet<T> : Dapper.TQuery.TQuery<T>
```
#### Type parameters
<a name='Dapper_TQuery_TQueryGet_T__T'></a>
`T`  
  

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [Dapper.TQuery.TQuery&lt;](https://docs.microsoft.com/en-us/dotnet/api/Dapper.TQuery.TQuery-1 'Dapper.TQuery.TQuery`1')[T](5dbkz4Z967udyOcbRXZbBA.md#Dapper_TQuery_TQueryGet_T__T 'Dapper.TQuery.TQueryGet&lt;T&gt;.T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/Dapper.TQuery.TQuery-1 'Dapper.TQuery.TQuery`1') &#129106; TQueryGet&lt;T&gt;  

Derived  
&#8627; [TQueryable&lt;T&gt;](AJnOO3zXYYeE8vVmyVQlYA.md 'Dapper.TQuery.TQueryable&lt;T&gt;')  
&#8627; [TQueryableExtended&lt;T&gt;](2Q5vx0RdU6Gff+9jT2wizQ.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')  
&#8627; [TQueryableOrder&lt;T&gt;](yjwCrVXwyZEtrvfcR2HaSg.md 'Dapper.TQuery.TQueryableOrder&lt;T&gt;')  
&#8627; [TQueryableSelect&lt;T&gt;](xp2i+55hTwiM6SF7BUO8vw.md 'Dapper.TQuery.TQueryableSelect&lt;T&gt;')  

| Methods | |
| :--- | :--- |
| [AsEnumerable()](MkFU1lxrfYkHjLID24uwmA.md 'Dapper.TQuery.TQueryGet&lt;T&gt;.AsEnumerable()') | Executes a query, returning an IEnumerable object with the data typed as T.<br/> |
| [ToList()](Cb3KoOticYBev0RTdS1p5A.md 'Dapper.TQuery.TQueryGet&lt;T&gt;.ToList()') | Executes a query, returning an List object with the data typed as T.<br/> |
| [ToListAsync()](vWwNIRp8TtkpQqP9nZgIeA.md 'Dapper.TQuery.TQueryGet&lt;T&gt;.ToListAsync()') | Execute a query asynchronously using Task, returning an List object with the data typed as T.<br/> |
| [ToSqlString()](JzWukwJxkCFqFh1RRObaaQ.md 'Dapper.TQuery.TQueryGet&lt;T&gt;.ToSqlString()') | Returns the TQuery generated Sql command.<br/><br/>To modify the Sql command manually, use the TQueryExtended method,<br/>and then use the [ModifySqlString&lt;Table&gt;(TQueryableExtended&lt;Table&gt;, string)](9uCqtnJ+ksltiNFspH5SNg.md 'Dapper.TQuery.TQueryStartExtensions.ModifySqlString&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;, string)') method.<br/> |
