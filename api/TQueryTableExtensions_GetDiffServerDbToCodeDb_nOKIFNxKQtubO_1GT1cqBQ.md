#### [Dapper.TQuery](Home 'Home')
### [Dapper.TQuery](Home#Dapper_TQuery 'Dapper.TQuery').[TQueryTableExtensions](TQueryTableExtensions 'Dapper.TQuery.TQueryTableExtensions')
## TQueryTableExtensions.GetDiffServerDbToCodeDb(TQueryDatabase) Method
Compares the server database and the code classes with [Table] attribute, checks each table and their fields and properties.
```csharp
public static System.Collections.Generic.List<Dapper.TQuery.TQueryTableExtensions.CompareDb> GetDiffServerDbToCodeDb(this Dapper.TQuery.TQueryDatabase tQuery);
```
#### Parameters
<a name='Dapper_TQuery_TQueryTableExtensions_GetDiffServerDbToCodeDb(Dapper_TQuery_TQueryDatabase)_tQuery'></a>
`tQuery` [TQueryDatabase](TQueryDatabase 'Dapper.TQuery.TQueryDatabase')  
An [TQueryDatabase](TQueryDatabase 'Dapper.TQuery.TQueryDatabase') to compare the server database with all tables on the code classes.  
  
#### Returns
[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[CompareDb](TQueryTableExtensions_CompareDb 'Dapper.TQuery.TQueryTableExtensions.CompareDb')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')  
An list of [CompareDb](TQueryTableExtensions_CompareDb 'Dapper.TQuery.TQueryTableExtensions.CompareDb') objects, which includes all differences between the server database and the code classes with [Table] attribute.
