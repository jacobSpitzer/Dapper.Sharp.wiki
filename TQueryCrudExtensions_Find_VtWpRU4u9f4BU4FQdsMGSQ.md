#### [Dapper.TQuery](index.md 'index')
### [Dapper.TQuery](index.md#Dapper_TQuery 'Dapper.TQuery').[TQueryCrudExtensions](TQueryCrudExtensions.md 'Dapper.TQuery.TQueryCrudExtensions')
## TQueryCrudExtensions.Find&lt;Table&gt;(TQueryable&lt;Table&gt;, long, string) Method
Returns a single entity by a single id from table.  
Id must be marked with [Key] attribute.  
```csharp
public static Table Find<Table>(this Dapper.TQuery.TQueryable<Table> tQuery, long id, string keyColumnName="Id");
```
#### Type parameters
<a name='Dapper_TQuery_TQueryCrudExtensions_Find_Table_(Dapper_TQuery_TQueryable_Table__long_string)_Table'></a>
`Table`  
  
#### Parameters
<a name='Dapper_TQuery_TQueryCrudExtensions_Find_Table_(Dapper_TQuery_TQueryable_Table__long_string)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryable&lt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')[Table](TQueryCrudExtensions_Find_VtWpRU4u9f4BU4FQdsMGSQ.md#Dapper_TQuery_TQueryCrudExtensions_Find_Table_(Dapper_TQuery_TQueryable_Table__long_string)_Table 'Dapper.TQuery.TQueryCrudExtensions.Find&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, long, string).Table')[&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')  
An [TQueryable&lt;T&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;').
  
<a name='Dapper_TQuery_TQueryCrudExtensions_Find_Table_(Dapper_TQuery_TQueryable_Table__long_string)_id'></a>
`id` [System.Int64](https://docs.microsoft.com/en-us/dotnet/api/System.Int64 'System.Int64')  
Id of the entity to get, must be marked with [Key] attribute
  
<a name='Dapper_TQuery_TQueryCrudExtensions_Find_Table_(Dapper_TQuery_TQueryable_Table__long_string)_keyColumnName'></a>
`keyColumnName` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The column name of the primary key. 
  
#### Returns
[Table](TQueryCrudExtensions_Find_VtWpRU4u9f4BU4FQdsMGSQ.md#Dapper_TQuery_TQueryCrudExtensions_Find_Table_(Dapper_TQuery_TQueryable_Table__long_string)_Table 'Dapper.TQuery.TQueryCrudExtensions.Find&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, long, string).Table')  
The record in TQuery recordset with the given id, or NULL if id not found.  
