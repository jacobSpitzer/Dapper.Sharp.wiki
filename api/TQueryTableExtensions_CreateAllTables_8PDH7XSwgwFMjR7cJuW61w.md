#### [Dapper.TQuery](Home 'Home')
### [Dapper.TQuery](Home#Dapper_TQuery 'Dapper.TQuery').[TQueryTableExtensions](TQueryTableExtensions 'Dapper.TQuery.TQueryTableExtensions')
## TQueryTableExtensions.CreateAllTables(TQueryDatabase) Method
Creates all Tables on the server database, based on the code classes with [Table] attribute.
Supported attributes are: [Key] for Primary Key, [AutoIncrement] for Auto Increment property, [Required] for Not Null property.
```csharp
public static void CreateAllTables(this Dapper.TQuery.TQueryDatabase tQuery);
```
#### Parameters
<a name='Dapper_TQuery_TQueryTableExtensions_CreateAllTables(Dapper_TQuery_TQueryDatabase)_tQuery'></a>
`tQuery` [TQueryDatabase](TQueryDatabase 'Dapper.TQuery.TQueryDatabase')  
An [TQueryDatabase](TQueryDatabase 'Dapper.TQuery.TQueryDatabase') to perform the Create All Tables command.
  
