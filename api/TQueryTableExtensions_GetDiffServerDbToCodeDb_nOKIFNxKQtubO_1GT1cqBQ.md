#### [DbEasyConnect](Home 'Home')
### [DbEasyConnect](Home#Dapper_TQuery 'DbEasyConnect').[TQueryTableExtensions](TQueryTableExtensions 'DbEasyConnect.TQueryTableExtensions')
## TQueryTableExtensions.GetDiffServerDbToCodeDb(TQueryDatabase) Method
Compares the server database and the code classes with [Table] attribute, checks each table and their fields and properties.
```csharp
public static System.Collections.Generic.List<DbEasyConnect.TQueryTableExtensions.CompareDb> GetDiffServerDbToCodeDb(this DbEasyConnect.TQueryDatabase tQuery);
```
#### Parameters
<a name='Dapper_TQuery_TQueryTableExtensions_GetDiffServerDbToCodeDb(Dapper_TQuery_TQueryDatabase)_tQuery'></a>
`tQuery` [TQueryDatabase](TQueryDatabase 'DbEasyConnect.TQueryDatabase')  
An [TQueryDatabase](TQueryDatabase 'DbEasyConnect.TQueryDatabase') to compare the server database with all tables on the code classes.  
  
#### Returns
[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[CompareDb](TQueryTableExtensions_CompareDb 'DbEasyConnect.TQueryTableExtensions.CompareDb')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')  
An list of [CompareDb](TQueryTableExtensions_CompareDb 'DbEasyConnect.TQueryTableExtensions.CompareDb') objects, which includes all differences between the server database and the code classes with [Table] attribute.
