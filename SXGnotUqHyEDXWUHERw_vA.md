#### [Dapper.TQuery](index.md 'index')
### [Dapper.TQuery](index.md#Dapper_TQuery 'Dapper.TQuery').[TQueryTableExtensions](fZ8txw2z7H9ep7lKDHvHrg.md 'Dapper.TQuery.TQueryTableExtensions')
## TQueryTableExtensions.IsEqualServerDbToCodeDb(TQueryDatabase) Method
Compares the server database and the code classes with [Table] attribute, checks each table and their fields and properties.  
```csharp
public static bool IsEqualServerDbToCodeDb(this Dapper.TQuery.TQueryDatabase tQuery);
```
#### Parameters
<a name='Dapper_TQuery_TQueryTableExtensions_IsEqualServerDbToCodeDb(Dapper_TQuery_TQueryDatabase)_tQuery'></a>
`tQuery` [TQueryDatabase](AXTU_AGNYMREyXhF+1Tr0A.md 'Dapper.TQuery.TQueryDatabase')  
An [TQueryDatabase](AXTU_AGNYMREyXhF+1Tr0A.md 'Dapper.TQuery.TQueryDatabase') to compare the server database with all tables on the code classes.    
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
True if all tables, fields, and properties on the server database matches the code classes with [Table] attribute. Otherwise, returns false.  
