#### [DbEasyConnect](Home 'Home')
### [DbEasyConnect](Home#Dapper_TQuery 'DbEasyConnect')
## TQueryExecute&lt;T&gt; Class
```csharp
public abstract class TQueryExecute<T> : DbEasyConnect.TQuery<T>
```
#### Type parameters
<a name='Dapper_TQuery_TQueryExecute_T__T'></a>
`T`  
  

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [DbEasyConnect.TQuery&lt;](https://docs.microsoft.com/en-us/dotnet/api/DbEasyConnect.TQuery-1 'DbEasyConnect.TQuery`1')[T](TQueryExecute_T_#Dapper_TQuery_TQueryExecute_T__T 'DbEasyConnect.TQueryExecute&lt;T&gt;.T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/DbEasyConnect.TQuery-1 'DbEasyConnect.TQuery`1') &#129106; TQueryExecute&lt;T&gt;  

Derived  
&#8627; [DbEcCreate&lt;T&gt;](DbEcCreate_T_ 'DbEasyConnect.DbEcCreate&lt;T&gt;')  
&#8627; [DbEcDelete&lt;T&gt;](DbEcDelete_T_ 'DbEasyConnect.DbEcDelete&lt;T&gt;')  
&#8627; [DbEcUpdate&lt;T&gt;](DbEcUpdate_T_ 'DbEasyConnect.DbEcUpdate&lt;T&gt;')  

| Methods | |
| :--- | :--- |
| [Execute()](TQueryExecute_T__Execute() 'DbEasyConnect.TQueryExecute&lt;T&gt;.Execute()') | Execute TQuery SQL command.  |
| [ExecuteAsync()](TQueryExecute_T__ExecuteAsync() 'DbEasyConnect.TQueryExecute&lt;T&gt;.ExecuteAsync()') | Execute TQuery SQL command asynchronously using Task.  |
| [ToSqlString()](TQueryExecute_T__ToSqlString() 'DbEasyConnect.TQueryExecute&lt;T&gt;.ToSqlString()') | Returns the TQuery generated Sql command.<br/> To modify the Sql command manually, use the TQueryExtended method, and then use the ModifySqlString or ReplaceInSqlString method.  |
