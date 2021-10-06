#### [Dapper.TQuery](index.md 'index')
### [Dapper.TQuery](index.md#Dapper_TQuery 'Dapper.TQuery').[TQueryTableExtensions](TQueryTableExtensions.md 'Dapper.TQuery.TQueryTableExtensions')
## TQueryTableExtensions.CreateAllTablesIfNotExists(TQueryDatabase) Method
Checks each table if exists on the database, and creates the non-exists Tables on the server database, based on the code classes with [Table] attribute.  
Supported attributes are: [Key] for Primary Key, [AutoIncrement] for Auto Increment property, [Required] for Not Null property.  
```csharp
public static void CreateAllTablesIfNotExists(this Dapper.TQuery.TQueryDatabase tQuery);
```
#### Parameters
<a name='Dapper_TQuery_TQueryTableExtensions_CreateAllTablesIfNotExists(Dapper_TQuery_TQueryDatabase)_tQuery'></a>
`tQuery` [TQueryDatabase](TQueryDatabase.md 'Dapper.TQuery.TQueryDatabase')  
An [TQueryDatabase](TQueryDatabase.md 'Dapper.TQuery.TQueryDatabase') to perform the Create All Tables command.  
  
