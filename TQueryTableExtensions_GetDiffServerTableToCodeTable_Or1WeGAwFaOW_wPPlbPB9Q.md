#### [Dapper.TQuery](index.md 'index')
### [Dapper.TQuery](index.md#Dapper_TQuery 'Dapper.TQuery').[TQueryTableExtensions](TQueryTableExtensions.md 'Dapper.TQuery.TQueryTableExtensions')
## TQueryTableExtensions.GetDiffServerTableToCodeTable&lt;Table&gt;(TQueryable&lt;Table&gt;) Method
Compares the server table and the code class with that table name, checks each field and their properties.  
```csharp
public static System.Collections.Generic.List<Dapper.TQuery.TQueryTableExtensions.CompareDb> GetDiffServerTableToCodeTable<Table>(this Dapper.TQuery.TQueryable<Table> tQuery);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryTableExtensions_GetDiffServerTableToCodeTable_Table_(Dapper_TQuery_TQueryable_Table_)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryTableExtensions_GetDiffServerTableToCodeTable_Table_(Dapper_TQuery_TQueryable_Table_)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryable&lt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')[Table](TQueryTableExtensions_GetDiffServerTableToCodeTable_Or1WeGAwFaOW_wPPlbPB9Q.md#Dapper_TQuery_TQueryTableExtensions_GetDiffServerTableToCodeTable_Table_(Dapper_TQuery_TQueryable_Table_)_Table 'Dapper.TQuery.TQueryTableExtensions.GetDiffServerTableToCodeTable&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;).Table')[&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')  
An [TQueryable&lt;T&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;') to perform the Drop Table command.  
  
#### Returns
[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[CompareDb](TQueryTableExtensions_CompareDb.md 'Dapper.TQuery.TQueryTableExtensions.CompareDb')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')  
An list of [CompareDb](TQueryTableExtensions_CompareDb.md 'Dapper.TQuery.TQueryTableExtensions.CompareDb') objects, which includes all differences between the server database and the code classes with [Table] attribute.  
