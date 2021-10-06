#### [Dapper.TQuery](index.md 'index')
### [Dapper.TQuery](index.md#Dapper_TQuery 'Dapper.TQuery')
## TQueryExecute&lt;T&gt; Class
```csharp
public abstract class TQueryExecute<T> : Dapper.TQuery.TQuery<T>
```
#### Type parameters
<a name='Dapper_TQuery_TQueryExecute_T__T'></a>
`T`  
  

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [Dapper.TQuery.TQuery&lt;](https://docs.microsoft.com/en-us/dotnet/api/Dapper.TQuery.TQuery-1 'Dapper.TQuery.TQuery`1')[T](m+87Y_HRkFyu5w2YiGbHoQ.md#Dapper_TQuery_TQueryExecute_T__T 'Dapper.TQuery.TQueryExecute&lt;T&gt;.T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/Dapper.TQuery.TQuery-1 'Dapper.TQuery.TQuery`1') &#129106; TQueryExecute&lt;T&gt;  

Derived  
&#8627; [TQueryableCreate&lt;T&gt;](9R8_zrF13CJ9Fu4079np7A.md 'Dapper.TQuery.TQueryableCreate&lt;T&gt;')  
&#8627; [TQueryableDelete&lt;T&gt;](kTO3WgA1BN6glNMAbTMv8w.md 'Dapper.TQuery.TQueryableDelete&lt;T&gt;')  
&#8627; [TQueryableUpdate&lt;T&gt;](9fYUpg152IIwm1kfsuDz8w.md 'Dapper.TQuery.TQueryableUpdate&lt;T&gt;')  

| Methods | |
| :--- | :--- |
| [Execute()](PQ4i5OTZ4Nbao8vVoMtnPw.md 'Dapper.TQuery.TQueryExecute&lt;T&gt;.Execute()') | Execute TQuery SQL command.<br/> |
| [ExecuteAsync()](4k5iZGVIPOypHSx_PZ8sSQ.md 'Dapper.TQuery.TQueryExecute&lt;T&gt;.ExecuteAsync()') | Execute TQuery SQL command asynchronously using Task.<br/> |
| [ToSqlString()](25rm6qcc7G4I_fzI+R1yrQ.md 'Dapper.TQuery.TQueryExecute&lt;T&gt;.ToSqlString()') | Returns the TQuery generated Sql command.<br/><br/>To modify the Sql command manually, use the TQueryExtended method,<br/>and then use the ModifySqlString or ReplaceInSqlString method.<br/> |
