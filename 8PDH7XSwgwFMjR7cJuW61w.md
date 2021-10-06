#### [Dapper.TQuery](index.md 'index')
### [Dapper.TQuery](index.md#Dapper_TQuery 'Dapper.TQuery').[TQueryTableExtensions](fZ8txw2z7H9ep7lKDHvHrg.md 'Dapper.TQuery.TQueryTableExtensions')
## TQueryTableExtensions.CreateAllTables(TQueryDatabase) Method
Creates all Tables on the server database, based on the code classes with [Table] attribute.  
Supported attributes are: [Key] for Primary Key, [AutoIncrement] for Auto Increment property, [Required] for Not Null property.  
```csharp
public static void CreateAllTables(this Dapper.TQuery.TQueryDatabase tQuery);
```
#### Parameters
<a name='Dapper_TQuery_TQueryTableExtensions_CreateAllTables(Dapper_TQuery_TQueryDatabase)_tQuery'></a>
`tQuery` [TQueryDatabase](AXTU_AGNYMREyXhF+1Tr0A.md 'Dapper.TQuery.TQueryDatabase')  
An [TQueryDatabase](AXTU_AGNYMREyXhF+1Tr0A.md 'Dapper.TQuery.TQueryDatabase') to perform the Create All Tables command.  
  
