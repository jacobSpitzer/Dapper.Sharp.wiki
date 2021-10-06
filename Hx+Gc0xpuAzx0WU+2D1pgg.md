#### [Dapper.TQuery](index.md 'index')
### [Dapper.TQuery](index.md#Dapper_TQuery 'Dapper.TQuery').[TQueryCrudExtensions](fZ7uhO0WoqwdKuNygBA5Og.md 'Dapper.TQuery.TQueryCrudExtensions')
## TQueryCrudExtensions.GetAll&lt;Table&gt;(TQueryable&lt;Table&gt;) Method
Returns a list of all entities from table.  
```csharp
public static System.Collections.Generic.IEnumerable<Table> GetAll<Table>(this Dapper.TQuery.TQueryable<Table> tQuery);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryCrudExtensions_GetAll_Table_(Dapper_TQuery_TQueryable_Table_)_Table'></a>
`Table`  
  
#### Parameters
<a name='Dapper_TQuery_TQueryCrudExtensions_GetAll_Table_(Dapper_TQuery_TQueryable_Table_)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryable&lt;](AJnOO3zXYYeE8vVmyVQlYA.md 'Dapper.TQuery.TQueryable&lt;T&gt;')[Table](Hx+Gc0xpuAzx0WU+2D1pgg.md#Dapper_TQuery_TQueryCrudExtensions_GetAll_Table_(Dapper_TQuery_TQueryable_Table_)_Table 'Dapper.TQuery.TQueryCrudExtensions.GetAll&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;).Table')[&gt;](AJnOO3zXYYeE8vVmyVQlYA.md 'Dapper.TQuery.TQueryable&lt;T&gt;')  
An [TQueryable&lt;T&gt;](AJnOO3zXYYeE8vVmyVQlYA.md 'Dapper.TQuery.TQueryable&lt;T&gt;').
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[Table](Hx+Gc0xpuAzx0WU+2D1pgg.md#Dapper_TQuery_TQueryCrudExtensions_GetAll_Table_(Dapper_TQuery_TQueryable_Table_)_Table 'Dapper.TQuery.TQueryCrudExtensions.GetAll&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;).Table')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
All records in TQuery table.  
