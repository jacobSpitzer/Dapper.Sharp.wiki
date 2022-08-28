#### [DbEasyConnect](Home 'Home')
### [DbEasyConnect](Home#Dapper_TQuery 'DbEasyConnect').[TQueryTableExtensions](TQueryTableExtensions 'DbEasyConnect.TQueryTableExtensions')
## TQueryTableExtensions.IsEqualServerDbToCodeDb(TQueryDatabase) Method
Compares the server database and the code classes with [Table] attribute, checks each table and their fields and properties.
```csharp
public static bool IsEqualServerDbToCodeDb(this DbEasyConnect.TQueryDatabase tQuery);
```
#### Parameters
<a name='Dapper_TQuery_TQueryTableExtensions_IsEqualServerDbToCodeDb(Dapper_TQuery_TQueryDatabase)_tQuery'></a>
`tQuery` [TQueryDatabase](TQueryDatabase 'DbEasyConnect.TQueryDatabase')  
An [TQueryDatabase](TQueryDatabase 'DbEasyConnect.TQueryDatabase') to compare the server database with all tables on the code classes.  
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
True if all tables, fields, and properties on the server database matches the code classes with [Table] attribute. Otherwise, returns false.
