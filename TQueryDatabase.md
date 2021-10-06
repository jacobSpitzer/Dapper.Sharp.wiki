#### [Dapper.TQuery](Home.md 'Home')
### [Dapper.TQuery](Home.md#Dapper_TQuery 'Dapper.TQuery')
## TQueryDatabase Class
An [TQueryDatabase](TQueryDatabase.md 'Dapper.TQuery.TQueryDatabase') instanse which will be used to handle with all tables at once on the Database with Dapper.TQuery method extensions.  
<br/>Like create/drop all tables, get all table defenitions and compare with the code tables, and more.  
```csharp
public class TQueryDatabase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; TQueryDatabase  
### Methods
<a name='Dapper_TQuery_TQueryDatabase_Execute()'></a>
## TQueryDatabase.Execute() Method
Execute TQuery SQL command.  
```csharp
public void Execute();
```
  
<a name='Dapper_TQuery_TQueryDatabase_ExecuteAsync()'></a>
## TQueryDatabase.ExecuteAsync() Method
Execute TQuery SQL command asynchronously using Task.  
```csharp
public System.Threading.Tasks.Task<int> ExecuteAsync();
```
#### Returns
[System.Threading.Tasks.Task&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')  
  
