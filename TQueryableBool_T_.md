#### [Dapper.TQuery](Home.md 'Home')
### [Dapper.TQuery](Home.md#Dapper_TQuery 'Dapper.TQuery')
## TQueryableBool&lt;T&gt; Class
An [TQueryableBool&lt;T&gt;](TQueryableBool_T_.md 'Dapper.TQuery.TQueryableBool&lt;T&gt;') instanse which will be used for the 'Boolean' method extensions.  
```csharp
public class TQueryableBool<T> : Dapper.TQuery.TQuery<T>
```
#### Type parameters
<a name='Dapper_TQuery_TQueryableBool_T__T'></a>
`T`  
  

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [Dapper.TQuery.TQuery&lt;](https://docs.microsoft.com/en-us/dotnet/api/Dapper.TQuery.TQuery-1 'Dapper.TQuery.TQuery`1')[T](TQueryableBool_T_.md#Dapper_TQuery_TQueryableBool_T__T 'Dapper.TQuery.TQueryableBool&lt;T&gt;.T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/Dapper.TQuery.TQuery-1 'Dapper.TQuery.TQuery`1') &#129106; TQueryableBool&lt;T&gt;  
### Methods
<a name='Dapper_TQuery_TQueryableBool_T__Execute()'></a>
## TQueryableBool&lt;T&gt;.Execute() Method
Execute TQuery SQL boolean command and returns true or false.  
```csharp
public bool Execute();
```
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
True if the command result is true, otherwise returns false.
  
<a name='Dapper_TQuery_TQueryableBool_T__ExecuteAsync()'></a>
## TQueryableBool&lt;T&gt;.ExecuteAsync() Method
Execute TQuery SQL boolean command asynchronously using Task, and returns true or false.  
```csharp
public System.Threading.Tasks.Task<bool> ExecuteAsync();
```
#### Returns
[System.Threading.Tasks.Task&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')  
True if the command result is true, otherwise returns false.
  
