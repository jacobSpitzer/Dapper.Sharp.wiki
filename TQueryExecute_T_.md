#### [Dapper.TQuery](Home.md 'Home')
### [Dapper.TQuery](Home.md#Dapper_TQuery 'Dapper.TQuery')
## TQueryExecute&lt;T&gt; Class
```csharp
public abstract class TQueryExecute<T> : Dapper.TQuery.TQuery<T>
```
#### Type parameters
<a name='Dapper_TQuery_TQueryExecute_T__T'></a>
`T`  
  

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [Dapper.TQuery.TQuery&lt;](https://docs.microsoft.com/en-us/dotnet/api/Dapper.TQuery.TQuery-1 'Dapper.TQuery.TQuery`1')[T](TQueryExecute_T_.md#Dapper_TQuery_TQueryExecute_T__T 'Dapper.TQuery.TQueryExecute&lt;T&gt;.T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/Dapper.TQuery.TQuery-1 'Dapper.TQuery.TQuery`1') &#129106; TQueryExecute&lt;T&gt;  

Derived  
&#8627; [TQueryableCreate&lt;T&gt;](TQueryableCreate_T_.md 'Dapper.TQuery.TQueryableCreate&lt;T&gt;')  
&#8627; [TQueryableDelete&lt;T&gt;](TQueryableDelete_T_.md 'Dapper.TQuery.TQueryableDelete&lt;T&gt;')  
&#8627; [TQueryableUpdate&lt;T&gt;](TQueryableUpdate_T_.md 'Dapper.TQuery.TQueryableUpdate&lt;T&gt;')  
### Methods
<a name='Dapper_TQuery_TQueryExecute_T__Execute()'></a>
## TQueryExecute&lt;T&gt;.Execute() Method
Execute TQuery SQL command.  
```csharp
public int Execute();
```
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The number of rows affected.
  
<a name='Dapper_TQuery_TQueryExecute_T__ExecuteAsync()'></a>
## TQueryExecute&lt;T&gt;.ExecuteAsync() Method
Execute TQuery SQL command asynchronously using Task.  
```csharp
public System.Threading.Tasks.Task<int> ExecuteAsync();
```
#### Returns
[System.Threading.Tasks.Task&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')  
The number of rows affected.
  
<a name='Dapper_TQuery_TQueryExecute_T__ToSqlString()'></a>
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
  
