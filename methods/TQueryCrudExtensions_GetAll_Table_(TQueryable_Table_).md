#### [Dapper.TQuery](Home 'Home')
### [Dapper.TQuery](Home#Dapper_TQuery 'Dapper.TQuery').[TQueryCrudExtensions](Home#Dapper_TQuery_TQueryCrudExtensions 'Dapper.TQuery.TQueryCrudExtensions')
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
`tQuery` [Dapper.TQuery.TQueryable&lt;](Home#Dapper_TQuery_TQueryable_T_ 'Dapper.TQuery.TQueryable&lt;T&gt;')[Table](TQueryCrudExtensions_GetAll_Table_(TQueryable_Table_)#Dapper_TQuery_TQueryCrudExtensions_GetAll_Table_(Dapper_TQuery_TQueryable_Table_)_Table 'Dapper.TQuery.TQueryCrudExtensions.GetAll&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;).Table')[&gt;](Home#Dapper_TQuery_TQueryable_T_ 'Dapper.TQuery.TQueryable&lt;T&gt;')  
An [TQueryable&lt;T&gt;](Home#Dapper_TQuery_TQueryable_T_ 'Dapper.TQuery.TQueryable&lt;T&gt;').
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[Table](TQueryCrudExtensions_GetAll_Table_(TQueryable_Table_)#Dapper_TQuery_TQueryCrudExtensions_GetAll_Table_(Dapper_TQuery_TQueryable_Table_)_Table 'Dapper.TQuery.TQueryCrudExtensions.GetAll&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;).Table')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
All records in TQuery table.
